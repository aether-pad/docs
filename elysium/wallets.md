# Portfolio and wallets

Portfolio and Wallets are one page with two tabs, for the chain you are on.
Wallets made here are custodial: the server can sign for them, which is what
lets an order go out the moment you press.

## Portfolio

What your wallets on this chain hold and what it is worth: the chain's coin,
the coins held and the wallet each sits in, and your recent orders. On Solana
you also get profit and loss per coin and a history by day.

## Wallets

- **Up to ten per chain family.** EVM wallets share one address on every EVM
  chain, Elysium included; Solana wallets are their own.
- **Deposit** by sending the chain's coin to a wallet's address. On Elysium
  that is HYPE.
- **Send** coins to another of your wallets or to any address.
- **Split** one wallet's coin across several, or **gather** several back into
  one, each keeping enough for gas.
- **Hide** a wallet you no longer use. Wallets are hidden, never deleted, so an
  address stays yours.

## How keys work

Each wallet's key is derived on the server from a master secret and your
account, only at the moment it is needed, and is never stored. Before every
signature the server derives the address again and checks it matches.

## Export a key

You can export any wallet's private key and import it into another wallet app.
It needs your authenticator code. The key is shown once per export, three
exports a day.

> **Treat these wallets like a hot wallet.** Keep in them only what you trade
> with.
