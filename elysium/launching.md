# Launching a coin on Elysium

The [Launch](https://aether-app.xyz/launch) page follows the chain you are on.
On Elysium a coin is made on the Aether contracts with one of sixteen rules
for its fees. On Solana it is made through Pump.fun (see
[Solana](../solana/launching.md)). Every other chain shows coming soon, with the
addresses its contracts will have.

## The four steps

1. **Choose the rule.** The launch type decides who gets the coin's share of
   every trade fee. It is written into the coin and can never change.
2. **Write the charter.** Name, ticker, picture, description, links, and what
   the rule needs (a team's wallets, a treasury, an account, a destination
   chain).
3. **Fees and first buy.** Pick the trade fee tier and the [pair](pairs.md),
   and an optional first buy, which stops at 5% of the supply.
4. **Pay and seal it.** Pay with HYPE from your Elysium wallet. One
   transaction makes the coin and its own pool, with the liquidity locked for
   good.

## The trade fee

A tier picked at launch and locked, taken on every buy and sell. The tiers,
and where each part of the fee goes, are on the [Fees](fees.md) page.

For the first 15 seconds of a coin's life a buyer pays a higher fee, starting
at 90% and stepping down to the tier, so snipers pay, not you. The coin page
shows the rate a buyer pays at that moment.

## The sixteen rules

### 0. Creator

The coin's share of every trade fee builds up for the wallet that creates it. You claim it on the coin page whenever you like, in the coin's pair. Nobody else is paid from it.

*Paid straight to the wallets fixed at launch.*

### 1. Team split

The coin's share of every trade fee is split between 2 and 10 wallets at the percentages you set, which must add up to 100%. The fee vault pays each wallet its part directly. The split is fixed at launch.

*Paid straight to the wallets fixed at launch.*

### 2. Treasury

The coin's share of every trade fee goes to one treasury wallet you name at launch. It can be a multisig, so a group decides how the money is spent. Anyone can push the balance to that wallet; nobody can send it anywhere else.

*Paid straight to the wallets fixed at launch.*

### 3. Holders

The coin's share of every trade fee fills a pot. The distributor pays the pot out to all real holders, in proportion to what they hold. Pools, the burn address and contracts are left out.

*Held in the coin's pot and paid out by rule.*

### 4. Buyback & burn

The coin's share of every trade fee fills a pot. The pot is spent buying the coin on the market, and those coins are burned on chain. Holders gain from a smaller supply; nobody is paid directly.

*Held in the coin's pot and paid out by rule.*

### 5. Auto-burn

The coin's share of every trade fee never waits anywhere: in the same trade it buys the coin from its own pool and burns what it bought, so the supply shrinks with each trade. Nobody is paid from it, and no bot has to act.

*Bought and burned inside every trade: no pot, nobody paid.*

### 6. Liquidity

The coin's share of every trade fee fills a pot. After the coin graduates, the distributor adds the pot to the coin's liquidity; before that, it buys the coin and burns it. Trading gets smoother as the coin grows.

*Held in the coin's pot and paid out by rule.*

### 7. Cashback

There is no creator fee. The coin's share of every trade fee is credited back to the traders, in proportion to how much they traded, and each trader claims their own cashback on the coin page.

*Held in the coin's pot and paid out by rule.*

### 8. Top 10 holders

The coin's share of every trade fee fills a pot. The distributor pays it to the 10 largest real holders, by how much each holds. Pools and contracts do not count as holders.

*Held in the coin's pot and paid out by rule.*

### 9. Cause

The coin's share of every trade fee goes to one wallet from a fixed list of causes, which you pick at launch. Anyone can push the balance to that wallet, and every payout is public on chain.

*Paid straight to the wallets fixed at launch.*

### 10. X or GitHub account

The coin's share of every trade fee is held in escrow for the X or GitHub account you name. It builds up until that account's owner signs in with it; their wallet is then linked on chain, the balance is theirs to claim and new fees go straight to them. Until then nobody can take it.

*Held in the coin's pot and paid out by rule.*

### 11. GitHub repo

Half of the coin's share of every trade fee is yours to claim. The other half fills a pot for the contributors of the GitHub repo you name, shared by their contributions. A contributor is paid once they sign in with GitHub; until then their share waits on chain under their account.

*Half claimed by the creator, half held in the coin's pot.*

### 12. Fork

Half of the coin's share of every trade fee is yours to claim. The other half buys the parent coin you name (a coin launched on Aether on the same pair) and burns it. It is a way to honour the coin yours comes from.

*Half claimed by the creator, half held in the coin's pot.*

### 13. Bag Work

The coin's share of every trade fee fills a pot. Each round, the distributor pays the X accounts whose posts about the coin did best. A winner is paid once they sign in with X; until then the prize waits on chain under their account.

*Held in the coin's pot and paid out by rule.*

### 14. Jackpot

The coin's share of every trade fee fills a pot. Each round one real holder wins all of it, picked at random and weighted by how much they hold. The draw and the payout are public.

*Held in the coin's pot and paid out by rule.*

### 15. Cross-chain

The coin's share of every trade fee fills a pot for one address on another chain, which you name at launch and which can never be changed. The pot is bridged there whenever the bridge and gas cost no more than 3% of it; until then it waits, and you can claim it on the coin's own chain instead at any time.

*Held in the coin's pot, then bridged to the address on the other chain.*

## Who is paid, and how

| Type | The coin's share goes to | Paid by |
| --- | --- | --- |
| Creator | The creator's wallet | The creator claims it |
| Team split | 2 to 10 wallets, by the shares fixed at launch | Each wallet claims its own share |
| Treasury | One wallet named at launch (a multisig is fine) | Anyone pushes it to that wallet |
| Holders | A pot for all real holders, by how much each holds | The payout bot, by rule |
| Buyback & burn | A pot that buys the coin and burns it | The payout bot spends it on the buy |
| Auto-burn | No pot: the same trade buys the coin and burns it | The trade itself, every time |
| Liquidity | A pot: bought and burned before graduation, added as locked liquidity after | The payout bot |
| Cashback | Traders, by how much each traded | Credited by the bot; each trader claims their own |
| Top 10 holders | A pot for the 10 largest real holders, by balance | The payout bot, at most 10 wallets a payout |
| Cause | A cause wallet from the listed causes, fixed at launch | Anyone pushes it to that wallet |
| X or GitHub account | Held for the named account until its owner signs in | Claimed by the owner; then paid straight to their wallet |
| GitHub repo | Half the creator's; half held for the repo's contributors | The creator claims; each contributor claims by signing in |
| Fork | Half the creator's; half buys the parent coin and burns it | The creator claims; the bot spends the rest on the parent |
| Bag Work | A pot for the X accounts whose posts about the coin did best | The payout bot, each round |
| Jackpot | A pot paid to one real holder a round, picked at random weighted by balance | The payout bot, one winner a payout |
| Cross-chain | An address on another chain, fixed at launch | Bridged when the cost is low, or claimed on the coin's own chain |

**Direct balances** (Creator, Team, Treasury, Cause, and the creator's half of
Repo and Fork) can only ever be paid to the wallets fixed at launch. **Pots**
are paid out by the platform's bot following the type's rule: a payout pot
only within its limits, and a Buyback, Liquidity or Fork pot only on a buy,
never to a wallet. Cashback, once credited to a trader, is that trader's.

## Cross-chain

A Cross-chain coin sends its share of the fees to an address on another chain,
chosen at launch and fixed on chain: Elysium, BNB Chain, HyperEVM, Solana,
Base, Ethereum, Robinhood Chain, Arbitrum, Avalanche or Arc (never the coin's
own chain, never Tron). The share collects in the coin's pot. Each pass, the
bot asks for a live bridge price and bridges only when the bridge and gas cost
3% or less of the amount, so small amounts wait instead of being eaten by
fees. The creator can also claim it on the coin's own chain at any time. At
first, Cross-chain coins pair with the chain's own coin only.

## Claims

Some coins pay an account rather than a wallet: an X or GitHub account, a
repo's contributors, the winners of Bag Work. Those fees wait, safely, until
the account's owner signs in.

1. A coin names an account at launch. Its fees collect for that account, one
   balance per account across every coin that pays it. Anyone can see what
   waits.
2. The owner opens the claim page (`/claim/x/handle` or
   `/claim/github/username` on aether-app.xyz) and signs in with that same X
   or GitHub account. Aether checks the account itself, not just the name.
3. The account is linked to the owner's wallet. What waits is sent there, and
   every new fee goes straight to it from then on.

Being named by a coin is not an endorsement: anyone can launch a coin that
pays any account.

> Only named accounts wait on a person. Creator, Team, Treasury, Cause and
> Burn coins settle to their wallets directly.

> Where the server has not switched a chain's launches on, the launch page
> says so and nothing can be sent.
