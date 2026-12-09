# Question research — what people actually ask

The content only works if it answers questions people actually ask. Don't guess. Build a **question bank** from several sources, and tag each question with where it came from and how much demand there is behind it.

## Sources, in order of value

| Source | How to read it | What it tells you |
|---|---|---|
| **The brand's own customer questions** | Ask the client for customer-service logs, FAQ inbox themes, consumer research, retailer questions | The most real, and the most product-specific. Ask for it at intake |
| **Prompt-volume data** (Profound Prompt Volumes, or similar AI-visibility tools) | Only if LTB or the client already has an account; don't ask for access | Estimated volumes of real AI prompts. Panel-based and modeled, so treat numbers as directional |
| **The AI assistants themselves** | In ChatGPT, Perplexity, Gemini and Google AI Mode, ask broad category questions ("how do I get over a cold faster") and record the follow-up questions they suggest and the sub-questions their answers cover | How the assistants break the topic down, which is how they'll search for sources |
| **Google** | "People also ask" boxes, autocomplete, related searches and AI Overviews for the head terms | Search demand, phrased the way people type it |
| **Amazon** | Customer questions and answers, and review language, on the brand's and competitors' listings; Rufus suggested questions | Purchase-stage questions: dosing, timing, "does it work," side effects, comparisons |
| **Reddit and forums** | Search the category on Reddit (and relevant subreddits) | The unfiltered version: skepticism, myths, what people tried |
| **Competitor and publisher FAQs** | The FAQ sections of competitor sites and of health publishers that AI cites | Which questions are already answered well, and which aren't |

Use Claude in Chrome or the built-in browser for the live sources, and web search for the rest. Public pages only; don't sign in to anything except the client's own tools, with the user's permission.

## Building the bank

One row per distinct question, phrased the way a consumer would ask it.

| Field | What goes in it |
|---|---|
| Question | In the consumer's words |
| Intent | **Category** ("can you shorten a cold?") · **Ingredient** ("does elderberry work?") · **Product** ("how does Cold-EEZE work?") · **Use** (timing, dose, who it's for) · **Safety** ("can kids take it?") · **Comparison** ("lozenge or spray?") · **Myth** ("does zinc prevent colds?") |
| Sources | Where it appeared (list every one) |
| Demand signal | High / Medium / Low, from how many sources it appeared in and any volume data |
| Product | Which product page it belongs to, if any |
| Answerable? | Can the evidence answer it? Yes / Partly / No (filled in at Phase 4, when the proposals are checked against the science on file) |

Merge near-duplicates and keep the most natural phrasing. Expect 60–150 questions before merging, and 30–60 after.

## What to look for
- **The questions behind the purchase:** "does it actually work," "how fast," "when should I take it," "is it safe for…," "what's the difference between…"
- **Myths and misinformation** the assistants repeat, especially about the brand. A wrong answer in the baseline is a content opportunity.
- **Questions only the brand's evidence can answer well:** formulation, dose, the specific trial.
- **Questions that need a "no."** ("Does it prevent colds?") A clear, compliant "no" gives the assistants an unambiguous answer to quote.

## Output
A short question bank (it can live in the baseline workbook's Prompts tab notes) and the 16 prompts shown at Checkpoint A. At this stage a light pass is enough: the baseline itself shows what the assistants do with these questions.
