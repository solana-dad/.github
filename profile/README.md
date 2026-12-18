# solana.dad

Solana RPC, WebSocket and Yellowstone gRPC, with a free keyless endpoint.

[Website](https://solana.dad) · [Docs](https://solana.dad/docs/overview) · [Status](https://solana.dad/status) · [Benchmarks](https://solana.dad/benchmarks)

## Try it now, no key

```bash
curl -s https://solana.dad \
  -H 'content-type: application/json' \
  -d '{"jsonrpc":"2.0","id":1,"method":"getSlot"}'
```

[The free endpoint](https://solana.dad/free-solana-rpc) is mainnet JSON-RPC with no key and no account: 1 request per second per IP (burst 5), callable from any web page. It serves the read methods, `getTokenAccountsByOwner`, `sendTransaction` and the DAD methods (`getQuote`, `getBoard`, …). Heavy reads, archive, DAS, WebSocket, gRPC, devnet and testnet need a plan.

## With a `dad_` key

One key per account, one plan per product.

| Product | Endpoint | What it is |
| --- | --- | --- |
| [JSON-RPC](https://solana.dad/rpc) | `https://rpc.solana.dad` | Agave's methods and the DAD methods: trades, candles, markets, wallets, swap quotes and unsigned swap builds |
| [WebSocket](https://solana.dad/websocket) | `wss://rpc.solana.dad` | Agave pubsub and a decoded tape of swaps, launches and migrations, on one connection |
| [Yellowstone gRPC](https://solana.dad/grpc) | `grpc.solana.dad:443` | Wire-compatible with Yellowstone, so a stock client connects unchanged; the key goes in `x-token`; mainnet only |
| [Devnet](https://solana.dad/devnet) and [testnet](https://solana.dad/testnet) | `https://devnet.solana.dad`, `https://testnet.solana.dad` | Agave's JSON-RPC and pubsub, with the same key and RPC plan as mainnet |

Plans and prices: [JSON-RPC](https://solana.dad/rpc), [gRPC](https://solana.dad/grpc). Rates per axis and region: [limits](https://solana.dad/docs/limits). Where the key goes and how to read its answers: [authentication](https://solana.dad/docs/auth).

## Open source

- **[router](https://github.com/solana-dad/router)**: Daddy's router, a Solana swap router made of protocol modules, each proved against its venue's program. It quotes swaps and builds the unsigned transaction from its own copy of the chain, on any provider. Apache-2.0; its crates are on crates.io as `dad-*` ([dad-router](https://crates.io/crates/dad-router)).
- **[terminal](https://github.com/solana-dad/terminal)**: a desktop app to trade, track and manage Solana wallets. Native, in Rust (GPUI), for Windows, macOS and Linux. Keys, routes and signatures stay on your computer; it runs on the free endpoint out of the box. MIT.

## For coding assistants

- [llms.txt](https://solana.dad/llms.txt) and [the whole docs in one file](https://solana.dad/docs/llms-full.txt)
- [agents.md](https://solana.dad/agents.md): endpoints, keys and samples in TypeScript, Python and Rust
- Docs MCP server: `https://solana.dad/mcp` (Streamable HTTP, no key)

Contact: [hello@solana.dad](mailto:hello@solana.dad)
