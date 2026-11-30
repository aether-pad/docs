# Help

Questions, safety, reports and the common snags.

## Where to ask

Aether has no social accounts: anything on X, Telegram or Discord that claims
to be Aether is not Aether's. These docs are the place for answers. Never give
a private key or a recovery phrase to anyone.

## Is there an AETHER token?

Only the one shown on the front page of aether-app.xyz, when there is one. Any
other coin that calls itself the AETHER token is not Aether's.

## The Mac app will not open

Right-click Aether.app and choose **Open** the first time. If macOS says it is
damaged, run `xattr -dr com.apple.quarantine /Applications/Aether.app` in
Terminal. See [Download and install](../agent/README.md#download-and-install).

## My phone will not pair

Check that the link is on in the Mac's Remote app and the relay is
`https://aether-app.xyz`. A pairing code closes after five minutes; ask for a
new one.

## A trade did not go through

Check the chain you are on in the top bar and that the wallet holds that
chain's coin, with enough left for gas. When a network is busy an order can
fail or land late, and the price can move past your slippage. A double press
never trades twice.

## Which chain launches what

Elysium launches on the Aether contracts and Solana launches through Pump.fun.
Every other chain shows coming soon, except Stable and Tron, which are trading
only. See [the chain list](../README.md#the-fifteen-chains).
