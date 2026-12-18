# TradeFlags Python SDK

[![TradeFlags — HK stocks & US stocks: Breadth, Volatility & Accumulator Pricing MCP connector – tool definition quality and endpoint health on Glama](https://glama.ai/mcp/connectors/com.tradeflags/trade-flags-mcp/badges/score.svg)](https://glama.ai/mcp/connectors/com.tradeflags/trade-flags-mcp)
[![mcptry](https://mcptry.com/badge/com.tradeflags/trade-flags-mcp)](https://mcptry.com/servers/com.tradeflags/trade-flags-mcp)

A thin, typed client for the TradeFlags API — HK/US market breadth,
volatility, term-structure ratios and accumulator pricing. It wraps the same
kernel the MCP server and the REST API serve, so a script, a notebook and an
AI agent all reach identical numbers.

## Install

```bash
pip install tradeflags
```

Published on [PyPI](https://pypi.org/project/tradeflags/) as `tradeflags`. Requires Python ≥ 3.8 and `requests`.

## Quick start

```python
import tradeflags

client = tradeflags.Client(api_key="tf_live_YOUR_KEY")

# every tool is a method — discover them
print(client.list_tools())

# the two headline volatility gauges
r = client.vix_vhsi__levels()
print(r["rows"], r["as_of"])

# covered tickers
client.coverage()

# pandas, if you want it
df = client.to_frame(r)
```

## Auth

Get a key at https://tradeflags.com (dashboard → issue key). The Free tier is
1,000 calls/month. Set `TRADEFLAGS_API_KEY` in the environment to use the
module-level convenience functions without constructing a client.

## How it maps to the API

| SDK | REST |
|---|---|
| `client.<tool>(...)` | `GET /v1/<tool>?...` |
| `client.coverage()` | `GET /v1/coverage` |

The tool catalogue is read from `/v1/tools` on first use, so the SDK can never
drift from the server — a tool added to the backend is available immediately.

## Not investment advice

Outputs are numerical calculations under stated model assumptions. They are
not offers, not executable prices, and not investment advice.
