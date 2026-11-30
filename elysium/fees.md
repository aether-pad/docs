# Fees

Every price is shown before you send: on the ticket for a trade, on the launch
page for a launch. This page is the one place that explains where the fees go
afterwards.

## What a trade costs

The network's gas, the pool's own fee, your priority settings on Solana, and
the platform fee shown on the ticket. A buy paid with SOL on another chain
adds the bridge's fee. On a coin launched on the Aether contracts, the coin's
own trade fee applies to every buy and sell, and the coin page shows the rate
a buyer pays at that moment.

## What a launch costs

Your first buy, gas and any launch fee, in the chain's coin, added up before
you send.

## The trade fee of an Aether coin

The launcher picks one of 1.25%, 2.25%, 3.25%, 4.25%, 5.75% at launch. It is
locked for the life of the coin. For the first 15 seconds a buyer pays a higher
fee, starting at 90% and stepping down to the tier, so snipers pay, not the
launcher.

## Where each trade fee goes

| Share | Goes to |
| ---: | --- |
| 50% | The coin's launch type (its creator, team, holders, cause… as its rule says) |
| 30% | The platform |
| 20% | The Aether hot wallet: services and the AETHER buyback and burn |

The percentages are constants in the Aether contracts, the same on every
chain, and can never change. For Repo and Fork coins, the launch type's share
is halved between the creator and the coin's pot. Per tier, of every trade:

| Tier | Launch type | Platform | Hot wallet |
| ---: | ---: | ---: | ---: |
| 1.25% | 0.625% | 0.375% | 0.25% |
| 2.25% | 1.125% | 0.675% | 0.45% |
| 3.25% | 1.625% | 0.975% | 0.65% |
| 4.25% | 2.125% | 1.275% | 0.85% |
| 5.75% | 2.875% | 1.725% | 1.15% |

## On Pump.fun

Pump.fun's own trading fees apply, and Pump.fun pays the coin's creator fee
out. That creator fee is shared the same way: 50% to the coin's launch type,
30% to the platform and 20% to the Aether hot wallet. Cashback and Mayhem
coins carry no creator fee to share.

## The terminal's own swap fee

Separate from any coin's trade fee: a share of each swap made through the
terminal, shown on the ticket before you trade, goes to the platform.
