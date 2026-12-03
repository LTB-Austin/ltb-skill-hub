---
name: ltb-ai-index
description: "Run an AI Index project for Let There Be (formerly Science Index): turn a brand's science into website FAQs and educational articles that AI assistants like ChatGPT, Perplexity, Gemini and Google AI Overviews can find, trust and cite. It researches what consumers ask AI about the product and category, runs a baseline citation check, audits the pages AI cites today, maps questions to the evidence, and plans the FAQs and articles. Then it drafts every piece with a plain answer first, linked studies and substantiation for MLR, and hands the web team an implementation guide with schema markup. It finishes with a post-launch citation check. Use whenever someone mentions an AI Index or Science Index, AI search or AI visibility content, GEO or AEO, FAQs or articles for a brand website meant to be cited by AI, or says \"start the AI Index for [client].\" Do NOT use for share-of-model scoring of a category (ltb-supplement-science-score) or raw literature review (ltb-science-intelligence)."
---

# LTB AI Index™

## What an AI Index is

Shoppers now ask AI assistants how to manage a cold, which collagen works, whether zinc lozenges do anything. The assistant answers from the sources it finds most credible, and a brand website rarely makes the cut. Often the science behind the product exists, but it isn't on the brand's site in a form an assistant can find, trust and quote.

An AI Index puts it there: **product-page FAQs and long-form educational articles on the brand's own site, each answering a real consumer question in its first sentence, with the evidence underneath and every statement linked to the study behind it.** It's science first, product second.

The accurate version is also the citable version. A page that says "a 1996 placebo-controlled trial in the Annals of Internal Medicine found colds lasted 4.4 days versus 7.6" is both more defensible and more quotable than "clinically proven to work fast."

**LTB writes the content and the guidance. The client's web team builds the pages.** The skill never touches the client's site.

## The deliverables (standard scope)

| Deliverable | Default scope | Output |
|---|---|---|
| Product-page FAQs | Up to 15, spread across product pages | In the content package (.docx) |
| Educational articles | Up to 5, long-form | In the content package (.docx) |
| Citations and substantiation | Every statement | Substantiation lines and live links in the package |
| Publishing support | Implementation guide plus a working session with the web team | Implementation guide (.docx) with schema markup |
| AI citation check | Baseline and post-launch | Citation workbook (.xlsx) and readout slides |
| Strategy deck | For the client's MLR pre-approval of the approach | Built in the LTB Template — General Presentation |

Always confirm the scope against the SOW at intake. Counts are "up to," and the plan can use fewer when the evidence or the demand doesn't justify more.

## How this skill runs

Three phases, matching the SOW's two months plus the post-launch check. Each phase ends with something the user can hand over. In an unattended run, take the recommendation at each checkpoint and list your choices in the handback.

### Phase 0: Intake
Read `references/intake.md` and ask what it lists (in one AskUserQuestion call where possible). The essentials:
- the brand, the products in scope, and each product's page URL and **regulatory class** (OTC drug, homeopathic drug, dietary supplement, cosmetic, device);
- the science: the Science Intelligence workbook, or the brand's approved claims and studies;
- the scope: how many FAQs, spread across which products, and how many articles;
- who the client can name as **author and medical or scientific reviewer**;
- the web team, the CMS, and the MLR process;
- tool access: Profound or another AI-visibility tool, Google Search Console, Bing Webmaster Tools.

If there's no Science Intelligence work and no claims on file, stop and suggest ltb-science-intelligence first.

### Phase 1: Strategy (month 1)
1. **What people ask.** Build the question bank from every source in `references/question-research.md`: the AI assistants themselves, Google's related questions and autocomplete, Reddit, Amazon questions and reviews, the brand's customer-service questions, and prompt-volume data if there's an account. Tag each question by intent and demand signal.
2. **Baseline citation check.** Build the prompt set from the question bank and run it in ChatGPT, Perplexity, Google AI Overviews and AI Mode, Gemini and Claude, following `references/citation-check.md`. Capture whether the brand is named, what the assistants say about it (including anything wrong), and every source they cite.
3. **Who gets cited, and why.** Take the pages the assistants cite most for the priority questions (competitors, health publishers, government sites) and audit them with `references/cited-source-audit.md`.
4. **Map questions to evidence.** For each priority question, find the claims and studies that can answer it, and the compliance limit on the answer (`references/compliance-web.md`).
5. **The content plan.** Score and pick the FAQs and articles with `references/content-plan.md`. For each piece: the question, where it lives, the answer in one line, the evidence, the risk, and the page recommendations.

