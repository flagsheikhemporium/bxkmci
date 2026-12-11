> 📊 **free trading signals — daily picks** · [daily picks](https://194-242-56-10.sslip.io/m/gh)

<div align="center">

<img src="static/icon-512.png" alt="观澜" width="128" height="128" />

# 观澜 · Guānlán

**A quiet desktop observatory for your live Trading 212 account**

<sub>中文 · <a href="README.en.md">English</a></sub>

<br/>

> A half-mu square pond, opened like a mirror;
> sky light and cloud shadows drift together in it.
> How does it stay so clear?
> Because fresh water keeps flowing in from the source.
> <sub>— Zhu Xi, *Thoughts on Reading a Book*</sub>

<br/>

[![macOS](https://img.shields.io/badge/macOS-13%2B-1c1c1e?style=flat&logo=apple&logoColor=white)](#)
[![Python](https://img.shields.io/badge/Python-3.9%2B-3776ab?style=flat&logo=python&logoColor=white)](#)
[![FastAPI](https://img.shields.io/badge/FastAPI-local-009688?style=flat&logo=fastapi&logoColor=white)](#)
[![License](https://img.shields.io/badge/license-MIT-555?style=flat)](#license)
[![Status](https://img.shields.io/badge/status-v0.1%20preview-d29922?style=flat)](#)

</div>

---

> **Original work and credits**: The first version of 观澜 (v0.1: the local dashboard, menu bar, desktop widget, Notification Center widget, plus the name and the icon) was created by [**@Fei-Ni**](https://github.com/Fei-Ni). This repository continues from there — the Feishu technical-monitoring script and the v2 "decision desk" (multi-account, portfolio risk, catalyst calendar, UK tax-year allowances and more) are later additions. The original is released under the MIT license, and its copyright notice is preserved in [LICENSE](LICENSE).

## 🆕 v2 · The Decision Desk (2026-09)

The full dashboard is rewritten as a "decision desk": less staring at P&L ticks, more of what you actually need to make a call.

- **Market watch**: account overview (realized + unrealized = total return; realized includes a breakdown of dividends, cash interest and FX fees) · today's highlights · positions grouped by sector (30-day trend / intraday range / moving averages and RSI) · watchlist · indices · position map · catalysts · monitoring signals
- **Stock panel**: hand-drawn candlesticks (option walls, open orders, price alerts and past buy/sell points laid straight onto the chart) · technical check-up with plain-language explanations · options range · fundamentals · investment-thesis notes · price alerts · position size back-solved from risk
- **Risk**: Beta / volatility / VaR · positions vs volatility contribution · stress tests · correlations · return curve with deposits stripped out
- **Calendar & news**: earnings for your holdings + US macro data + FOMC, all converted to local time
- **Trading & tax**: distance to open orders · fill history · trading-behaviour stats · UK ISA allowance and capital gains allowance estimates
- **Multiple accounts**: one API key each for ISA and Invest (`TRADING212_INVEST_API_KEY_ID / _SECRET` in `.env`), viewed merged or separately — edits to `.env` take effect automatically
- Paper / night themes · red-up-green-down toggle · privacy mode (blur every amount with one click) · ⌘K search

---

## 1. What Guānlán Is

The name 观澜 — "watching the ripples" — comes from 凭栏观澜, leaning on the railing to watch the waves: **take the market's daily twitching data and turn it into one quiet, visible ripple**.

It's a Trading 212 dashboard that runs entirely on your own machine. No third-party servers, no telemetry, and your account keys never leave the `.env` on your computer. Everything pools into one clear pond on `localhost:8787`, then surfaces on your desktop in four forms:

| Form | Where you see it | When you look at it |
| :--- | :--- | :--- |
| 🖥️ **Full dashboard** | Safari PWA, full screen | When you want to study the market properly, ask the AI, dig
<th>🖥️ Safari PWA</th>
<th>📊 菜单栏</th>
</tr>
<tr>
<td>
完整面板：顶栏统计卡 + Treemap + 持仓表 + Codex 聊天 + 技术面 / 消息面分析 Tab。<br/><br/>
通过 Safari「添加到程序坞」可作为独立 App 启动，并在 Dock 显示观澜图标。
</td>
<td>
菜单栏标题实时显示「<code>观澜  ▲ £293  0.66%</code>」。<br/><br/>
左键弹出 popover（迷你看板 + 持仓列表 + 异动徽章），右键弹出原生菜单（打开 Dashboard / 立即刷新 / 退出）。
</td>
</tr>
<tr>
<th>🪟 桌面挂件</th>
<th>📱 通知中心 (WidgetKit)</th>
</tr>
<tr>
<td>
半透明浮窗，停在桌面图标层级之上、应用窗口之下。可拖动，位置自动保存。<br/><br/>
点击不会抢占焦点，安静陪伴。
</td>
<td>
原生 SwiftUI Widget，支持 Small / Medium / Large 三种尺寸。<br/><br/>
Medium / Large 内嵌「刷新」按钮（AppIntent 驱动），点一下立即重拉数据。
</td>
</tr>
</table>

---

## 五、架构

```
┌─────────────────────────────────────────────────────────────┐
│                       你的 Mac                                │
│                                                              │
│   ┌───────────────┐    ┌──────────────────────────────┐     │
│   │  Trading 212  │ ←→ │   FastAPI 后台 (localhost)    │     │
│   └───────────────┘    │                              │     │
│   ┌───────────────┐    │   • 缓存 + 过期兜底           │     │
│   │   Finnhub     │ ←→ │   • 工作区快照 → Codex CLI    │     │
│   └───────────────┘    │   • 告警引擎                 │     │
│   ┌───────────────┐    │   • 异动 / 技术面计算         │     │
│   │   yfinance    │ ←→ │   :8787                      │     │
│   └───────────────┘    └──────┬───────────────────────┘     │
│                               │                              │
│       ┌───────────────────────┼───────────────────────┐     │
│       ↓                       ↓                       ↓     │
│  ┌─────────┐            ┌────────────┐         ┌──────────┐ │
│  │ Safari  │            │  菜单栏 +    │         │ WidgetKit│ │
│  │  PWA    │            │ 桌面挂件     │         │  通知中心 │ │
│  └─────────┘            └────────────┘         └──────────┘ │
└─────────────────────────────────────────────────────────────┘
```

- **后端**：`server.py`（FastAPI），缓存层有 TTL + stale-fallback
- **AI**：Codex CLI 子进程，预先把 snapshot.json / market/*.json 写到 `/tmp/t212-codex-workspace`
- **存储**：`transactions_cache.json` / `daily_totals.json` / `price_log.json` / `alert_queue.json`

详情见 [`PLAN.md`](PLAN.md) 与 [`SETUP.md`](SETUP.md)。

---

## 六、技术栈

| 层 | 用到的东西 |
| :--- | :--- |
| 后端 | FastAPI · httpx · python-dotenv |
| 数据 | Trading 212 API (HTTP Basic Auth) · Finnhub · yfinance |
| 前端 | 原生 HTML + JS（无构建步骤）· Chart.js · D3 treemap |
| 菜单栏 / 桌面挂件 | PyObjC (NSStatusBar / NSPopover / WKWebView / NSWindow) |
| 通知中心 | SwiftUI · WidgetKit · AppIntents（Xcode 16 项目） |
| AI | Codex CLI（本地，无 API 计费） |

---

## 七、依赖与可选项

观澜按「能用就装，缺啥就降级」的原则设计——下面这些**不是全都必需**：

| 依赖 | 用途 | 缺失时的后果 |
| :--- | :--- | :--- |
| Trading 212 API Key | 拉取实盘数据 | **必需**，否则没数据 |
| Python 3.9+ | 跑后端 | **必需** |
| Codex CLI | AI 分析 | 缺失 → 聊天框灰显，其余功能不受影响 |
| Finnhub API Key | 消息面、单股报价 | 缺失 → 消息面 Tab 显示「未配置」，持仓数据仍正常 |
| Xcode 16 | 编译 WidgetKit | 缺失 → 通知中心组件不可用，其余三种形态照常 |
| `create-dmg` | 构建发布 DMG | 仅开发者需要 |

---

## 八、开源与隐私

- **MIT 协议** —— 随便 fork、改、商用
- **没有遥测** —— 这是一个完全私有的工具，不会向任何服务器汇报你的持仓
- **凭据本地化** —— `.env` 在 `.gitignore` 里，不可能被 push 出去
- **审计友好** —— 全部代码可见，不到 5k 行

如果你担心 API Key 泄露，[这里有一份「凭据自检清单」](SETUP.md#安全自检) 帮你确认。

---

## 九、致谢与缘起

- **原作**：观澜第一版由 [@Fei-Ni](https://github.com/Fei-Ni) 创作并以 MIT 协议发布，本仓库是在其基础上的延续开发。名字、图标和四种形态的整体设计都出自原作。
- **名字**：取自朱熹《观书有感》「为有源头活水来」与岭南古镇「观澜」。希望这只仪表盘也能成为你看市场的一汪活水。
- **图标**：金牛踏浪，箭头穿云——希望牛市常在，也希望你穿越波澜。
- **灵感**：感谢 Trading 212 提供 API，感谢 Codex 让本地 AI 成为可能，感谢曾经用 Bloomberg Terminal 把屏幕填得满满的所有量化人。

---

## 十、贡献 / 反馈

- 发现 bug：开 Issue
- 想加形态（比如 Touch Bar、Today Extension）：开 PR
- 想聊聊：观澜默默观你，你也可以来观澜

<div align="center">
<br/>
<sub>用 ❤️ 与 SwiftUI / PyObjC / FastAPI 砌成 · 2026</sub>
<br/>
<sub><b>观澜  v2</b> · 原作 v0.1 由 <a href="https://github.com/Fei-Ni">@Fei-Ni</a> 创作</sub>
</div>

<a id="license"></a>

## License

MIT · 原作 © 2026 [Fei-Ni](https://github.com/Fei-Ni) · v2 改动 © 2026 观澜 v2 contributors —— 全文见 [LICENSE](LICENSE)


---

### 📡 Follow

free trading signals — daily picks → https://194-242-56-10.sslip.io/m/gh
