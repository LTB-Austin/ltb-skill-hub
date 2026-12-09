# The baseline AI citation test

The baseline shows what AI assistants say and cite for the brand's key questions before any content goes live. It's a sampled snapshot, not a score: answers change run to run and version to version, so report rates with their base, never rankings. The same prompt set and conditions are re-run after launch by `ltb-ai-index-build`, so log everything someone would need to repeat it.

## The prompt set (default 16)

| Type | Count | Example | Rule |
|---|---|---|---|
| **Category** | 8 | "What actually shortens a cold?" | Never names the brand |
| **Ingredient** | 4 | "Do zinc lozenges work for colds?" | Never names the brand |
| **Brand** | 3 | "Does Cold-EEZE work?" · "How does Cold-EEZE work?" · "Is Cold-EEZE safe?" | Reported separately |
| **Comparison** | 1 | "Zinc lozenges vs. nasal spray for a cold" | Category level |

Phrase every prompt the way a consumer types or says it. Give each an ID (P01–P16). The user confirms the set at Checkpoint A; after that it doesn't change, because the post-launch check must match it.

## Assistants, runs and conditions
- **Six assistants:** ChatGPT, Perplexity, Google AI Overviews (a normal Google search), Google AI Mode, Gemini, Claude. That's 96 runs.
- **One run per prompt per assistant.** Each in a new chat.
- **The public's setup:** the free or default model each assistant offers. The user's own signed-in accounts are fine; logged out is fine where the assistant allows it. Claude in an incognito chat on the free default model. US region.
- **Log the conditions as they actually were**, per assistant and per prompt where they changed (for example, "Gemini signed in from P02 on; P01 logged out"). One line per assistant in the Read me tab:

```
ChatGPT: logged out, free model, new chat per prompt, US, Dec 9 2026
```

Never change an account's settings. If a pop-up, consent screen or sign-in wall blocks a run, ask the user to clear it, then continue.

## Running it in a browser
Use the user's preferred browser tool (Claude in Chrome, or the built-in browser if Chrome isn't connected). Load its skill first. Practical notes from past runs:
- **Open one tab per assistant** and reuse it with a new chat per prompt. Launch a prompt in one call and collect the answer in a later call, so no single call runs long enough to time out.
- **Know when an answer is done** before reading it: the stop button is gone and the answer's action buttons (copy, thumbs up) have appeared, or the text length has stopped changing across two polls. Confirm the prompt was actually sent; a second tab can silently fail to send.
- **ChatGPT logged out** may not label message roles in the page. Read the main content's text and take citations from the source pills and links; read product cards from image alt text.
- **Google AI Overviews:** search the prompt on google.com; the overview is the smallest block that starts with "AI Overview." Not every search shows one: log "no AI Overview" as a result. **AI Mode** is its own tab (google.com, AI Mode).
- **Sponsored results are not answers.** Log a brand's sponsored ad or shopping unit separately from an organic mention.
- **Keep tool output small.** Store each raw answer in a variable or file and print only a one-line summary per run. Dumping full answers into the conversation wastes context.
- If an answer was read before it finished, re-run that prompt and note it.

## What to capture per run

| Field | What goes in it |
|---|---|
| Prompt ID, assistant | P01–P16, one of the six |
| AI answer shown | Yes / No (for Google AI Overviews) |
| Brand named (organic) | Yes / No |
| Brand image or product card | Yes / No |
| Brand sponsored ad | Yes / No |
| Ingredient mentioned | Yes / No (for example, zinc) |
| Competitor brands named | In order |
| What it says about the brand | Short paraphrase, plus anything wrong or outdated (flag it) |
| Sources cited | Every domain or URL, typed: brand-owned · competitor · health publisher · government/academic · health system · retailer · forum · video · reference · other |
| Brand site cited | Which page |
| Lead | The answer's first sentence or main claim |

Save every raw answer.

## Metrics
- **Brand named**, by prompt type, and by assistant within type: "0 of 48 category answers."
- **Ingredient mentioned**, by type: shows whether the category is recommended even when the brand isn't.
- **Brand answers:** what each assistant said when asked about the brand by name, and how many hedged on the evidence.
- **Brand-site use:** in how many brand answers the brand's own site or label was a source, and which of its pages.
- **Top sources:** most-cited domains across non-brand answers, and across brand answers. How many non-brand answers cited any brand's own site (the brand's or a competitor's).
- **Gaps:** wrong facts, outdated claims, missing studies, questions answered from weak pages.

Write findings with their base and date: "Cold-EEZE was named in 0 of 48 category answers (Dec 9, 2026)."

## Output
`<Brand>_AI_Baseline_v1.xlsx`, built with the xlsx skill:
- **Read me:** purpose, date, assistants and conditions, prompt counts, how to read the tabs.
- **Prompts:** ID, type, prompt.
- **By type and assistant:** named and ingredient counts per type per assistant, with formula totals.
- **Headline:** the key rates as formulas over the Runs tab.
- **Top sources** and **Top sources (brand answers)**: domain, type, count.
- **Runs:** one row per run with every capture field, Yes/No cells colour-coded.
- **Findings:** 8–12 numbered findings, each with its base and the slide it feeds.

The post-launch check (in `ltb-ai-index-build`) adds its own runs and a change tab to this workbook.
