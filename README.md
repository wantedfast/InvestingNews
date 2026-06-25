# InvestingNews

Versioned automation prompts and operating notes for market-news research workflows.

## Automations

### A股盘前消息面简报

- Automation ID: `a`
- Local Codex path: `$CODEX_HOME/automations/a/automation.toml`
- Repository copy: `automations/a/automation.toml`
- Schedule: weekday mornings at 08:30 Beijing time
- Output: Markdown A-share pre-market news brief

This automation generates a pre-market A-share news brief after first confirming that the current day is a normal SSE/SZSE trading day. If the trading day cannot be confirmed, or if the day is not an A-share trading day, it must stop and output only:

```text
今日无法确认/不是 A股交易日，不生成盘前简报。
```

## Research Window

The information window is from the prior A-share close to 08:30 Beijing time on the report date.

Priority inputs:

- Post-close A-share announcements
- Overnight U.S. equities and global risk appetite
- Overseas first-party or near-first-party research and market commentary
- Overseas company earnings releases, guidance, IR materials, SEC filings, and exchange disclosures
- Morning policy, industry, and company news

Old intraday news that was already fully traded in the previous A-share session should not be treated as a fresh catalyst.

## Required Output Logic

The brief is designed for a research-plus-trading workflow. It should not only list what happened; it must explain why the information matters for A-shares.

### External Market Translation

The U.S. market and key-asset section must use:

```text
data + explanation + A-share mapping + trading implication
```

Do not write only index levels, percentage changes, or labels such as "mixed", "strong", or "weak".

For example:

```text
Nasdaq weak while Dow is firm -> high-valuation technology is under pressure while lower-volatility cash-flow assets are holding up -> A-share technology needs earnings and volume confirmation -> high-position pure themes are prone to gap-up selling.
```

### Mandatory Asset Coverage

The automation must explain these items in plain A-share trading language:

- U.S. major indexes
- Nasdaq
- Philadelphia Semiconductor Index / SOX
- Russell 2000
- AI, semiconductor, consumer electronics, new energy, healthcare, and ADR signals when relevant
- U.S. dollar index
- U.S. Treasury yields
- RMB
- Gold
- Crude oil
- Copper

Each important index or asset must answer:

- What happened?
- Through what path can it affect A-shares?
- Which A-share styles or industries does it support or pressure?
- What should be watched during the session to validate the signal?

If an asset does not form a clear A-share mapping, write that it has no strong mapping instead of forcing a conclusion.

### Direction Buckets

The strongest A-share mappings must be grouped into:

- `利好但需承接`
- `只算情绪修复`
- `偏压制`
- `不该主看`

This prevents the brief from treating all overseas movements as equal-weight signals.

## Source Discipline

Preferred overseas sources include:

- Company IR pages and earnings releases
- SEC or exchange filings
- Reuters and public Bloomberg pages
- Public official summaries from Morgan Stanley, Goldman Sachs, JPMorgan, UBS, Citi, Bank of America, Barclays, Nomura, Jefferies, Bernstein, HSBC, and CLSA
- Media reports that directly quote identifiable institutional analysts or strategy teams

Domestic media and Chinese finance platforms can be used as auxiliary clues. If an overseas research view only appears in domestic secondhand reporting, mark it as `未见一手公开来源` and do not treat it as high-confidence.

## Runtime Memory

The Codex runtime memory file is local and intentionally not committed:

```text
$CODEX_HOME/automations/a/memory.md
```

It records recent main/secondary/cautious/ignored directions, verified and unverified catalysts, repeated industry chains, institutional re-rating logic, and crowding risks. When updating the automation, record the decision there so future runs do not rediscover the same context.

## Updating The Automation

1. Update the live Codex automation through the app or automation tool.
2. Copy the live `automation.toml` into `automations/a/automation.toml`.
3. Update this README when the operating rules change.
4. Commit and push the repository copy.

## Compliance

The generated brief is for news-flow and market-structure research only. It is not securities investment advice.
