# ⛑️ Contract Upgrade History

Dates and execution times are UTC. Upgrade transactions record deployment; configuration observations below record only the state checked at the stated date or block.

## 29 December 2026 — Lending valuation and withdrawal checks

When the six-hour VWAP is unavailable, auto-roll pricing now uses reference data from before maturity rather than later trades. Emergency settlement uses a consistent valuation reference for each maturity, falling back to the market price if no reference exists.

Accounts with no debt or open borrow orders in any currency can withdraw available deposits without a fresh oracle price. Funds committed to lending remain unavailable. Accounts with borrowing exposure still require fresh prices.

### Execution transactions

* [Ethereum Mainnet — 05:04:23 UTC](https://etherscan.io/tx/0x924c6e7d360d8876ba8d619bae9e413b9464f949556e86c90e34d357fadc4a14)
* [Arbitrum One — 05:07:56 UTC](https://arbiscan.io/tx/0x09088ba09186cddb089e50f3f3822fb0f8eec4a46e77a2766d47eee0b97171c7)
* [Filecoin — 05:05:00 UTC](https://filecoin.blockscout.com/tx/0x3bebc4533a0cded6f9cb19f82de0775791e7318b90b5d7a6dadf8eab757270a3)

## 28 December 2026 — Filecoin collateral configuration

wpFIL is no longer accepted as collateral in Fixed-Rate Lending on Filecoin. This change does not affect the USDFC stablecoin protocol.

[Filecoin — 03:43:00 UTC](https://filecoin.blockscout.com/tx/0xde60b253f799cb633a632fe273daa91dc84210e2b561d1692b2e02faf6500f52)

## 21–22 December 2026 — Lending valuation update

[PR #472](https://github.com/Secured-Finance/contracts/pull/472) introduced a rate-limited reference price for position valuation and updated how rolled positions are offset against the nearest maturity. The latest trade price may differ from the price used for collateral and liquidation checks. No wallet migration is required.

### Execution transactions (UTC)

* Ethereum Mainnet — [Upgrade, 21 Dec 07:15:47](https://etherscan.io/tx/0x2a427c3f0c71299109c64aa599848d91e19627ffcdc26916e965e05abc720606) · [Migration, 22 Dec 02:25:59](https://etherscan.io/tx/0xd1363b93fbb728ab57b8a98e3d5669368ca94a9246343d998dcec0a2c2445640)
* Arbitrum One — [Upgrade, 21 Dec 07:15:52](https://arbiscan.io/tx/0xada9db29f3c179c5e7d600656c2d0ac551b284753d861d3057b001e9aec3e36e) · [Migration, 22 Dec 02:26:59](https://arbiscan.io/tx/0x0d455c54799166d4dae31eaf07e8522f38af50eb7081eb644212b048ab4bd1a8)
* Filecoin — [Upgrade, 21 Dec 07:18:00](https://filfox.info/en/tx/0x564cbb48ac27d27b2e55fb273a97fef2ce681acd26fbe4f97e95bd4d3d80ff8e) · [Migration, 22 Dec 02:30:00](https://filfox.info/en/tx/0x281815866330a16f7bfa453317e3ba4c276ed08a65e05f49a95e3ac5d3a812cb)

## 24–26 November 2026 — Security update: ZC token withdrawal limits

The Fixed-Rate Lending contracts were upgraded on Ethereum Mainnet, Arbitrum One and Filecoin.

### Changes

* [PR #468](https://github.com/Secured-Finance/contracts/pull/468) limits ZC token withdrawals to the collateral available to the account. Collateral valuation and liquidation no longer use prices from trades in the current block. Lending markets expose the live price through `getLiveUnitPrice`.
* [PR #470](https://github.com/Secured-Finance/contracts/pull/470) removes temporary maintenance functions, the one-argument `getTotalCollateralAmount(address)`, and `migrateOrderChunks`.

### Background

On 21 November, a gap in the ZC token withdrawal limit was used on Filecoin to liquidate an account. The loss, about $15,000, was covered by the protocol reserve fund. No other accounts were affected. Trading was paused on 22–23 November and resumed on 26 November after the upgrades were complete; TokenVault deposits and withdrawals remained available. The affected positions on Filecoin were corrected on 25 November.

### User impact

* No position migration is required.
* Integrators should use the updated ABI and replace `getTotalCollateralAmount(address)` with `getTotalCollateralAmount(address,bool)`. Passing `false` returns the same valuation-price amount as the removed function; `true` uses the conservative prices applied to risk-increasing actions.
* Markets reopened on 26 November 2026 (UTC).

### Execution transactions

Successful contract upgrades on 24 November 2026 (UTC):

* [Ethereum Mainnet — 16:33:35 UTC](https://etherscan.io/tx/0xcab1471245d64461a55dda54daac9b4a764baeb1a278277eba1cfb0daefef9bc)
* [Arbitrum One — 16:36:13 UTC](https://arbiscan.io/tx/0x942a12096c7e3191d3da61d896528f95b3a92123b3053a27c704559c9b722b32)
* [Filecoin — 16:39:00 UTC](https://filecoin.blockscout.com/tx/0x43406e23e8553bfe60c5a55465b12443d83040f5ed4e9ea69c5cfc0595216fac)

Successful contract upgrades on 26 November 2026 (UTC):

* [Ethereum Mainnet — 07:01:59 UTC](https://etherscan.io/tx/0x0fe6fe4f3a7b308ac41f445753e77273f234b3536cf260c479f636649428e9d8)
* [Arbitrum One — 07:01:45 UTC](https://arbiscan.io/tx/0xee3376f2d4528ff5252a6a24d3bad2bedd5e7a014f584fd20c90aa2eb7e9eccd)
* [Filecoin — 07:01:30 UTC](https://filecoin.blockscout.com/tx/0x5a5dd8aef3155253de8f77499754dad97ab55efaaa3c869f07ef474c0fc63723)

## 16 November 2026 — Consistent position valuation before and after cleanup

The Fixed-Rate Lending contracts were upgraded on Ethereum Mainnet, Arbitrum One and Filecoin.

### Changes

* [PR #465](https://github.com/Secured-Finance/contracts/pull/465) values a vault balance and filled orders in the same maturity as one net position before a price is applied. Position valuation is consistent before and after cleanup.
* Valuation reverts if a non-zero stored balance has a maturity that differs from its order book.

### User impact

No position migration is required. Accounts holding offsetting positions in one maturity may see lower reported debt before cleanup than under the previous calculation.

### Execution transactions

Successful contract upgrades on 16 November 2026 (UTC):

* [Ethereum Mainnet — 06:29:47 UTC](https://etherscan.io/tx/0x969839eae10b0619d5219da2a00f906f979f62a8d6ad6b1e9c190f5b10002fe8)
* [Arbitrum One — 06:30:16 UTC](https://arbiscan.io/tx/0xc7b18a94ce3226ad12c3f0de33caff0706530b0d19c9b20080cebaa49dc059f9)
* [Filecoin — 06:31:00 UTC](https://filecoin.blockscout.com/tx/0x3278ad112bff2b959a697b183e92acf5a743727efc48453da806ed785807baef)

## 13 November 2026 — Minimum collateral base price applied per maturity

The Fixed-Rate Lending contracts were upgraded on Ethereum Mainnet, Arbitrum One and Filecoin.

### Changes

[PR #464](https://github.com/Secured-Finance/contracts/pull/464) corrects debt valuation when positions across maturities are aggregated:

* Debt is valued using the applicable maturity's [minimum collateral base price](https://docs.secured.finance/fixed-rate-lending/advanced-topics/base-price-adjustment). Before a position rolls, its source maturity's floor applies; after conversion, the destination maturity's floor applies.
* The floor applies to debt only, not to lending positions.
* A market with no established price values positions at par (100.00).

### User impact

No position migration is required. If a market trades below its base price, borrowers in that maturity need the collateral implied by the base price. Check your coverage in Portfolio.

### Execution transactions

Successful contract upgrades on 13 November 2026 (UTC):

* [Ethereum Mainnet — 09:08:35 UTC](https://etherscan.io/tx/0x92e28d8c8755b602617c83b71ebf8a542e47ffa197834fdc00ed753b05af0516)
* [Arbitrum One — 09:10:17 UTC](https://arbiscan.io/tx/0x45892135732bc085edfd41a8c432c9274b43ab0a583746ed15afcc491038ad77)
* [Filecoin — 09:24:00 UTC](https://filecoin.blockscout.com/tx/0x1930ed873c8fee0662cee7bcef2a749c7ab5d4474f9a4d215d5fe9e6c67d60ac)

## 6 November 2026 — Circuit-breaker security update

On 6 November 2026, we strengthened the circuit-breaker safeguards against excessive price movements within a single block. Fixed-Rate Lending trading, deposits and withdrawals were temporarily paused as a precaution while the update was prepared and deployed.

The update was deployed on Ethereum Mainnet, Arbitrum One and Filecoin.

### Changes

* LEND and BORROW thresholds use a common reference based on up to three previous reliable block prices. Current-block trades do not change that reference within the block.
* Active-market limit orders must satisfy the applicable circuit-breaker bounds and the existing order-price range. An out-of-range limit order is rejected before any fill, even if matching liquidity is available at permitted prices.

### User impact

Users should place active-market limit orders within the permitted price range. Integrators should use the updated ABI, including the `referenceUnitPrice` return value.

This November entry documents price-reference and order-placement hardening. For the September incident’s cause and recovery, see [Recovery & Verification](security-and-incident-reports/incident-recovery-and-verification.md) and the [September incident postmortem](https://medium.com/secured-finance/postmortem-the-september-2026-lending-protocol-incident-and-our-recovery-28bd48e68f22).

### Execution transactions

Successful contract upgrades on 6 November 2026 (UTC):

* [Ethereum Mainnet — 07:14:35 UTC](https://etherscan.io/tx/0xbbfdf27f7faadbbfbfd87066f5724f106bb9c8b81953e5e0bb52ecc43973b62e)
* [Arbitrum One — 07:15:08 UTC](https://arbiscan.io/tx/0xe5574f1fe6509d3cc7ec6e39c43af91e8e8fe912b33c0a223b910205c5d30d6d)
* [Filecoin — 07:51:30 UTC](https://filecoin.blockscout.com/tx/0x8101ed5a49883af7d79bae36afc1bb6a3157f06de17c871c9120846c3fd532fe)

Code reference: [Contracts #460](https://github.com/Secured-Finance/contracts/pull/460).

## 23 October 2026 — Pre-order minimums and withdrawal accounting

The Fixed-Rate Lending contracts were upgraded on Ethereum, Arbitrum and Filecoin.

### Changes

* [PR #447](https://github.com/Secured-Finance/contracts/pull/447) adds configurable minimum pre-order amounts per currency to reduce negligible-value order spam.
* [PR #450](https://github.com/Secured-Finance/contracts/pull/450) improves withdrawal calculations so small borrowing balances remain accounted for and full deposits can be withdrawn when sufficient collateral remains.

### User impact

No position migration is required. Integrations using `cleanUpAllFunds(address)` should use the currency-specific `cleanUpFunds(bytes32,address)` instead.

### Execution transactions

Successful executions on 23 October 2026 (UTC):

* [Ethereum Mainnet](https://etherscan.io/tx/0xf4df07a16be0f8bf6afb79172afb9eb0965b1df48c2d3a325b3ec9683ce6c25f) — 00:31:11 UTC
* [Arbitrum One](https://arbiscan.io/tx/0x1410fd6d7a69a0d84c5058d25499fd69454b58f4aa34c5cd6b23524974b3a70b) — 00:31:34 UTC
* [Filecoin](https://filecoin.blockscout.com/tx/0xb56e4cef7f3ca586884913605e0c1aafbe95c715e4d26d3d6f806b2124ebd58b) — 00:32:30 UTC

## October 2026 — Recovery and reopening

Recovery-related contract updates were executed on Ethereum, Arbitrum and Filecoin.

### Changes

Corrections executed on 15 October under [PR #444](https://github.com/Secured-Finance/contracts/pull/444) cleared residual order-book entries and reversed an affected Filecoin fill. The subsequent [PR #446](https://github.com/Secured-Finance/contracts/pull/446) cleanup removed temporary recovery functionality and restored order-estimation functions.

### User impact

Markets and TokenVaults reopened on 16 October following production-state verification. See [September 2026 Incident: Recovery & Verification](security-and-incident-reports/incident-recovery-and-verification.md) for correction results, verification scope and supporting evidence.

### Execution transactions

Cleanup upgrade executions:

* [Ethereum](https://etherscan.io/tx/0xf2450208223b161a4d2242b7823915f164e99d248c7c9aa544283ad5e01c3ca2)
* [Arbitrum](https://arbiscan.io/tx/0x9d7e05e40ef4b294c1730345a27128b46b56c8002ff713dea7934d395df4193f)
* [Filecoin](https://filecoin.blockscout.com/tx/0x6a5943d4c848a01e0ab0b053ced64f40fe301c5e32a4fcccfd391c4e9d412eba)

## 24 September 2026 — Order-book and recovery tooling update

The engineering team confirmed execution on Ethereum Mainnet, Arbitrum One and Filecoin on 24 September 2026 (UTC).

### Changes

Source reference: Contracts PR #435, merged into develop on 24 September 2026.

[Contracts PR #435 - view changes on GitHub](https://github.com/Secured-Finance/contracts/pull/435)

Merge commit: 68d29760d53891f8a4e89069b1de6831febea54b

Changes include revised order-book tree removal and rebalancing, chunk metadata, order-price and growth limits, batched Itayose, recovery tooling, and TokenVault safeguards.

### User impact

This deployment made the revised order-book and recovery tooling available. For completed recovery actions and reopening, see the October entry and [Recovery & Verification](security-and-incident-reports/incident-recovery-and-verification.md).

### Execution transactions

**Ethereum Mainnet**

Ethereum: successful execution on 24 September 2026 at 22:47:59 UTC, block 26,050,390.

[View Ethereum transaction](https://etherscan.io/tx/0x03a64f5fc22a8e1b58e925509bd5cdc7cb2d0207600388373e64de58a9679204)

**Arbitrum One**

Arbitrum: successful execution on 24 September 2026 at 23:11:00 UTC, block 508,590,941.

[View Arbitrum transaction](https://arbiscan.io/tx/0xce98babc6739dfbee481efe13685df3110f6cbb21f22941782ceaaf964edd279)

**Filecoin**

Filecoin: both upgrade transactions were successfully executed through the multisig wallet.

[View Filecoin execution 49](https://glif.io/en/tx/bafy2bzaceddjkucs54nmddhjoanmsxw2ayqqllk5onp4asoab2dnrcfbqckcm)

[View Filecoin execution 50](https://glif.io/en/tx/bafy2bzacebkbpgyn5vpvegaowusje5gy37uh2t2aw5wapcnegfo5px54xh35a)

Integrators should check deployed implementations and corresponding ABIs. Earlier upgrades can be inspected via explorer Past Implementations views and controller upgrade events.

## Filecoin oracle migration to RedStone <a href="#filecoin-oracle-updates" id="filecoin-oracle-updates"></a>

Following the discontinuation of Pyth price oracle support on Filecoin, the Fixed-Rate Lending protocol migrated its FIL, iFIL and wpFIL price feeds to RedStone.

### Changes

FIL, iFIL and wpFIL lending collateral feeds migrated from Pyth-based pricing to RedStone-based pricing.

### User impact

Collateral valuation for these assets uses the replacement price-feed paths. Dated observations of those paths are recorded below.

### Execution transactions

Fixed-Rate Lending: all three price-feed updates for FIL, iFIL and wpFIL were successfully executed through the multisig wallet (transactions 51, 52 and 53).

Execution dates: see the linked transactions.

[View execution 51](https://glif.io/en/tx/bafy2bzaced6snlpq4qllbijh2wegxplsp45yifhiccuuzp5olayzatxlujiiy)

[View execution 52](https://glif.io/en/tx/bafy2bzacedoa4i6pmiqtxyc2vlhsajmmui34tgtxyo5xl4uxij2t3p5cl6oqa)

[View execution 53](https://glif.io/en/tx/bafy2bzaced6jvxha36jzpkhrqkyym6fek4sazwcwvqnmpkksikoxxcyzkyzjq)

## Configuration observations

These observations are separate from upgrade execution dates and are not a live configuration feed.

### 6 November 2026 — Filecoin collateral feed paths

At Filecoin block **6,523,328**, the CurrencyController feed paths were FIL → RedStone FIL/USD; iFIL → iFIL/FIL conversion × RedStone FIL/USD; and wpFIL → wpFIL/FIL conversion × RedStone FIL/USD. See [Collateral](../core-concepts/collateral.md) for the pricing mechanism.

### 6 November 2026, 23:34 UTC — Filecoin USDFC configured price

At Filecoin block **6,523,388**, USDFC used [StaticPriceAggregator](https://filfox.info/en/address/0x8aa14976161882e6853FAa93fB89324464aed8f1), returning **100000000 with 8 decimals** ($1). Its timestamp reflected the current block time, not a market-price update. This was a configured static valuation, not evidence of the traded USDFC/USD price.

Last updated: 26 November 2026 (UTC).
