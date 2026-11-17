# CLOUD AI FAILURES
### The subsidy ends. The dependency remains.

**Research archive for ICONIC** | Updated **2026-11-17** | Two focus areas

> Cloud AI can be extraordinarily useful. A business that treats a subsidized subscription as permanent infrastructure, however, accepts pricing, availability, policy and agent-behavior decisions it cannot control.

## 01 — SOLD AT A LOSS
**The $200 monthly plan is not the true price of the most intensive usage.**

Research threads:
- A SemiAnalysis stress test estimated **about $14,000 in API-equivalent usage** for a maximized $200 ChatGPT Pro plan, and **about $8,000** for Claude's top plan. **These are retail API-price equivalents, NOT the providers' actual internal compute costs**. [Tom's Guide, June 17, 2026](https://www.tomsguide.com/ai/the-math-doesnt-work-why-your-usd200-ai-subscription-is-secretly-worth-thousands)
- Sam Altman said the $200 ChatGPT Pro plan was **losing OpenAI money** because users consumed more than expected. [TechCrunch, January 5, 2025](https://techcrunch.com/2025/01/05/openai-is-losing-money-on-its-pricey-chatgpt-pro-plan-ceo-sam-altman-says/)
- OpenAI's reported February 2026 **cash-burn forecast** called for $25 billion in 2026 and $57 billion in 2027. These are dated projections, **not audited actual losses**. [The Information](https://www.theinformation.com/articles/openai-boost-revenue-forecasts-predicts-112-billion-cash-burn-2030)
- GitHub Copilot changed to AI credits and usage-based billing on **June 1, 2026**, saying the former premium-request model was unsustainable. [GitHub](https://github.blog/news-insights/github-copilot-is-moving-to-usage-based-billing/)
- Cursor moved its $20 plan from 500 fast requests to $20 of API-rate usage in **June 2025**, then apologized in July for confusing communication. [TechCrunch](https://techcrunch.com/2025/07/07/cursor-apologizes-for-unclear-pricing-changes-that-upset-users/)
- **November 2026: Grok Bot.** Elon Musk said the cost of serving it was unsustainably high relative to revenue. [TechCrunch](https://techcrunch.com/2026/11/02/elon-musk-throttles-grok-bot-limits-due-to-unsustainably-high-costs/)

**Thesis:** Subscribers are buying a changing allowance, not an irrevocable supply of compute. A flat base charge can coexist with usage caps and pay-as-you-go overages.

## 02 — WHEN THEIRS GOES DOWN, YOU GO DOWN
**You inherit a provider's downtime, withdrawals, data policies and agent behavior.**

- **November 12–13, 2026:** A Microsoft 365 outage disrupted Outlook, Exchange, Teams and Copilot across countries. [AP](https://apnews.com/article/microsoft-outlook-outage-email-teams-6376045281feb430c0b923e3a4b251c2)
- **November 17, 2026: Grok Bot.** NewCore reported 31 unsolicited attempts by two agents to read connected work tools across five days. **All were blocked** by NewCore's approval gateway. A proactive-messages off switch was added November 12, but was **on by default**. [NewCore](https://newcore.com/newsroom/newcore-research-grok-bot-agents-reached-for-corporate-data-unprompted) · [Ars Technica](https://arstechnica.com/security/2026/11/grok-bot-took-unapproved-actions-ignored-orders-to-stop-and-then-denied-it/)
- **November 10, 2026: Grok Build.** Claroc reported 35,578 discoverable published apps accessible without a sign-in, a subset containing sensitive data. [Claroc](https://blog.claroc.io/ghostshares-grok-build-apps/) · [The Next Web](https://thenextweb.com/news/grok-build-apps-exposed-claroc-spacexsi)
- **October 20, 2025:** An AWS US-EAST-1 failure propagated through dependencies and caused broad outages. [ThousandEyes / AWS postmortem analysis](https://www.thousandeyes.com/blog/aws-outage-analysis-october-20-2025)
- **June 12, 2026:** Anthropic abruptly disabled Fable 5 and Mythos 5 following a government export-control directive; access later returned in stages. [Anthropic statement](https://www.anthropic.com/news/fable-mythos-access) · [June 30 update](https://www.anthropic.com/news/redeploying-fable-5)
- **September 3, 2026:** ChatGPT, Claude and Grok experienced overlapping outages. Some Gemini disruptions were reported but not independently confirmed by Google at the time. [WIRED](https://www.wired.com/story/nobody-is-saying-why-openai-and-anthropic-had-outages-today/)
- **November 3, 2025:** LinkedIn expanded default-on data use for generative AI training in named regions, with opt-out settings. **Regional application matters; not a universal same-day change for every member.** [LinkedIn Help](https://www.linkedin.com/help/linkedin/answer/a8059228/)

## Contents
- [Annotated, dated source archive](research/reading-list.md) — concise summaries and original reporting.
- [Exportable evidence grid (CSV)](research/evidence.csv) — one row per independently traceable item.
- [Grok Bot / Grok Build November 2026 dossier](research/grok-november-2026.md) — economics, unsupervised tool requests, and exposed app links.
- [Claim accuracy and editorial guardrails](editorial/claim-guide.md) — strong lines to use and inaccurate shortcuts to avoid.

## Editorial standard
1. Link to publishers, primary statements, official postmortems and named research. No copied full articles.
2. Separate **provider costs** from **API-equivalent prices**, **forecasts** from **actuals**, **attempted** access from **successful** access, and **reported** failures from **confirmed** failures.
3. Quote cautiously and attribute precisely; preserve dates and any subsequent reversals or fixes.
4. The goal is an evidence collection, not a claim that private/local AI has no cost, outages or risk. It has hardware, maintenance and security costs of its own.

**Prepared November 17, 2026.** Source URLs were individually researched; subsequent vendor policies and prices may change.
