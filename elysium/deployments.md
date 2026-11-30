# Deployments on Elysium

The Aether contracts have been live on Elysium since 2026-11-30, from block
13,275,827. All eight are verified on Sourcify (exact match) and on Kinetiq's
explorer, and all sixteen launch types were tested on Elysium mainnet twice.

| Contract | Address |
| --- | --- |
| Factory | [`0xa2c7fC6DB0CE4727a442cb27D4D3565437e996D4`](https://elyscan.live/address/0xa2c7fC6DB0CE4727a442cb27D4D3565437e996D4) |
| Router | [`0x8D470bC0E99CB76CbBBeDCA24a184b162B585E04`](https://elyscan.live/address/0x8D470bC0E99CB76CbBBeDCA24a184b162B585E04) |
| Fee vault | [`0x6Ff9dc9AFEB658E0a333F381F24b62d78a2E9134`](https://elyscan.live/address/0x6Ff9dc9AFEB658E0a333F381F24b62d78a2E9134) |
| Escrow | [`0x969609572Bb1BAdDC7aFb9254C9F5f2407b39f0F`](https://elyscan.live/address/0x969609572Bb1BAdDC7aFb9254C9F5f2407b39f0F) |
| Hook | [`0x1bfdA8EEBfA7fFF39e36c6797d9D1dbb7216f8ec`](https://elyscan.live/address/0x1bfdA8EEBfA7fFF39e36c6797d9D1dbb7216f8ec) |
| Locker | [`0x1732E34dDa8F14191579B59B4c55c3363ad8661C`](https://elyscan.live/address/0x1732E34dDa8F14191579B59B4c55c3363ad8661C) |
| Token deployer | [`0xe5d1a06f60D804ABB5316BA0D49558a35404256B`](https://elyscan.live/address/0xe5d1a06f60D804ABB5316BA0D49558a35404256B) |
| Token implementation | [`0x566f1C59B2768B1ab84e5Ce407B3DA8b12Ff04dC`](https://elyscan.live/address/0x566f1C59B2768B1ab84e5Ce407B3DA8b12Ff04dC) |

The source, the tests, the ABIs and the record of both mainnet test runs are
in [aether-pad/contracts](https://github.com/aether-pad/contracts), under
[`elysium/`](https://github.com/aether-pad/contracts/tree/main/elysium).

## The DEX

Coins launched on Aether trade in Uniswap v4 pools on Elysium. Uniswap's own
PoolManager there is `0xE2e105d3F7209A9DA11f83cCf3E7398a753823F1`.

## Other chains

On a chain marked coming soon, the launch page shows the addresses the
contracts will have, worked out from the deployer's next transactions, so
anyone can check them before the deploy. They are listed in the contracts
repository, one folder per chain.

> The Aether contracts have no outside audit yet.
