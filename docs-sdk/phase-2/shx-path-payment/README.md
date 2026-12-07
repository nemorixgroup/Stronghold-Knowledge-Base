# SHx Path Payment

**Phase:** 2 - SHx Asset Operations & Onboarding  ✅ Done    
**Shipped in:** `0.0.8-dev` (see the [CHANGELOG](https://github.com/nemorixgroup/stronghold-flutter-sdk/blob/master/CHANGELOG.md#008-dev))  
**Files:** [`lib/src/asset/shx_path_payment.dart`](https://github.com/nemorixgroup/stronghold-flutter-sdk/blob/master/lib/src/asset/shx_path_payment.dart), [`lib/src/core/payment_support.dart`](https://github.com/nemorixgroup/stronghold-flutter-sdk/blob/master/lib/src/core/payment_support.dart), [`lib/src/core/stellar_amount.dart`](https://github.com/nemorixgroup/stronghold-flutter-sdk/blob/master/lib/src/core/stellar_amount.dart), [`lib/src/core/stronghold_exception.dart`](https://github.com/nemorixgroup/stronghold-flutter-sdk/blob/master/lib/src/core/stronghold_exception.dart), [`test/src/asset/shx_path_payment_test.dart`](https://github.com/nemorixgroup/stronghold-flutter-sdk/blob/master/test/src/asset/shx_path_payment_test.dart), [`test/src/asset/shx_path_payment_integration_test.dart`](https://github.com/nemorixgroup/stronghold-flutter-sdk/blob/master/test/src/asset/shx_path_payment_integration_test.dart), [`test/src/core/payment_support_test.dart`](https://github.com/nemorixgroup/stronghold-flutter-sdk/blob/master/test/src/core/payment_support_test.dart), [`test/src/core/payment_support_best_path_test.dart`](https://github.com/nemorixgroup/stronghold-flutter-sdk/blob/master/test/src/core/payment_support_best_path_test.dart), [`test/src/core/stellar_amount_test.dart`](https://github.com/nemorixgroup/stronghold-flutter-sdk/blob/master/test/src/core/stellar_amount_test.dart), [`test/src/core/shx_path_payment_exception_test.dart`](https://github.com/nemorixgroup/stronghold-flutter-sdk/blob/master/test/src/core/shx_path_payment_exception_test.dart), [`example/phase2/shx_path_payment_example.dart`](https://github.com/nemorixgroup/stronghold-flutter-sdk/blob/master/example/phase2/shx_path_payment_example.dart)

## Summary

`ShxPathPayment` converts between SHx and another Stellar asset in one operation. `quoteStrictSend()` reads the best price and sends nothing; `sendStrictSend()` sends an exact amount along the best route, with a minimum to receive that the caller must set. Failures are the same typed `ShxPaymentException` as in [SHx Payment](https://github.com/nemorixgroup/Stronghold-Knowledge-Base/blob/main/docs-sdk/phase-2/shx-payment/README.md), with five new codes.

This page records eight decisions and what the tests do and do not prove. A successful conversion with SHx has not been verified end to end: it needs Mainnet.

## Design Decision: Stronghold Has No Conversion API, but SHx Has a Market on Stellar

The official Stronghold sources say nothing about converting SHx. Checked on 2026-12-04: the 18 pages of `docs.shx.stronghold.co` cover governance, the Ecosystem Development Program, and community guidelines, and none of the 10 repositories of the `strongholdpay` GitHub organization has conversion code (see [SHx Payment](https://github.com/nemorixgroup/Stronghold-Knowledge-Base/blob/main/docs-sdk/phase-2/shx-payment/README.md) for the detail).

What the official sources do show is that SHx trades on Stellar:

- The SHx page on `stronghold.co` lists StellarTerm and Lumenswap among the places where SHx is available, links a SHX/XLM market on StellarTerm, and says SHx liquidity pools add capital to its Merchant Financing product.
- A Horizon query for the asset, run on 2026-11-13, reported 409 liquidity pools holding about 103.3 million SHx, about 0.1% of the 100 billion supply.
- Horizon's path finder, queried on 2026-12-04, returned routes in both directions:

| Conversion | Best route | Amount delivered | Direct route |
|---|---|---|---|
| 100 XLM to SHx | direct | 3637.4888802 SHx | the only route |
| 10 USDC to SHx | through XLM | 3279.2149461 SHx | 3263.7353470 SHx |
| 100000 SHx to USDC | through XLM | 304.1810248 USDC | 300.7330276 USDC |

These are a snapshot: prices move, and no test asserts an amount.

A path payment is therefore a standard Stellar operation. The SHx-specific data comes from Stronghold and the mechanics from the Stellar documentation and `stellar_flutter_sdk`, the same split as every earlier release. The USDC issuer used in the example and in the Mainnet quote tests is the one Circle publishes for Stellar.

## Design Decision: Strict Send Only

Stellar has two path payment operations. In a strict send the amount sent is exact and a minimum to receive protects the sender. In a strict receive the amount received is exact and a maximum to send protects the sender. Only strict send is implemented:

- **The caller decides exactly what leaves the account**, and sets the floor of what comes back.
- **The code that moves money and cannot be verified with SHx on Testnet is smaller.** The real SHx issuer only exists on Mainnet.
- **Strict receive ("the recipient gets exactly X") is a later piece.** The error code for its price limit, `op_over_source_max`, is already mapped to the same reason.

## Design Decision: SHx on Exactly One Side

Both assets must be XLM or issued assets (a code and an issuer), and SHx must be on exactly one side: with neither it is not an SHx conversion, and with both it is a plain payment ([SHx Payment](https://github.com/nemorixgroup/Stronghold-Knowledge-Base/blob/main/docs-sdk/phase-2/shx-payment/README.md)). Anything else, such as a pool share, is rejected as `invalidAssetPair`. SHx is matched on code and issuer together, never on the code alone.

The source and the destination may be the same account, which is how an account converts its own funds, and it is the default. Stellar's documentation excludes only one case: the same destination and asset as the source and the sent asset, which would work as a loan for the length of the operation.

## Design Decision: Quote, Then Send With an Explicit Minimum

Quoting and sending are separate calls, so a screen can show the price before the user confirms. A quote is a reading of the market, not a promise, and the minimum is what protects against the gap. So `destinationMin` is required and has no default: the price limit is always the caller's decision.

- **A tolerance helper.** `ShxPathQuote.minimumDestinationAmount(slippageBasisPoints)` applies a tolerance (100 is 1%) to the quoted amount. The arithmetic is exact, in stroops: a `double` cannot hold 19 significant digits, the same reason as in [SHx Payment](https://github.com/nemorixgroup/Stronghold-Knowledge-Base/blob/main/docs-sdk/phase-2/shx-payment/README.md). It rounds down, never gives less than one stroop, and accepts 0 to 9999.
- **The route is found again at send time.** If the best price available already falls below `destinationMin`, the call fails with `priceLimitExceeded` before submitting, so no fee is spent. The market can still move between that check and the network, and the network enforces the minimum with the same code.
- **Only the hash is returned.** The amount actually received is not read from the result.

Stellar's documentation describes the parameters and the protective role of the limits, and Horizon's endpoint for strict send lists only the paths that satisfy the amount sent.

## Design Decision: The Best Route Is Chosen Explicitly

Horizon returns every route it finds, and the direct one is not always the best: in two of the three quotes above, the route through XLM delivered about 0.5% and about 1.1% more. In those responses the best route came first, but the documentation pages read do not state that results are ordered, and the example in the `stellar_flutter_sdk` documentation takes the first record.

`PaymentSupport.bestPath` chooses the route that delivers the most, comparing exact amounts in stroops, not as text and not by position. It skips records with an amount that is zero or not valid, and keeps the first of two equal routes. It is tested with routes that arrive out of order, and with amounts that sort differently as text (`9.5000000` against `10.0000000`).

A route has at most 5 intermediate assets, according to Stellar's result codes, and the SDK throws if an operation is built with more. In the three quotes above it was at most one (XLM).

## Design Decision: The Error Codes

`ShxPaymentException.fromPathResultCodes` maps Horizon result codes, and is public so that callers who build their own transaction with `buildStrictSendOperation` get the same typed errors.

| Result code | SDK code |
|---|---|
| `tx_insufficient_balance` | `insufficientXlmForFee` |
| `op_no_destination` | `destinationNotFound` |
| `op_no_trust` | `destinationNoTrustline` |
| `op_src_no_trust` | `sourceNoTrustline` |
| `op_underfunded` | `insufficientSendAsset` |
| `op_line_full` | `destinationLimitReached` |
| `op_too_few_offers`, or no route found by the quote | `noPathFound` |
| `op_under_dest_min`, `op_over_source_max` | `priceLimitExceeded` |
| anything else (`op_cross_self`, `op_malformed`, `op_no_issuer`, the authorization codes, `tx_bad_seq`, ...) | `rejected`, with the raw codes |

- **Evidence for the texts.** `op_too_few_offers`, `op_cross_self`, and `op_over_source_max` were checked in Horizon's source. `op_under_dest_min` was not found there, and sources disagreed on its spelling (`op_under_dest_min` or `op_under_destmin`), so both were accepted at first. A Testnet test then provoked the failure and Horizon answered `op_under_dest_min`. The other spelling came from a third-party source, and it was removed.
- **`insufficientSendAsset` is separate from `insufficientShx`.** In a conversion the asset being sent is not necessarily SHx, and `op_underfunded` means a shortage of that asset. As in [SHx Payment](https://github.com/nemorixgroup/Stronghold-Knowledge-Base/blob/main/docs-sdk/phase-2/shx-payment/README.md), two Stellar pages describe `op_underfunded` differently (lumens, or funds of the asset); the second is the one used.
- **An asset that does not exist is not an error in Horizon.** It answers with an empty list, so a quote on Testnet, where SHx does not exist, reports `noPathFound`.
- **No authorization codes are mapped.** For the SHx side they cannot occur (its issuer's flags are immutable, see [SHx Payment](https://github.com/nemorixgroup/Stronghold-Knowledge-Base/blob/main/docs-sdk/phase-2/shx-payment/README.md)); for the other asset it depends on its issuer, which was not checked. They fall under `rejected`.

## Design Decision: The Same Failure Rules as SHx Payment

`sendStrictSend` never retries and uses the same three outcomes as `ShxPayment.send`: an exception before submitting means nothing was sent, a rejection with result codes is definitive, and `outcomeUnknown` (an exception from the submission, or a failure without result codes) means the conversion may have been applied and carries the hash. The reasons are in [SHx Payment](https://github.com/nemorixgroup/Stronghold-Knowledge-Base/blob/main/docs-sdk/phase-2/shx-payment/README.md).

- **The destination is checked, the source is not.** The destination must exist and hold the asset it will receive (any asset, matched on code and issuer; XLM always). The source is left to the network: `sourceNoTrustline` and `insufficientSendAsset`.
- **The source must be `shxReady`**, which is stricter than the network requires when SHx is only the asset received into someone else's account. It keeps one criterion across the package.
- **The submit-and-classify block repeats the one in `ShxPayment.send`.** Neither is run by a test with SHx yet, and moving code that moves money without a safety net is a risk, so it is marked with a `TODO` to be shared after a Mainnet pass.
- **No memo in this version.**

## Design Decision: Shared Helpers and the Asset Re-export

The address check, the account lookups, and the exact amount arithmetic that `ShxPayment` kept to itself moved into two internal helpers, `PaymentSupport` and `StellarAmount`, shared with `ShxPathPayment`. They are not exported. It was a mechanical move, protected by the existing unit and integration tests, and `ShxPayment` behaves the same.

`Asset` is now re-exported from the package barrel, because it appears in the new signatures, the same criterion as `KeyPair`, `Network`, and `StellarSDK`. It is a common name, so the chance of a clash with another package is higher, and it is solved the same way: hide it or use an import prefix.

## Design Decision: Testnet Proves What It Can With a Market of Its Own

SHx does not exist on Testnet, so a conversion that involves it can only stop early there. The integration tests do three things:

- **Stopping early.** A quote reports `noPathFound`; a destination that does not exist, one without the trustline, and a missing route are reported, and the last two leave the source's sequence number and XLM balance unchanged, so nothing was sent. Valid inputs at their limits (one stroop, the largest amount) get past validation and reach the destination lookup.
- **A market of its own.** An issuer creates two assets, a maker offers one for the other at a fixed price, and a sender converts through that offer: 10 AAA, with a minimum of 19, delivers exactly 20 BBB. With a minimum of 25, Horizon answers `op_under_dest_min`. With no route to a third asset, it answers `op_too_few_offers`. This exercises the same Horizon route lookup, `buildStrictSendOperation`, signing, submission, and result codes, with assets that Testnet can complete. It exercises the SDK calls that `sendStrictSend` makes, not `sendStrictSend` itself.
- **Read-only quotes on Mainnet.** XLM to SHx, USDC to SHx, and SHx to USDC each return a usable quote. They send nothing and cost nothing, and they check the shape of a quote and never its amount.

One of these tests failed in CI, once, with "Horizon reported no route", even though the same run had seen the route a moment earlier. The cause was not confirmed. The working hypothesis is that Horizon is eventually consistent and a request can be served by an instance that has not indexed a new offer yet. The test now asks for the route until it shows up, and reads the receiver's balance until it shows the expected amount. It passed in CI afterwards, in one run, which does not prove the cause.

## What 0.0.8-dev Tests Actually Check

Unit tests, no network (138):

1. `Asset` is reachable through the package barrel (1 test).
2. `StellarAmount` validates 10 amounts and rejects 23, parses to stroops (4 tests), formats from stroops (5 tests), and round-trips 5 amounts (47 tests in all).
3. `PaymentSupport` accepts a valid address and rejects nine malformed ones; accepts XLM, issued assets with codes of up to 4 and of 5 to 12 characters, and rejects a pool share; recognizes SHx and rejects four lookalikes; names assets in messages (22 tests).
4. `PaymentSupport.bestPath` picks the best route even if it is last, compares exact amounts and not text, skips records that are zero or not valid, returns null when there is none, and keeps the first of two equal routes (7 tests).
5. `ShxPaymentException.fromPathResultCodes` classifies 18 result-code cases, defaults the operation codes to an empty list, and reads `op_underfunded` differently from a plain payment (20 tests).
6. `ShxPathQuote.minimumDestinationAmount` gives the expected amount for six tolerances, uses exact arithmetic at the largest amount, and rejects a tolerance outside 0 to 9999 and an invalid quoted amount (10 tests).
7. `buildStrictSendOperation` builds the operation with the given assets, amounts, and account, and carries the route (2 tests).
8. `quoteStrictSend` rejects four invalid pairs and seven invalid amounts before any request (11 tests).
9. `sendStrictSend` rejects a source that is not `shxReady` (and checks it first), invalid pairs, bad destinations, and invalid `sendAmount` and `destinationMin`, in the documented order (18 tests).

Integration tests (13, plus 1 skipped):

10. Seven on Testnet, where SHx does not exist: two quotes with no route, a destination that does not exist, one without the trustline and nothing sent, a missing route and nothing sent, and two amounts at their limits.
11. Three read-only quotes on Mainnet.
12. Three on Testnet with assets of its own: a conversion that completes along the route, a price below the minimum, and a missing route.

Skipped (1):

13. A successful conversion with SHx. It needs a funded Mainnet account holding SHx.

## Out of Scope for 0.0.8-dev

- **The success path.** Five behaviors now wait for one pass with a funded Mainnet account: the trustline, the bootstrap, a non-zero SHx balance, the SHx payment, and this conversion.
- **The steps of `sendStrictSend` after the route lookup**: the check of the minimum, building along the route, signing, and submitting are not run by a test with SHx.
- **A trustline check that comes back true for an issued asset.** The check that the destination holds an issued asset is exercised only in the case where it does not, and in the case of XLM. The case where it does needs an account with a trustline; Testnet could do it with the assets of its own, and no test does yet.
- **The `outcomeUnknown` path**, here and in `ShxPayment.send`.
- **Strict receive, and any memo.**
- **Muxed and contract destinations**, as in [SHx Payment](https://github.com/nemorixgroup/Stronghold-Knowledge-Base/blob/main/docs-sdk/phase-2/shx-payment/README.md).
- **The amount actually received.** Only the hash is returned.
- **Checking the source's balance before sending**, and any default tolerance.
- **A route chosen by the caller.** `buildStrictSendOperation` accepts one, but the SDK throws if it has more than 5 assets, and that failure is not a typed error.

## Related

- [SHx Payment](https://github.com/nemorixgroup/Stronghold-Knowledge-Base/blob/main/docs-sdk/phase-2/shx-payment/README.md)
- [SHx Trustline](https://github.com/nemorixgroup/Stronghold-Knowledge-Base/blob/main/docs-sdk/phase-2/shx-trustline/README.md)
- [Balance Queries](https://github.com/nemorixgroup/Stronghold-Knowledge-Base/blob/main/docs-sdk/phase-2/balance-queries/README.md)
- [Bootstrap for SHx](https://github.com/nemorixgroup/Stronghold-Knowledge-Base/blob/main/docs-sdk/phase-2/account-bootstrap-helpers/README.md)

## Sources

- Stronghold, SHx documentation index: <https://docs.shx.stronghold.co/llms.txt>
- Stronghold, SHx page: <https://stronghold.co/shx>
- Stronghold, GitHub organization: <https://github.com/orgs/strongholdpay/repositories>
- Stellar documentation, path payments: <https://developers.stellar.org/docs/encyclopedia/path-payments>
- Stellar documentation, path payments guide: <https://developers.stellar.org/docs/build/guides/transactions/path-payments>
- Stellar documentation, list of operations: <https://developers.stellar.org/docs/learn/fundamentals/transactions/list-of-operations>
- Stellar documentation, path payment strict send result codes: <https://developers.stellar.org/docs/data/apis/horizon/api-reference/errors/result-codes/operation-specific/path-payment-strict-send>
- Stellar documentation, path payment strict receive result codes: <https://developers.stellar.org/docs/data/apis/horizon/api-reference/errors/result-codes/operation-specific/path-payment-strict-receive>
- Stellar documentation, list strict send payment paths: <https://developers.stellar.org/docs/data/apis/horizon/api-reference/list-strict-send-payment-paths>
- Stellar documentation, assets and amount precision: <https://developers.stellar.org/docs/learn/fundamentals/stellar-data-structures/assets>
- Stellar, Horizon result code texts (`codes` package): <https://github.com/stellar/go/blob/f2cd035e1031/services/horizon/internal/codes/main.go>
- Circle documentation, USDC contract addresses: <https://developers.circle.com/stablecoins/usdc-contract-addresses>
- `stellar_flutter_sdk`, path payments example: <https://github.com/Soneso/stellar_flutter_sdk/blob/master/documentation/sdk_examples/path_payments.md>
- `stellar_flutter_sdk`, `PathPaymentStrictSendOperation`: <https://pub.dev/documentation/stellar_flutter_sdk/latest/stellar_flutter_sdk/PathPaymentStrictSendOperation-class.html>
- `stellar_flutter_sdk`, `PathResponse`: <https://pub.dev/documentation/stellar_flutter_sdk/latest/stellar_flutter_sdk/PathResponse-class.html>
