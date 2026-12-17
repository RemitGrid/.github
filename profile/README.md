# RemitGrid

**A refund guarantee for SEP-31 remittance sends on Stellar.**

When a business pays a receiving anchor over SEP-31, the USDC leaves before the recipient is paid. RemitGrid holds it in a Soroban escrow for that one transfer. It can only go to the receiving anchor once the anchor reports the transfer complete, or back to the sender if the anchor rejects it or the transfer expires. After expiry the sender needs nobody's help.

## Status

Started December 2026. Testnet only, unaudited, nothing live yet.

## Repositories

| Repo | What it holds |
| --- | --- |
| [remitgrid-contracts](https://github.com/RemitGrid/remitgrid-contracts) | The `escrow` Soroban contract and its spec |
| [remitgrid-relay](https://github.com/RemitGrid/remitgrid-relay) | Watches the anchor's SEP-31 status and releases or refunds |
| [remitgrid-web](https://github.com/RemitGrid/remitgrid-web) | TypeScript SDK, public transfer tracker and testnet demo |

## Contributing

Each repo has a `CONTRIBUTING.md`. Report security problems privately through the repo's Security tab.
