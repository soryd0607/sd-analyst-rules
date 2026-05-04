# sd-analyst-rules

A rules file that turns Claude (via the [TradingView MCP](https://github.com/tradesdontlie/tradingview-mcp)) into a disciplined **supply & demand analyst** using the set-and-forget methodology.

## What problem does it solve?

Out of the box, Claude will happily draw zones wherever you point it. This rules file enforces a strict, methodology-consistent workflow: it refuses to mark a zone without a valid basing + explosive move, always checks the higher timeframe trend and curve before classifying a setup, and outputs a structured trade management plan (aggressive vs. non-aggressive) for every zone it identifies. No improvising, no blending with other strategies.

## Prerequisites

- [TradingView Desktop](https://www.tradingview.com/desktop/) running with CDP enabled (port 9222)
- [Node.js 18+](https://nodejs.org/)
- [tradesdontlie/tradingview-mcp](https://github.com/tradesdontlie/tradingview-mcp) installed and connected to Claude Code
- [Claude Code](https://claude.ai/code) (CLI, desktop app, or IDE extension)

## Install options

### Option 1 — Drop in as CLAUDE.md (recommended)

Clone this repo into any project folder and Claude Code will automatically pick up `CLAUDE.md` as persistent context for every session in that folder:

```bash
git clone https://github.com/soryd0607/sd-analyst-rules.git my-trading-project
cd my-trading-project
claude  # Claude Code launches with S/D rules pre-loaded
```

### Option 2 — Paste at session start

Copy the contents of `CLAUDE.md` and paste it into a Claude Code session as your first message. The rules apply for that session only.

### Option 3 — Save as a slash command

Save the contents of `CLAUDE.md` to `.claude/commands/sd-mode.md` in any project folder:

```bash
mkdir -p .claude/commands
cp CLAUDE.md .claude/commands/sd-mode.md
```

Then invoke it at any time in a Claude Code session with `/sd-mode`.

## How it works

Every analysis follows this fixed workflow:

1. **HTF trend** — Identify whether the higher timeframe is in an uptrend, downtrend, or sideways. If a trendline isn't blatantly obvious, it's sideways.
2. **Curve** — Locate current price relative to the HTF supply and demand zones. Above the 50% midpoint = supply-zone territory. Below = demand-zone territory.
3. **ETF zone** — Scan the entry timeframe for valid zones: basing candles followed by an explosive move away. Both parts are required. No explosion = no zone.
4. **High / Low odds classification** — Zone direction vs. HTF trend + curve position + profit margin to the next opposing HTF zone.
5. **Management plan** — High odds → non-aggressive (1:3+ RR, let it run). Low odds → aggressive (0.5% risk, 1:1 TP or move SL to breakeven at 1:1).

The output for every zone is a structured block covering zone range, HTF context, classification, and a full trade management plan.

## Timeframe pairings

| Entry (ETF) | Higher (HTF) |
|-------------|-------------|
| 1m | 15m |
| 5m | 1h |
| 15m | 4h |
| 1h | 1D |
| 4h | 1W |
| 1D | 1M |

## Credit

Methodology based on the **Set-and-Forget Supply & Demand** framework. Rules adapted for programmatic chart analysis via Claude Code + TradingView MCP.

TradingView MCP: [github.com/tradesdontlie/tradingview-mcp](https://github.com/tradesdontlie/tradingview-mcp)

## License

MIT — see [LICENSE](LICENSE).
