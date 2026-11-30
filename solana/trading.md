# Trading on Solana

An order is built by a trading route, signed by the server for your wallet,
and sent. Every fee is on the ticket before you press.

## Slippage and fees

- **Slippage**: how far the price may move before the order fails, 0.5% to
  50%.
- **Priority fee**: what you pay the network to go first, up to 0.05 SOL.
- **Jito tip**: what you pay to land through Jito, up to 0.05 SOL. A tip of 0
  turns Jito off.

## Quick buy and presets

Discover and every Trenches column have a quick-buy amount, in SOL, kept in
this browser. One press buys that much from your wallet. Turn on **ask before
every trade** in Settings to be asked first.

Three saved sets of slippage and fees, P1, P2 and P3, sit in the bar along the
bottom; quick buys and the ticket use the active one.

## The Trenches

On Solana the Trenches show Pump.fun coins by default: new, almost bonded, and
migrated to PumpSwap. See [The Trenches](../elysium/trenches.md) for how to read
a card and use the filters.

## Never twice

Every press carries its own key, so a double press never trades twice, and
every step is saved before it is sent: after a restart an order is followed,
never sent again.
