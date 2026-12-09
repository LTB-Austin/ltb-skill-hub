# The post-launch citation check

Re-run the baseline's prompt set once the pages are live and indexed, then report what changed. The baseline workbook from `ltb-ai-index` holds the prompts, the conditions and every original run; ask for it if it isn't in the project folder.

## When
About 4–6 weeks after the pages are live and confirmed indexed. Ask the client's web lead to confirm the pages are live; check indexing yourself with a `site:` search on Google and Bing for each new URL. Re-run at about 12 weeks if the SOW allows.

## How
- **Identical prompts**, same IDs, same six assistants, one run each, in a new chat per prompt.
- **Same conditions** as the baseline's Read me tab (free or default models, the same account states, incognito Claude, US). Where something can't match (a model changed, an account was signed in), log the difference.
- **Same capture fields and coding** as the baseline (in the baseline workbook's Runs tab), plus one more: **new page cited**, naming which new FAQ page or article URL, if any.
- Use the same browser practice as the baseline: one tab per assistant, launch and collect in separate calls, confirm each answer finished before reading it, sponsored results logged apart from organic mentions, small tool output.
- Log assistant version changes since the baseline; they can move results on their own.

## What to report
- **Change in each metric** with both bases and dates: "Brand answers citing coldeeze.com: 9 of 12 (Dec 9, 2026) → 11 of 12 (Apr 14, 2027)."
- **New-page citations:** which new pages were cited, for which prompts, by which assistants.
- **What the assistants now say** to the brand prompts, against what they said at baseline (two or three key questions, short quotes).
- **Gaps closed and still open,** against the baseline's Gaps findings.
- Be honest. If nothing moved yet, say so, say why it might not have (indexing, refresh cycles, the assistant's own source preferences), and say when to check again. Never claim a citation was caused by the content unless the new page is the cited URL.

## Output
- Add to the baseline workbook (as `<Brand>_AI_Baseline_v2.xlsx`): **Post-launch runs** (same columns plus "New page cited") and **Change** (each metric before and after, as formulas over the two run tabs).
- Readout slides, per `readout-deck.md`.
