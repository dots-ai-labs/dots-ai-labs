![DOTs](assets/hero-banner.png)

<p align="center"><img src="assets/drop-mark.png" width="72" alt="The DOTs mercury drop mark"></p>

# DOTs

Every major model in one chat, free for holders: connect your wallet, hold 1 $DOTs, and chat. Trading fees pay for the inference.

This repository is the project hub for DOTs: what the product is, where the documentation lives, and the launch record. The application is in [dots-app](https://github.com/dots-ai-labs/dots-app); the catalog is in [dots-models](https://github.com/dots-ai-labs/dots-models).

## What DOTs is

DOTs is a single chat at [dots.pm](https://dots.pm) with every major model in one picker: 448 models from 57 providers. Access is a holder gate, not an account system:

- Connect a wallet on Robinhood Chain (chain ID 4663).
- Hold at least 1 $DOTs.
- Sign a message to prove control of the wallet. Signing moves no funds.
- Chat with any model in the catalog, at no per-use cost.

There are no accounts, no email addresses, no subscriptions, and no credits. Every holder gets the same catalog and the same terms. Per-wallet rate limits run on the server so the shared capacity stays shared.

## The fee loop

Trading $DOTs carries a 4% fee: 3% to the inference fund, 1% to Pons.

The inference fund pays for the model calls holders make. Trading activity fills the fund; holder usage spends it. The full protocol, including the gate design and the contract record, is at [dots.pm/protocol](https://dots.pm/protocol) and in [dots-app/docs/protocol.md](https://github.com/dots-ai-labs/dots-app/blob/main/docs/protocol.md).

## Documentation map

| Document | Where |
| --- | --- |
| Getting started, access rules, roadmap | [dots.pm/docs](https://dots.pm/docs) |
| Protocol: fee loop, gate, contracts | [dots.pm/protocol](https://dots.pm/protocol) |
| API reference for developers | [dots.pm/developers](https://dots.pm/developers) and [dots-app/docs/api.md](https://github.com/dots-ai-labs/dots-app/blob/main/docs/api.md) |
| The catalog, browsable with context windows | [dots.pm/models](https://dots.pm/models) |
| The catalog, machine-readable | [dots.pm/v1/models](https://dots.pm/v1/models) |
| Security model | [dots.pm/security](https://dots.pm/security) and [dots-app/docs/security.md](https://github.com/dots-ai-labs/dots-app/blob/main/docs/security.md) |
| Access and limits | [dots-app/docs/access.md](https://github.com/dots-ai-labs/dots-app/blob/main/docs/access.md) |
| Fees and the inference fund | [dots-app/docs/fees.md](https://github.com/dots-ai-labs/dots-app/blob/main/docs/fees.md) |
| Terms | [dots.pm/terms](https://dots.pm/terms) |
| Privacy | [dots.pm/privacy](https://dots.pm/privacy) |
| Machine-readable summary | [llms.txt](llms.txt) in this repository, and on the site at [dots.pm/llms.txt](https://dots.pm/llms.txt) |

## Repositories

| Repository | Contents |
| --- | --- |
| [dots-app](https://github.com/dots-ai-labs/dots-app) | The chat application: interface, holder gate, API, examples, and product documentation. |
| [dots-models](https://github.com/dots-ai-labs/dots-models) | The model catalog as a public record: 448 models across 57 provider groups, with the rules for adding models. |
| [dots-ai-labs](https://github.com/dots-ai-labs/dots-ai-labs) | This hub. |

## Status

Pre-launch. The chat, the catalog, the holder gate, and API authentication are built and public at dots.pm. The chat opens at token launch: Monday, December 21, 2026, 12:00 PM (America/Caracas). The $DOTs contract address is published at launch on the site protocol page and in [dots-app/docs/protocol.md](https://github.com/dots-ai-labs/dots-app/blob/main/docs/protocol.md). Do not trust a $DOTs contract address from any other source.

## Links

- Site: [dots.pm](https://dots.pm)
- X: [@dots_labs](https://x.com/dots_labs)
- Organization: [github.com/dots-ai-labs](https://github.com/dots-ai-labs)
