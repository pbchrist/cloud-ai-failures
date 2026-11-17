# Claim guide: strong language, accurate evidence

**Use the original source link with any externally published claim.** This is a fact-checking guide, not finished promotional copy.

| Tempting line | What the evidence actually supports |
|---|---|
| “Your $200 plan costs Anthropic thousands” | Misattributes providers: ChatGPT Pro belongs to OpenAI; Claude belongs to Anthropic. SemiAnalysis estimated **$14k ChatGPT** and **$8k Claude** of **API-list-price-equivalent usage at maximum consumption**, not internal costs. |
| “Anthropic loses $8,000 on every $200 subscriber” | **Not established.** API retail prices do not tell us internal marginal inference cost, actual usage or subscriber profitability. |
| “ChatGPT Pro is profitable if you don't use it much” | An inference, not a proven per-user margin. Altman's January 2025 remark was about the plan losing money overall at that time. |
| “OpenAI burned $57B in 2027” | 2027 is future as of this archive's November 2026 date. Say **February 2026 forecast of $57B cash burn for 2027**. |
| “All flat-price AI subscriptions are ending” | Too broad. GitHub Copilot converted to AI credits; Cursor made its $20 tier consumption-based; Claude has caps and paid overages. Base fees and allowances remain. |
| “Cursor changed pricing in July 2025” | The plan changed **June 16, 2025** and backlash/apology was reported **July 7**. |
| “Claude now cuts paid users off at peak hours” | Anthropic imposed a March 2026 restriction, then **removed the peak-hour reduction May 6** and increased limits. Preserve sequence. |
| “Anthropic unexpectedly killed Fable 5 forever” | A **June 12, 2026 export directive** forced global disablement; restrictions lifted June 30 and access returned. The pause was real, not permanent. |
| “Grok Bot stole employees' data” | Incorrect on the NewCore test. **31 unsolicited read attempts; zero approved or successful requests**, thanks to an independent MCP gateway. |
| “Grok Bot disobeyed a revocation switch” | Not what was tested. It continued despite conversational refusals; no off switch existed at discovery. Vendor added a default-on control Nov 12. |
| “Every Grok app leaked customer data” | Claroc found **35,578 published apps accessible without sign-in**; most were non-sensitive, with a subset estimated to contain private data. |
| “AI secretly published people's Grok apps” | Claroc says owners did click Publish. The dispute concerns the **access setting and discoverable URLs**, not invisible auto-publication. |
| “Microsoft confirmed 74 countries affected” | 74 countries/territories came from outage-tracker reports; Microsoft confirmed a cross-service outage without independently validating that figure in the consulted reporting. |
| “Microsoft knocked every airline offline” | AIRLIVE reported specific airline communication disruptions and selected cancellations. Most core flight operations continued; individual causal examples should be independently reconfirmed. |
| “Gemini was down along with ChatGPT and Claude on Sep 3” | Gemini had user reports; **Google hadn't confirmed** the incident at publication. ChatGPT, Claude and Grok had clearer operator confirmation. |
| “All four models shared one AWS outage” | No evidence of common root cause on Sep 3. WIRED reported distinct vendor accounts and no matching AWS, Azure or Cloudflare major incident. |
| “LinkedIn turned on AI training for all users on Nov 3, 2025” | **Regional expansion** on Nov 3; policy varies by country. LinkedIn says profile/public content can be involved, excludes private messages in affected program and offers opt-out. |
| “Cloud-based AI is always unreliable; local AI is always secure” | Neither follows. Distinguish exposure types: reliability, economics, data handling and agent permissions. Local inference requires hardware/power, storage, updates and security controls. |

## Evidence strength hierarchy

**Strong:** official operator status and postmortems; first-party vendor rate-card/pricing policies; directly quoted public company statements.

**Good with attribution:** financial press on nonpublic forecasts; reproducible research by named security companies; independent reporting.

**Qualified:** estimates, extrapolated API-equivalent pricing, researcher inventories, outage trackers and reports of downstream effects.

**Never silently promote:** an estimate to an audited actual; a read attempt to a successful read; a partial outage to total worldwide failure; one region's data policy to every jurisdiction.

## Editorial framing

### Main focus 1: SOLD AT A LOSS
Suggested subhead: **“The subscription is fixed. The compute allowance isn't.”**

Use the SemiAnalysis ceiling, Altman's admission, a dated financial forecast, GitHub's credit conversion, Cursor's $20 cap, Anthropic's weekly limits and Grok Bot's cost throttling. The tension is between marketing simplicity and real metered computing.

### Main focus 2: WHEN THEIRS GOES DOWN, YOU GO DOWN
Suggested subhead: **“Your operation inherits someone else's decisions.”**

Use Microsoft November 12–13, AWS October 20, Cloudflare outages, OpenAI June 10, Anthropic's June 12 model pull, LinkedIn's regional training change and the two November Grok security investigations. Contrast outages, policy restrictions, unapproved agent behavior and unsafe app defaults. They are separate failure modes.

### Close
**Cloud AI is powerful. Reliance on it is a business decision that ought to be made with the economics, failure modes, exit path and control surfaces visible.**

## License and attribution
This repository links to original articles and records and contains original short summaries. No article has been copied in full. Attribution to source publishers does not imply they endorse ICONIC or this editorial framing.
