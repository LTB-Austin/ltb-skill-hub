# AI citation check — baseline and post-launch

The citation check shows what AI assistants say and cite for the brand's key questions, before the content goes live and after. It's sampled, not scored: assistants change answers run to run and version to version, so report rates, not rankings.

## The prompt set
Build 12–20 prompts from the question bank. Fewer prompts run several times beat many prompts run once.

| Type | Share | Example | Rule |
|---|---|---|---|
| **Category** | About half | "What actually shortens a cold?" | Never names the brand |
| **Ingredient** | About a quarter | "Do zinc lozenges work for colds?" | Never names the brand |
| **Brand** | 2–4 | "Does Cold-EEZE work?" "How does Cold-EEZE work?" | Labeled as brand prompts; reported separately |
| **Comparison** | 1–2 | "Zinc lozenges vs. nasal spray for a cold" | Category level |

Phrase prompts the way a consumer types or speaks them. The user approves the set at Checkpoint A, and **the same set is used for the post-launch check.**

## Assistants and runs
- **Assistants:** ChatGPT, Perplexity, Google AI Overviews (search), Google AI Mode, Gemini, Claude. Add Microsoft Copilot or Amazon Rufus if the client cares about them.
- **Runs:** 3 per prompt per assistant by default (5 if the client wants more confidence). Each run in a new chat.
- **Conditions:** a clean, logged-out or dedicated account where possible; memory off; temporary chat where offered; US region. Log every run's conditions in this shape:

```
assistant=ChatGPT; version="as displayed"; surface=web; session=new-chat; memory=off; temp_chat=yes; login=dedicated; region=US; date=2026-12-10; time=14:03 ET
```

Run them through Claude in Chrome (load its tools in one call, open a fresh tab, and tell the user what account state you see). Never answer a prompt yourself and log it as a run. If Claude is one of the assistants, run it in its web UI in a fresh chat like the others. Don't change account settings beyond memory and temporary chat, and only with the user's OK.

## What to capture per run

| Field | What goes in it |
|---|---|
| Run ID, prompt ID, assistant, conditions | As above |
| Brand named? | Yes / No; and position (first, second…) if products are listed |
| Competitors named | In order |
| What it says about the brand | Short paraphrase, plus anything **wrong or outdated** (flag it) |
| Cited sources | Every URL, with its domain typed as: brand-owned · competitor · health publisher · government/academic · retailer · Reddit/forum · video · reference (e.g. Wikipedia) · other |
| Brand site cited? | Yes / No; which URL |
| The claim it leans on | The fact or study the answer rests on, if any |
| Answer shape | Lists products · gives general advice · refuses or hedges |

Save the raw answer text with each run.

## Metrics
- **Brand presence:** share of runs naming the brand, by prompt type and assistant.
- **Brand-site citation rate:** share of runs citing any brand-owned URL.
- **Source mix:** share of citations by domain type, by assistant.
- **Top cited pages:** the 10–15 URLs cited most for the category prompts. These go to the cited-source audit.
- **What the assistants believe:** the facts and studies they lean on, and any errors about the brand.

Always write findings with N: "Cold-EEZE was named in 7 of 18 ChatGPT runs of the category prompts (Dec 10, 2026)," never "ChatGPT recommends Cold-EEZE."

## Post-launch
- Re-run the identical prompt set under the same conditions about 4–6 weeks after the pages are live and confirmed indexed (check the URLs in Google with `site:` or Search Console, and in Bing). Re-run at about 12 weeks if the SOW allows.
- Log any assistant version changes since the baseline; they can move results on their own.
- Report the change in each metric, plus **new-page citations**: which of the new FAQs and articles were cited, for which prompts, on which assistants.
- Be honest. If nothing moved yet, say so, say why it might not have (indexing, refresh cycles, competition), and say what to watch next.

## Output
`<Client>_AI_Citation_Check_<date>.xlsx` with tabs: Question Bank · Prompt Set · Run Log · Coded Runs · Metrics · Top Cited Pages · Brand Errors · Method Log. The post-launch check adds Post-Launch Runs and Change. The Method Log holds everything needed for someone else to repeat it.
