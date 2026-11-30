# How the agent trades

The agent has two ways to see the market, and they decide what it can do on
each chain.

## Through the relay: Elysium and most chains

The board, the launchpad lanes, trending, coin pages and search come from the
relay at aether-app.xyz, which holds the market data key, so the Mac never
does. The data is a few seconds behind the chain.

On Elysium, HyperEVM, Base, Ethereum, Robinhood Chain, Arbitrum, Avalanche,
Arc and Stable you place paper trades in paper dollars, priced from relay data
and marked "relay-priced". Monad, X Layer, MegaETH and Tron have coin pages and
search only.

On Elysium the agent reads two things itself: the network status (chain id,
block, gas price) and the HYPE balance of your vault's address. Both go
through public nodes tried in turn, and neither can send a transaction.

## Read trade by trade: BNB Chain and Solana

The rule-based trader needs every trade of every new coin, so it reads the
chain directly. That engine exists for BNB Chain (Four.meme and Flap, paper
only, in BNB) and Solana (pump.fun, paper in SOL, and live behind the arming
phrase, never run yet). One switch picks which of the two the trader works on;
each keeps its own paper account.

| Chain | In the Mac app |
| --- | --- |
| Elysium and the relay chains | The board, coin pages and paper trades in paper dollars, priced from the relay. Elysium's own trading engine comes later. |
| BNB Chain | Read trade by trade from the chain (Four.meme, Flap); the rule-based trader works here on paper, in BNB. |
| Solana | pump.fun read trade by trade; the trader on paper in SOL, live trading behind a typed phrase at the Mac (never run yet). |

## The trader

Fourteen strategies (one adjusts itself), a hard stop, a clip on a volume
spike, a timed runner, fee checks, and no entries while the feed runs behind
the chain. Every closed trade is filed in memory with its reasons, and the
Brain app draws what the agent has learned as a map.

## Sim Lab

Record the live feed to a tape, then race every strategy on it. The same tape,
seed and settings always give the same result.

## Launching from the Mac

Launching from the Mac is on Pump.fun (Solana) only, from wallets that come
from one recovery phrase, and a dry run until you arm it. Launching on Elysium
happens at [aether-app.xyz/launch](https://aether-app.xyz/launch).

## Not done yet

- No trader and no live trading on Elysium yet.
- No strategy has shown a repeatable edge. Paper results on Solana are losses.
- Live trading has never been run with real money.
- Relay-priced paper trades use prices that are seconds old. Real fills would
  differ.
