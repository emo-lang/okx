# okx

An OKX WebSocket client written in Emo. It subscribes to the public `tickers` channel for a set of coins and feeds each incoming quote to a callback.

## Requirements

- Emo toolchain (able to build the `c` target)
- OpenSSL 3 (`brew install openssl@3`) — linked at build time

## Build

```sh
just build
```

Or directly:

```sh
emo build -t c main.emo --cclib=-L$(brew --prefix openssl@3)/lib
```

## Usage

```emo
const coin = src.ws.Coin
src.lib.fetch_prices([coin.btc, coin.ltc]) -> (result Map) {
  if !result.has("skip") {
    println("price data: ${result}")
  }
}
```

`fetch_prices` opens a WebSocket connection to `wss://wspap.okx.com/ws/v5/public` (through the local proxy at `127.0.0.1:7892`), subscribes to the given coins, and calls the callback for every ticker update with a `Map` of `{instId: last price}`.

Supported coins: `btc`, `eth`, `sol`, `ltc`.

OKX acks a subscription with an event message before prices arrive; `prepare` skips those, so the callback receives a `{"skip": "0.0"}` map for them. Check `result.has("skip")` as in the example above.

## Project layout

- `main.emo` — example entry point
- `src/lib.emo` — `fetch_prices` entry helper
- `src/ws.emo` — the `Client` and `Coin` definitions
- `test/okx.emo` — tests (`emo test`)

## Test

```sh
emo test
```


