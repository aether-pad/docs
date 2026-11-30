# Robinhood Chain

> **Launching: coming soon.** The Aether contracts are not deployed on
> Robinhood Chain yet. Trading works today.

| | |
| --- | --- |
| Chain id | 4663 |
| Gas coin | ETH |
| Launching | Coming soon, on the Aether contracts (Uniswap v4) |

## Trading

Pick Robinhood Chain in the chain dropdown and every page follows: Discover, the
Trenches, coin pages, Portfolio and Wallets. Your EVM wallets have the same
address on Robinhood Chain as on every other EVM chain; fund one with ETH.

A buy pays with ETH from your Robinhood Chain wallet. Swaps go through KyberSwap first and OpenOcean second. Before the server signs, it reads the swap back and checks it: the right router, exactly the coins and amount you asked for, paid to your own wallet, with a minimum out no lower than your slippage allows. A sale approves exactly the amount sold, to that router only.

On a coin page you can also pay with SOL from a Solana wallet: it is bridged
in the same order. Every fee is on the ticket before you press. Quick buy,
presets and the never-twice rule work as on [Elysium](../elysium/trading.md).

## Good to know

Stock tokens exist on Robinhood Chain. Each is tested as a pair before it is listed, because some limit who may hold or move them.

## Launching

Launching opens on Robinhood Chain once the Aether contracts are deployed and
every launch type has been tested there on mainnet, as on Elysium. The launch page already shows the addresses the contracts will have on Robinhood Chain, worked out from a rehearsal of the deploy, so anyone can check them before it happens. They are in [aether-pad/contracts](https://github.com/aether-pad/contracts/tree/main/robinhood).

Until then, see [Launching on Elysium](../elysium/launching.md) for how a
launch works and what the sixteen launch types do.