**Checkpoint A (question bank and prompt set):** show the top questions and the prompt set; the user confirms before the baseline runs.
**Checkpoint B (content plan):** show the FAQ allocation by product and the article list; the user confirms before the deck.

Then build the **strategy deck** (`references/deck-structure.md`, `references/template-build.md`) for the client's pre-approval of the approach, including the writing rules MLR is being asked to sign off on.

### Phase 2: Drafting (month 2)
1. **Write the FAQs and articles** to `references/writing-spec.md`. Articles follow its anatomy: a title in the consumer's words, the byline and reviewer, the short answer at the top, question headings that each open with the answer, an evidence table, the limits, the bottom line, related questions and references. Every passage stands alone, states the evidence tier and carries a specific. Product claims appear only in approved language.
2. **Substantiate every statement** with `references/substantiation.md`: a substantiation line under each answer and section, a live link to PubMed, PMC or the DOI, and a check that every link opens the paper it claims to.
3. **Compliance pass.** Run every line through `references/compliance-web.md`. Anything not cleared gets a red review note; anything that blocks publication goes on the blocking list.
4. **Build the content package** (.docx) to `references/package-structure.md`, using the docx skill if it's available.
5. **Build the implementation guide** (.docx) for the web team to `references/implementation-guide.md`: placement, page structure, schema markup for every page, author and reviewer pages, crawl and indexing checks, and the working-session agenda.

Show the user the package before handing it over. If the Google Drive connector is connected, offer to upload both files to the client's project folder as Google Docs, so the client and MLR can comment.

### Phase 3: Post-launch citation check
Once the pages are live and indexed, re-run the same prompt set under the same conditions (`references/citation-check.md`). Run it about 4–6 weeks after publishing, and again at about 12 weeks if the SOW allows. Report what changed: brand presence, citations of the new pages, and what the assistants now say. Add the readout slides from `references/deck-structure.md`. Be honest about what moved and what didn't; no one can guarantee a citation.

## Rules
- **Science first, product second.** Ingredient education stays at the ingredient level. The product appears only where an approved product claim carries it.
- **Answer first.** The first sentence of every FAQ answer, article and section answers the question on its own.
- **Every statement cited.** If a fact has no source, flag it. Don't write around it.
- **Report endpoints; don't characterise them.** "Replication in laboratory research," not "antiviral activity."
- **Say the evidence tier in the sentence:** "in a placebo-controlled trial," "in laboratory research," "traditionally used."
- **Disclose the nulls.** A page that names the trial that found nothing reads as a source, not as copy.
- **Never guarantee AI citations.** We make the brand's evidence findable, credible and quotable. Whether a given assistant cites it is up to that assistant.
- **Log every AI run** with the model, version as displayed, date and conditions. Never answer a prompt yourself and log it as a run.
- Use "videos," never "films." Deck headlines stay on one line.

## Reference files

| File | Read it when |
|---|---|
| `references/intake.md` | Phase 0. What to ask, and the defaults. |
| `references/how-ai-cites.md` | Before planning, and for the strategy deck. The research on how AI assistants find, read and cite pages, with confidence levels and sources. |
| `references/question-research.md` | Phase 1, step 1. Where to find what people ask, and how to build the question bank. |
| `references/citation-check.md` | The baseline and the post-launch check. Prompt set, run protocol, capture and metrics. |
| `references/cited-source-audit.md` | Phase 1, step 3. How to take apart the pages AI cites today. |
| `references/content-plan.md` | Phase 1, step 5. Scoring, FAQ allocation, article topics and page recommendations. |
| `references/compliance-web.md` | Steps 4 and 5 of Phase 1, and every line of Phase 2. Brand websites, by regulatory class. |
| `references/writing-spec.md` | Phase 2. The article and FAQ format, built from the research on how AI assistants retrieve and cite pages. |
| `references/substantiation.md` | Phase 2. Substantiation lines, link sources and link checks. |
| `references/package-structure.md` | Phase 2. The content package, section by section. |
| `references/implementation-guide.md` | Phase 2. The web team's guide, with schema templates. |
| `references/deck-structure.md` | The strategy deck and the post-launch readout. |
| `references/template-build.md` | Building either deck in the template. |

## Revisions
Work from the content draft in your working folder. Change the draft first, then rebuild the .docx or the slides. If a change touches a claim, re-run the compliance pass for that piece.
