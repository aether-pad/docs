# Avalanche

> **Launching: coming soon.** The Aether contracts are not deployed on
> Avalanche yet. Trading works today.

| | |
| --- | --- |
| Chain id | 43114 |
| Gas coin | AVAX |
| Launching | Coming soon, on the Aether contracts (Uniswap v4) |

## Trading

Pick Avalanche in the chain dropdown and every page follows: Discover, the
Trenches, coin pages, Portfolio and Wallets. Your EVM wallets have the same
address on Avalanche as on every other EVM chain; fund one with AVAX.

A buy pays with AVAX from your Avalanche wallet. Swaps go through KyberSwap first and OpenOcean second. Before the server signs, it reads the swap back and checks it: the right router, exactly the coins and amount you asked for, paid to your own wallet, with a minimum out no lower than your slippage allows. A sale approves exactly the amount sold, to that router only.

On a coin page you can also pay with SOL from a Solana wallet: it is bridged
in the same order. Every fee is on the ticket before you press. Quick buy,
presets and the never-twice rule work as on [Elysium](../elysium/trading.md).

## Good to know

AVAX can't be bridged back to SOL from here yet. It stays in your Avalanche wallet; send it to any address from the Wallets page.

## Launching

Launching opens on Avalanche once the Aether contracts are deployed and
every launch type has been tested there on mainnet, as on Elysium. The expected addresses for Avalanche are published in [aether-pad/contracts](https://github.com/aether-pad/contracts/tree/main/avalanche) once the deploy has been rehearsed there.

Until then, see [Launching on Elysium](../elysium/launching.md) for how a
launch works and what the sixteen launch types do.
