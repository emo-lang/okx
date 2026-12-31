# okx

用 Emo 编写的 OKX WebSocket 客户端。它会为一组币种订阅公共 `tickers` 频道，并把每一条推送的行情数据交给回调处理。

## 环境依赖

- Emo 工具链（能够构建 `c` target）
- OpenSSL 3（`brew install openssl@3`）—— 构建时链接

## 构建

```sh
just build
```

或者直接执行：

```sh
emo build -t c main.emo --cclib=-L$(brew --prefix openssl@3)/lib
```

## 用法

```emo
const coin = src.ws.Coin
src.lib.fetch_prices([coin.btc, coin.ltc]) -> (result Map) {
  if !result.has("skip") {
    println("price data: ${result}")
  }
}
```

`fetch_prices` 会通过本地代理 `127.0.0.1:7892` 连接到 `wss://wspap.okx.com/ws/v5/public`，订阅指定的币种，并在每次 ticker 更新时调用回调，传入一个 `{instId: 最新价}` 的 `Map`。

支持的币种：`btc`、`eth`、`sol`、`ltc`。

OKX 在行情推送前会先返回一条订阅确认的事件消息，`prepare` 会跳过这类消息，因此回调收到的 `Map` 是 `{"skip": "0.0"}`。判断方式同上例中的 `result.has("skip")`。

## 项目结构

- `main.emo` — 示例入口
- `src/lib.emo` — `fetch_prices` 入口封装
- `src/ws.emo` — `Client` 与 `Coin` 的定义
- `test/okx.emo` — 测试（`emo test`）

## 测试

```sh
emo test
```
