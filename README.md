# Awesome India Trading [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of tools, data, APIs and learning resources for researching
> Indian markets — NSE, BSE, NIFTY/BANKNIFTY F&O — with honest limitations
> noted for every entry.

**Research only. Nothing here is financial advice, a trading signal, or a
guarantee of returns.** Most Indian retail F&O traders lose money (SEBI's own
studies say so). If a tool, course or "guru" promises otherwise, read
[How to spot a scam](#how-to-spot-a-scam) first.

Star counts were verified on **2026-12-23** via the GitHub API and will drift;
treat them as a snapshot, not a ranking. Links marked *(official)* are the
primary source — prefer them over scrapers and mirrors.

## Contents

- [AI agent skills](#ai-agent-skills)
- [MCP servers](#mcp-servers)
- [Data sources](#data-sources)
- [Broker APIs](#broker-apis)
- [Charges & tax](#charges--tax)
- [Screeners](#screeners)
- [Backtesting & quant libraries](#backtesting--quant-libraries)
- [Options tools](#options-tools)
- [Books & courses](#books--courses)
- [Communities](#communities)
- [How to spot a scam](#how-to-spot-a-scam)
- [By the maintainer](#by-the-maintainer)
- [Contributing](#contributing)

## AI agent skills

Claude Code / agent skills that teach an AI assistant Indian market rules —
charges, expiries, circuit limits — instead of letting it hallucinate them.
None of these place orders or give signals.

| Repo | ★ (2026-12-23) | What it does · limitation |
|---|---|---|
| [claude-trading-skills-india](https://github.com/Shubhamkumartrichy/claude-trading-skills-india) | 121 | 35 skills for NSE/BSE, NIFTY F&O, STT-inclusive charges, tax and IPOs; can connect to Zerodha/Groww/Dhan/Upstox · broker connection is optional — audit any code that can place orders before enabling it |
| [india-day-trader-skill](https://github.com/niftytrader36/india-day-trader-skill) | 85 | 11 day-trading research skills: NSE holidays, circuit limits, bulk deals, chart scans · research only, places no orders |
| [india-swing-trader](https://github.com/niftytrader36/india-swing-trader) | 18 | Build your own NSE swing screener, backtest after Indian charges, paper trade · new and small project |
| [claude-trading-skills](https://github.com/tradermonty/claude-trading-skills) | 11,197 | The big general-purpose skill set: research, screeners, backtesting · built for US equities; some features need paid data |
| [screener-mcp](https://github.com/LogeshR15/screener-mcp) | 38 | MCP server connecting Claude to Screener.in fundamentals · depends on Screener.in availability/terms |
| [coinpaprika/skills](https://github.com/coinpaprika/skills) | 36 | Crypto market-data skills (CEX/DEX prices, pools, tokens) · small, learning-oriented; crypto ≠ Indian equities |

## MCP servers

Model Context Protocol servers that give an AI assistant live Indian-market
data instead of stale training knowledge.

- [screener-mcp](https://github.com/LogeshR15/screener-mcp) ★38 — Screener.in
  fundamentals inside Claude · third-party data path, check terms.
- [nsei_mcp_server](https://github.com/ngm9/nsei_mcp_server) ★2 — NSE India
  MCP server · very new, minimal track record; read the code first.
- [modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers)
  ★93,100 — official reference MCP servers (filesystem, fetch, git…) · not
  India-specific, but the foundation everything above builds on.
- [awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers)
  ★99,506 — the master MCP catalogue · quality varies wildly; vet before use.

## Data sources

Official first. Exchange/regulator data is free, authoritative, and what
every scraper ultimately copies.

- [NSE reports & archives](https://www.nseindia.com/all-reports) *(official)* —
  bhavcopy (daily EOD equity + F&O settlement files), bulk/block deals,
  corporate actions · NSE blocks aggressive scraping; download politely,
  cache locally.
- [NSE derivatives historical data](https://www.nseindia.com/products-services/derivatives-historical-data)
  *(official)* — F&O bhavcopy archive, the raw material for honest options
  backtests · settlement prices only, no intraday ticks.
- [BSE bhavcopy](https://www.bseindia.com/markets/MarketInfo/BhavCopy.aspx)
  *(official)* — BSE equity EOD files · separate format from NSE.
- [BSE derivatives archive](https://www.bseindia.com/markets/Derivatives/DeriReports/DeriArchive.aspx)
  *(official)* — SENSEX/BANKEX F&O history · thinner liquidity than NSE.
- [RBI statistics](https://www.rbi.org.in/Scripts/Statistics.aspx) *(official)* —
  rates, FX reserves, money supply, DBIE database · macro, not tick data.
- [SEBI](https://www.sebi.gov.in/) *(official)* — circulars, F&O loss studies,
  registered-intermediary checks · read the circulars before trusting a blog
  summary of them.
- [MCA](https://www.mca.gov.in/) *(official)* — company filings, charges,
  director data · some documents are paid per-download.
- [yfinance](https://github.com/ranaroussi/yfinance) ★26,229 — Yahoo Finance
  downloader; NSE tickers via `.NS` suffix · unofficial, rate-limited,
  adjusted prices can silently change history — fine for research, verify
  before backtesting seriously.
- [OpenBB](https://github.com/OpenBB-finance/OpenBB) ★76,825 — open data
  platform for analysts/quants/AI agents · global-first; India coverage
  depends on the provider you plug in.

## Broker APIs

For data and (if you insist) execution. **Start read-only.** An API key that
can place orders is a loaded gun; SEBI's algo rules also apply to retail API
trading — check current circulars.

| Broker | Docs | Python client | Cost note |
|---|---|---|---|
| Zerodha Kite | [kite.trade/docs](https://kite.trade/docs/connect/v3/) | [pykiteconnect](https://github.com/zerodha/pykiteconnect) ★1,349 | Paid (monthly API subscription); historical data is a separate paid add-on |
| Upstox | [developer docs](https://upstox.com/developer/api-documentation/) | [upstox-python](https://github.com/upstox/upstox-python) ★193 | Free API access for account holders |
| Dhan | [dhanhq.co/docs](https://dhanhq.co/docs/v2/) | [DhanHQ-py](https://github.com/dhan-oss/DhanHQ-py) ★228 | Free for account holders |
| Fyers | [myapi.fyers.in](https://myapi.fyers.in/docsv3) | via docs | Free for account holders |
| Angel One SmartAPI | [smartapi docs](https://smartapi.angelbroking.com/docs) | [smartapi-python](https://github.com/angel-one/smartapi-python) ★178 | Free for account holders |
| Groww | [trade-api docs](https://groww.in/trade-api/docs) | via docs | Check current pricing on the docs page |

## Charges & tax

Indian trading costs are not just brokerage: STT, exchange charges, GST,
SEBI fees and stamp duty decide whether a strategy survives. Model them
*before* backtesting, not after.

- [Zerodha brokerage calculator](https://zerodha.com/brokerage-calculator) —
  the reference charges calculator (STT, exchange, GST, stamp) · Zerodha's
  rates; other brokers differ slightly.
- [Income Tax Department](https://www.incometax.gov.in/) *(official)* —
  capital gains, F&O as business income, advance tax · the law itself;
  a CA beats a blog post for your specific case.
- [SEBI](https://www.sebi.gov.in/) *(official)* — STT/charge circulars and
  the retail F&O profitability studies · dry, authoritative, free.

Rule of thumb: if your backtest doesn't include STT + slippage, it isn't a
backtest, it's a fantasy.

## Screeners

- [Screener.in](https://screener.in/) — fundamentals screening with a query
  language; the Indian retail standard · free tier is generous; data lags
  filings slightly.
- [Chartink](https://chartink.com/screener/) — technical scanner with
  backtestable conditions · free; EOD-oriented.
- [Tickertape](https://www.tickertape.in/) — screeners + portfolio analytics
  · freemium.
- [Trendlyne](https://trendlyne.com/) — screeners, F&O dashboards, bulk-deal
  tracking · freemium.
- [TradingView India](https://www.tradingview.com/markets/stocks-india/) —
  charts + screener · free tier has limits; data is delayed on some plans.
- [Moneycontrol](https://www.moneycontrol.com/) — quotes, results, corporate
  actions · ad-heavy; verify numbers against exchange filings.
- [MarketDeck](https://marketdeck.in/screener/) — free fundamentals screener for 2,000+ Indian listed companies, with company figures linked to the source filing · newer and less established than the others here *(added by the MarketDeck team)*.

## Backtesting & quant libraries

None are India-specific out of the box — you bring the NSE data and the
Indian cost model; they bring the engine.

- [vectorbt](https://github.com/polakowo/vectorbt) ★10,266 — vectorised
  backtesting, thousands of parameter combos fast · easy to overfit at
  speed; multiple-testing discipline is on you.
- [backtesting.py](https://github.com/kernc/backtesting.py) ★9,460 — clean,
  small, event-driven backtester · single-asset focus.
- [backtrader](https://github.com/mementum/backtrader) ★23,965 — the classic
  event-driven framework · largely unmaintained since 2024; still works.
- [bt](https://github.com/pmorissette/bt) ★3,062 — portfolio-level
  backtesting with rebalancing logic · less suited to intraday.
- [quantstats](https://github.com/ranaroussi/quantstats) ★8,101 — performance
  tearsheets (Sharpe, drawdown, Monte Carlo) · reports, not an engine.
- [TA-Lib (Python)](https://github.com/TA-Lib/ta-lib-python) ★12,563 — 150+
  technical indicators · native library install can be fiddly.
- [ta](https://github.com/bukosabino/ta) ★5,288 — pure pandas/numpy
  indicators · slower than TA-Lib, zero install pain.
- [FinancePy](https://github.com/FinancePy-Org/FinancePy) ★3,290 — derivatives
  pricing & risk (options, rates, credit) · library, not a trading system.
- [nautilus_trader](https://github.com/nautechsystems/nautilus_trader)
  ★32,611 — production-grade Rust event-driven engine · steep learning
  curve; no native NSE adapter.
- [freqtrade](https://github.com/freqtrade/freqtrade) ★58,217 — crypto bot
  framework with backtesting · crypto only; study its architecture, don't
  point it at NSE.

## Options tools

- [Sensibull](https://sensibull.com/) — option chain, strategy builder,
  Greeks · freemium; broker-linked features vary.
- [Opstra](https://opstra.definedge.com/) — options analytics, IV charts,
  strategy payoff · freemium.
- NSE option chain *(official)* — via
  [nseindia.com](https://www.nseindia.com/all-reports): raw OI/IV data ·
  delayed, and the site rate-limits scrapers hard.

## Books & courses

Free first.

- [Zerodha Varsity](https://zerodha.com/varsity/) — free modules: markets,
  technicals, futures, options, taxation · the best free starting point in
  India, full stop.
- [NSE Learn](https://www.nseindia.com/learn) *(official)* — exchange-run
  courses and certifications · some paid.
- *Options, Futures and Other Derivatives* — John Hull. The derivatives
  textbook · dense; pair with Varsity's options module.
- *Trading in the Zone* — Mark Douglas. Psychology of risk · no systems,
  all mindset.
- *Fooled by Randomness* — Nassim Taleb. Why backtests lie · read before
  trusting any strategy, including your own.

## Communities

- r/IndianStreetBets, r/IndiaInvestments (Reddit) — large Indian retail
  communities · entertainment-to-signal ratio is high; verify everything.
- TradingQ&A (Zerodha's forum) — broker/product questions answered by staff
  · Zerodha-centric.
- ValuePickr forum — long-term fundamental investing discussions · slow,
  deep, no intraday noise.

## How to spot a scam

Indian retail is a target-rich environment. Walk away if you see:

1. **Guaranteed / fixed returns** — "2% daily", "assured profit". SEBI
   prohibits guaranteed-return claims by registered intermediaries; anyone
   promising them is either unregistered or lying. Usually both.
2. **Unregistered advisors** — check the name on
   [SEBI's intermediary registry](https://www.sebi.gov.in/) before paying
   anyone for tips, research or "account handling".
3. **Telegram/WhatsApp tip groups** selling jackpot calls — pump-and-dump
   exit liquidity is the business model; you are the product.
4. **"Algo" rentals with backtest screenshots** — no charges, no slippage,
   cherry-picked windows. Ask for the full trade log with STT included;
   watch them vanish.
5. **Fake broker/exchange apps & lookalike domains** — download only from
   official app-store listings; NSE/BSE/SEBI never ask you to install an
   APK or share an OTP.
6. **Recovery agents** — after a loss, strangers offer to "recover" it for
   a fee. Second scam, same victim.
7. **Screenshot P&L** — trivially faked. Audited statements or it didn't
   happen.

If it sounds like free money, you are the money.

## By the maintainer

Tools by [risootooo](https://github.com/risootooo), clearly labelled —
judge them by the same standard as everything above.

- [nse-claude-skills](https://github.com/risootooo/nse-claude-skills) — 12
  tested Claude/agent skills for Indian research: charges, tax, expiry,
  Greeks, honest backtests · research only, no orders, no signals.
- [nse-mcp-server](https://github.com/risootooo/nse-mcp-server) — MCP server:
  bhavcopy option-chain stats (PCR, max pain, OI walls), STT-inclusive
  charges, Greeks, expiry calendar · research only.
- [greeks-lab](https://github.com/risootooo/greeks-lab) — NIFTY chain
  analytics: Greeks, GEX, second-order Greeks from real bhavcopy.
- [marginshock-india](https://github.com/risootooo/marginshock-india) —
  NIFTY options-seller margin & liquidation-cascade simulator on real
  chains · SPAN-like proxy, not official NSE SPAN.
- [edgegate](https://github.com/risootooo/edgegate) — backtest lie detector:
  permutation tests, deflated Sharpe, walk-forward checks.
- [vol-surface-atlas](https://github.com/risootooo/vol-surface-atlas) —
  NIFTY IV surfaces from real bhavcopy, SVI calibration, PCA.
- [india-nowcast](https://github.com/risootooo/india-nowcast) — GDP/CPI
  nowcasting with honest benchmark comparisons (it publishes where it loses).
- [market-making-sim](https://github.com/risootooo/market-making-sim) —
  Avellaneda–Stoikov market-making simulator with adverse-selection PnL
  decomposition · simulation only.
- [booksignal](https://github.com/risootooo/booksignal) — crypto order-book
  liquidity stress score on real Binance public data.
- [founder-finance-lab](https://github.com/risootooo/founder-finance-lab) —
  startup runway, unit economics, dilution & waterfall toolkit.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Short version: real tools only, one
honest line each, limitations included, no affiliate links, no signal
sellers, no guaranteed returns — ever.

## Licence

[CC0 1.0](LICENSE) — public domain. Copy it, fork it, improve it.
