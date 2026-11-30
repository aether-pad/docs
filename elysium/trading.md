# Trading on Elysium

An order is built by a trading route, signed by the server for your wallet,
and sent. Every fee is on the ticket before you press.

## Pay with HYPE

A buy pays with HYPE from your Elysium wallet. A sale brings HYPE back to the
same wallet. Swaps go through KyberSwap first and OpenOcean second. Before the
server signs, it reads the swap back and checks it: the right router, exactly
the coins and amount you asked for, paid to your own wallet, with a minimum out
no lower than your slippage allows. A sale approves exactly the amount sold, to
that router only, never an unlimited amount.

On a coin page you can also pay with SOL from a Solana wallet: it is bridged
in the same order, and HYPE arrives in your Elysium wallet. Bridging HYPE back
to SOL is not available from here yet; it stays in your Elysium wallet, and you
can send it to any address from the Wallets page.

## Coins launched on Aether

A coin launched on the Aether contracts trades in its own Uniswap v4 pool from
the first block, on any route. Its trade fee applies to every buy and sell, and
for the first 15 seconds of its life a buyer pays a higher fee. The coin page
shows the rate a buyer pays at that moment. See [Fees](fees.md).

## Quick buy

Discover and every Trenches column have a quick-buy amount, kept per chain in
this browser, in that chain's coin. One press buys that much from your wallet.
Turn on **ask before every trade** in Settings to be asked first.

## Presets P1, P2, P3

Three saved sets of slippage and fees. Switch between them from the bar along
the bottom; quick buys and the ticket use the active one.

## Never twice

Every press carries its own key, so a double press never trades twice, and
every step is saved before it is sent: after a restart an order is followed,
never sent again.
