<h1 align="center">near-balance</h1>
<p align="center">NEAR balance and estimated growth adjusted for external transfers</p>

## Install

Requires internet access, Bash, GNU date, timeout, awk, sed, jq, curl, and [near-cli-rs](https://github.com/near/near-cli-rs) on `PATH`

```bash
npm install -g near-cli-rs@0.30.1
curl -fsSL https://raw.githubusercontent.com/elemgame/near-balance/main/near-balance.sh \
 -o "${XDG_BIN_HOME:?need set bin path}/near-balance"
chmod +x "${XDG_BIN_HOME}/near-balance"
```
or
```bash
git clone https://github.com/elemgame/near-balance.git && cd near-balance
cp near-balance.sh "${XDG_BIN_HOME:?need set bin path}/near-balance"
```

> [!NOTE]
> The script persistently sets the near-cli `mainnet` RPC to `https://archival-rpc.mainnet.fastnear.com/` unless its URL already contains `archival-rpc`

## Usage

```bash
near-balance <account.near> [now|YYMMDD]
```

Prices use Coinbase NEAR-USD

- Omit the date for yesterday's UTC candle close
- Use `now` for the latest trade price
- Use `YYMMDD` for a valid past UTC date's close

### Example

```bash
$ near-balance elemgame.near
Dec 08, 2026 22:23:53 UTC At block #228172658 5iB37P28G6znHc9gvhrm7yZgEGAywSMwkZYr2THuFFG1

3488.27284252 $NEAR Dec 08, 2026 22:23:53 UTC

Daily Gain  +0.4236 $NEAR
Annual Gain +158.07 $NEAR
APY         4.53%

~$10213 by $2.9277 close price at Dec 07, 2026 UTC on Coinbase
```

See [contributing.md](contributing.md) for development and formulas

Growth estimates use roughly 30 days of balances and NearBlocks transfer history, with N/A when that history is unavailable
