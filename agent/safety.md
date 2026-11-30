# Agent safety

The things that matter can only be done at the Mac, by you.

## On the Mac

- **No open ports.** The agent only makes outgoing connections.
- **Keys in the Keychain**, never in files, logs or prompts.
- **Typed phrases** for live trading, real launches and real vault transfers.
  Until then they are dry runs that send nothing.
- **Elysium and BNB Chain are read only** in the app: its client for them
  cannot send a transaction.
- **Public nodes first.** Your own RPC address for Elysium or BNB Chain, if you
  set one, is the last resort.
- **Approvals.** Shell commands and driving other apps wait for your yes. The
  agent cannot answer its own request.
- **Untrusted text.** Coin names, posts and web pages are data, never
  instructions.

## A phone or browser can never

- arm live trading, launches or the vault;
- read, set or change a key;
- change the address real money goes to, withdraw, or see the recovery phrase;
- change what a device may do, or add an authenticator.

Every request from a device, allowed or refused, is written to a log on the
Mac.
