# Aether for Mac

Aether for Mac is an AI trading agent that runs on your own Mac. It shows the
market on fifteen chains, Elysium first, scores new coins, trades them with
paper money by rules you set, remembers every trade and shows its work.
[aether-app.xyz](https://aether-app.xyz) is its remote.

> **Paper money first.** The agent trades paper money until you arm live
> trading with a typed phrase at the Mac. On Elysium and BNB Chain it is paper
> only. Its paper results so far, on Solana, are losses, and live trading has
> never been run. Nothing here is financial advice.

## Download and install

For Apple silicon and for Intel, from the
[Mac app page](https://aether-app.xyz/docs/mac-app). Not sure which Mac you
have? Apple menu, **About This Mac**, then **Chip**: "Apple M1" (M2, M3, M4…)
is Apple silicon, "Intel" is Intel.

| Your Mac | File |
| --- | --- |
| Apple silicon (M1 and later) | `Aether-mac-arm64.zip` |
| Intel | `Aether-mac-x64.zip` |

1. Open the zip and drag **Aether.app** into your **Applications** folder.
2. The first time, right-click Aether.app and choose **Open**, then **Open**
   again. The app has a local signature only and is not notarized by Apple
   yet, so a plain double-click is refused once. After that it opens like any
   other app.
3. If macOS says the app "is damaged and can't be opened", run this in
   Terminal, then open it again:

```bash
xattr -dr com.apple.quarantine /Applications/Aether.app
```

The download brings its own runtime: no Node.js and no Terminal needed. There
are no automatic updates yet; to update, download again and replace the app.
Your data stays where it is.

## What you need

| | What it needs |
| --- | --- |
| macOS | 13 Ventura or newer, Apple silicon or Intel. |
| Model key | An Anthropic or OpenRouter key, for chat and for explaining its picks. The Feed, the paper trader and the Sim Lab run without one. |
| Network | An internet connection. The board reads the relay at aether-app.xyz; your own Solana RPC is advised if you trade Solana. |

## The first hour

1. The **Feed** opens on Elysium: trending coins, the launchpad lanes, and a
   page per coin. One dropdown switches it to any of the fifteen chains.
2. Paper trade in **Positions**, and read every decision with its reason in
   the **Recorder**.
3. Ask the agent what it is doing with `⌘J`: "why did you skip that one?" You
   can change a rule the same way.
4. Open the **Sim Lab**, record the live feed to a tape and race the
   strategies on it.
5. Open **Remote**, turn the link on, and pair your phone with a pairing code.
   See [The agent remote](remote.md).

## Ways to reach it

- **The desktop**, the app itself. The agent keeps running after you close the
  window.
- **Voice**, recognised on the Mac and not stored, with the wake word
  "Aether": "Aether, how are we doing?"
- **Telegram**, your own bot, answering one account paired with a six-digit
  code.
- **Your phone**, through the [agent remote](remote.md).

## Your data

Everything lives in `~/Library/Application Support/Aether`, and keys only in
the macOS Keychain. The agent opens no network ports: it only dials out.

## Build it from source

The source is on GitHub at
[aether-pad/aether](https://github.com/aether-pad/aether). Building needs
Node.js 24 or newer:

```bash
npm install
npm run demo          # look around: scripted data, no keys, nothing real
npm run app           # the real thing: builds, opens, starts the agent
npm run app:install   # puts Aether.app in ~/Applications
```

## In this book

- [The agent remote](remote.md)
- [How it trades](trading.md)
- [Agent safety](safety.md)
