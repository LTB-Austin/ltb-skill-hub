---
name: ltb-ai-index
description: "Start an AI Index project for Let There Be (formerly Science Index): run the baseline AI citation test, then build the kickoff deck that presents the results and proposes the FAQs, articles and writing rules. It builds a prompt set from what consumers ask, runs it in ChatGPT, Perplexity, Google AI Overviews, AI Mode, Gemini and Claude, codes every answer into a baseline workbook, and turns the findings into a kickoff and working-session deck in which every proposed FAQ and article is tied to something the baseline found. Use whenever someone says \"start the AI Index for [client],\" asks for an AI Index baseline, an AI citation test, AI visibility or GEO/AEO research for a brand, or an AI Index kickoff deck. Once the client agrees the plan, the next step is ltb-ai-index-build (drafting, packaging and the post-launch check). Do NOT use for share-of-model scoring of a category (ltb-supplement-science-score) or raw literature review (ltb-science-intelligence)."
---

# LTB AI Index™: baseline and kickoff

## What an AI Index is

Shoppers ask AI assistants how to manage a cold, which collagen works, whether zinc lozenges do anything. The assistant answers from the sources it finds most credible, and a brand website rarely makes the cut. An AI Index puts the brand's science on its own site in a form assistants can find, trust and quote: product-page FAQs and long-form articles, each answering a real question in its first sentence, with the evidence underneath.

**LTB writes the content and the publishing guide. The client's web team publishes it.** LTB never needs access to the client's site, and nothing in this skill's output should suggest it does.

## The two skills, in order

| Step | Skill | Output |
|---|---|---|
| 1. Baseline test | **this skill** | Baseline workbook (.xlsx) |
| 2. Kickoff deck | **this skill** | Kickoff and working-session deck (Slides artifact) |
| 3. Build and package | `ltb-ai-index-build` | Writing rules for MLR, content package (.docx), implementation guide (.docx) |
| 4. Post-launch check | `ltb-ai-index-build` | Re-run of the same prompts, readout slides |

The baseline runs **before** the kickoff, so the kickoff presents real results and proposals built from them. Nothing is drafted in this skill: the FAQs and articles are proposals until the client agrees them.

## What the baseline usually shows, and why it shapes the plan

Expect this pattern, and test it rather than assume it:
- **Everyday category questions** ("What shortens a cold?") are answered from neutral sources with nothing to sell: Mayo Clinic, CDC, NIH, health systems, PubMed. Brand sites are rarely cited there, and brand content won't change that.
- **Questions that name the brand** ("Does Cold-EEZE work?") send assistants to the brand's own site, alongside labels and studies. This is where brand content moves the answer, and it is the moment a shopper is deciding whether to buy.
- **Narrow ingredient questions** (forms, dose, timing) are often answered from smaller sites, so a well-cited brand page can get into the mix.

So the plan puts its weight on the answers where the brand is named. Present the everyday-question finding as education (why AI cites neutral sources), never as a list of things the client should fix elsewhere.

## How this skill runs

In an unattended run, take the recommendation at each checkpoint and list your choices in the handback.

### Phase 0: Intake
Read `references/intake.md`. Get the brand, products and page URLs, regulatory class, the science on file (Science Intelligence workbook or approved claims), the SOW scope and the kickoff date. Ask only what's missing, in one AskUserQuestion call.

### Phase 1: The prompt set
Build it from what people actually ask (`references/question-research.md`; a light pass is enough at this stage). Default: **16 prompts**: 8 category, 4 ingredient, 3 brand, 1 comparison (`references/citation-check.md`).

**Checkpoint A:** show the 16 prompts by type. The user confirms or swaps.

### Phase 2: Run the baseline
Run every prompt once in each of the six assistants, following `references/citation-check.md`: in a browser, on the free or default models the public uses (the user's own signed-in accounts are fine), every run logged with its conditions. Never answer a prompt yourself and log it as a run.

### Phase 3: Read the results
Code every run, then work out (`references/citation-check.md`, Metrics):
- how often the brand is named and its ingredient mentioned, by prompt type and assistant;
- what each assistant says when asked about the brand by name, in short quotes, including anything wrong or outdated;
- which sources get cited, and where the brand's own site appears (and which of its pages);
- the gaps: wrong facts, missing studies, unanswered questions, weak brand-site pages assistants still quote.

Optionally take the most-cited pages apart with `references/cited-source-audit.md`.

### Phase 4: Proposals
Derive the plan from the findings with `references/proposals.md`: the proposed FAQs (each with the baseline finding behind it), the proposed articles, and the writing rules MLR will be asked to pre-approve. Check every proposal against `references/compliance-web.md`.

**Checkpoint B:** show the FAQs by product and the article list, each with its baseline reason. The user confirms before the deck.

### Phase 5: The baseline workbook
Build `<Brand>_AI_Baseline_v1.xlsx` (tabs in `references/citation-check.md`, Output) with the xlsx skill. Send it to the user.

### Phase 6: The kickoff deck
Build it slide by slide from `references/kickoff-deck.md`, in the LTB template (`references/template-build.md`). Send the deck's link.

## Rules
- **Every proposal traces to the baseline.** Each FAQ and article carries a one-line reason from the results. If you can't name one, drop it.
- **Proposals, not copy.** The kickoff shows questions and directions. Drafting happens in `ltb-ai-index-build` after the client agrees.
- **Brand content, written for the brand.** Never propose pages, titles or lines that argue against the product ("the evidence is mixed," "what's still unknown"). Accuracy comes from claiming only what the label and studies support.
- **Stay in scope.** No recommendations about retail listings, label databases, earned media or anything else outside the SOW. Context about how AI picks sources is fine as education.
- **Report with N.** "Named in 0 of 48 category answers (Dec 9, 2026)," never "ChatGPT recommends X."
- **Never guarantee citations.** We make the evidence findable, credible and quotable; whether an assistant cites it is up to the assistant.
- Use "videos," never "films." Deck headers stay on one line.

## Reference files

| File | Read it when |
|---|---|
| `references/intake.md` | Phase 0 |
| `references/question-research.md` | Phase 1 |
| `references/citation-check.md` | Phases 1–3 and 5: prompt set, run protocol, browser notes, coding, metrics, workbook |
| `references/cited-source-audit.md` | Phase 3, optional |
| `references/how-ai-cites.md` | Phase 4 and the deck: the research on how assistants choose sources |
| `references/proposals.md` | Phase 4: from findings to FAQs, articles and writing rules |
| `references/compliance-web.md` | Phase 4: what each regulatory class allows |
| `references/kickoff-deck.md` | Phase 6: the slide-by-slide structure and deck rules |
| `references/template-build.md` | Phase 6: building in the LTB template |

## Handing over
Send the workbook and the deck link, list any checkpoint choices made unattended, and name the next step: once the client agrees the FAQs, articles and writing rules at kickoff, run `ltb-ai-index-build`.
