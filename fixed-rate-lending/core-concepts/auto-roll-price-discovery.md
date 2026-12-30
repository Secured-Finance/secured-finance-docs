---
description: >-
  How the quarterly roll price is determined — fairly, in any liquidity
  condition
---

# 💰 Auto-Roll Price Discovery

The auto-roll price determines the rate at which matured positions roll into the nearest 3-month market. It is calculated by a **waterfall** designed to produce a fair, manipulation-resistant price whatever the liquidity conditions:

| Condition                            | Price source                                                                                                                                                             |
| ------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Six-hour VWAP available**          | Use the volume-weighted average price over the six hours before maturity, subject to a band around the adjusted reference price when available.                          |
| **No VWAP; previous roll available** | Use the destination market’s last eligible reference before maturity, adjusted to the scheduled roll time. Limit it to the band around the adjusted previous roll price. |
| **No VWAP or eligible reference**    | Use the previous roll price adjusted for the current term, if available.                                                                                                 |
| **First roll without VWAP**          | Use the adjusted pre-maturity reference, or the initial price in the auto-roll log if no reference is available.                                                         |

## Example (normal conditions)

Trades in the 6-hour window before a market matures:

| Volume (USDC) | Price |
| ------------- | ----- |
| 10,000        | 99.20 |
| 25,000        | 99.15 |
| 15,000        | 99.25 |

$$
\text{VWAP} = \frac{10{,}000 \times 99.20 + 25{,}000 \times 99.15 + 15{,}000 \times 99.25}{50{,}000} = 99.19
$$

If the price falls within the reference band, positions roll at 99.19 before fees.

## Manipulation resistance

* The **6-hour window** makes it expensive to hold prices at an artificial level long enough to matter.
* **Volume weighting** means influencing the price requires real size, at real risk.
* If the roll is delayed, trades after maturity cannot set the fallback price. The reference band extends 100 unit-price points (1.00 on the displayed price scale) on either side of its center.

## Related

* [Fixed Maturity & Auto-Roll](fixed-maturity-and-auto-roll.md) — the roll mechanism itself
* [Mark to Market](liquidation/mark-to-market.md) — how Mark Price is computed
* [Genesis Value & Compound Factor](../advanced-topics/orderbook-deep-dive/genesis-value-and-compound-factor.md) — how rolls are applied without per-position gas costs
