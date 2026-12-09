---
name: ltb-ai-index-build
description: "Run and package an AI Index for Let There Be once the kickoff has agreed the plan: send the writing rules to MLR for pre-approval, draft the agreed product-page FAQs and educational articles with every statement substantiated and linked, run the compliance pass, build the content package (.docx) for MLR and the implementation guide (.docx) with schema markup for the client's web team, then run the post-launch citation check against the baseline and add the readout slides. Use whenever someone says \"draft the AI Index content,\" \"write the FAQs and articles for [client],\" \"package the AI Index,\" \"build the implementation guide,\" \"send the writing rules to MLR,\" or \"run the post-launch check.\" Runs after ltb-ai-index, which does the baseline and the kickoff deck; if there's no baseline or no agreed plan yet, run that first. Do NOT use for raw literature review (ltb-science-intelligence)."
---

# LTB AI Index™: build and package

This skill picks up after the kickoff. `ltb-ai-index` ran the baseline and built the kickoff deck; the client has now agreed the FAQs, the articles and the writing rules. This skill writes the content, packages it for MLR and the web team, and measures the result after launch.

**LTB writes the content and the publishing guide. The client's web team publishes it.** Nothing here touches the client's site or asks for access to it.

## What you need before starting
- **The baseline workbook** (`<Brand>_AI_Baseline_v1.xlsx`): prompts, conditions, runs, findings.
- **The agreed plan:** the FAQs by product and the articles, as confirmed at kickoff (the kickoff deck, plus any changes from the meeting).
- **The writing rules** as agreed at kickoff, and MLR's approval once it comes back.
- **The science:** the Science Intelligence workbook or the approved claims and studies, plus any MLR rulings on wording.
- **Who publishes** and **the reviewer**, if the client named one.

If the baseline or the agreed plan is missing, stop and suggest running `ltb-ai-index` first. Ask for anything else that's missing in one AskUserQuestion call.

## How this skill runs

The phases follow the SOW: Month 1 rules and first drafts, Month 2 drafting and packaging, then the post-launch check. Each phase ends with something the user can hand over. In an unattended run, take the recommendation at each checkpoint and list your choices in the handback.

### Phase 1: Writing rules to MLR (Month 1)
Build the rules document from `references/mlr-rules.md`: the agreed rules with on-page examples, the operating assumption, two or three sample FAQ drafts written to the rules, and the open items. Send it to the user to forward to MLR. Once MLR approves, the approved wording governs every piece.

### Phase 2: Draft the FAQs, then the articles (Months 1–2)
1. **FAQs first**, starting with the core product page, because assistants already read it for brand questions. Then the other product pages, then the articles.
2. Write to `references/writing-spec.md` and the approved rules. Every answer opens with the answer; every passage stands alone and carries a specific; product claims appear only in approved language.
3. **Written for the brand.** No section, title or line that argues against the product. Accuracy comes from staying within the label and the studies; material nulls go in substantiation lines for MLR.

**Checkpoint:** show the core product's FAQ drafts before drafting the rest, so the voice is agreed early.

### Phase 3: Substantiate and check
1. **Substantiate every statement** (`references/substantiation.md`): a substantiation line under each answer and section, a live link to PubMed, PMC or the DOI, and a check that every link opens the paper it claims to.
2. **Compliance pass** (`references/compliance-web.md`): read every line alone for its net impression. Anything not cleared gets a red review note; anything that blocks publication goes on the blocking list.

### Phase 4: Package (end of Month 2)
1. **The content package** (.docx) to `references/package-structure.md`, with the docx skill.
2. **The implementation guide** (.docx) for the client's web team to `references/implementation-guide.md`: what goes where, page structure, schema markup for every page, author and reviewer pages, the crawl and indexing checklist, and the working-session agenda.

Show the user both files before they go out. If the Google Drive connector is connected, offer to upload them to the client's project folder as Google Docs so the client and MLR can comment.

### Phase 5: Post-launch check (4–6 weeks after launch)
Re-run the baseline's prompts under the same conditions (`references/post-launch-check.md`), add the post-launch runs and a change tab to the workbook, and add the readout slides to the kickoff deck (`references/readout-deck.md`, built per `references/template-build.md`). Be honest about what moved and what didn't.

## Rules
- **The kickoff plan and the approved rules are the brief.** Don't add FAQs or articles the client didn't agree; flag new ideas instead.
- **Answer first.** The first sentence of every FAQ answer, article and section answers the question on its own.
- **Every statement cited.** If a fact has no source, flag it. Don't write around it.
- **Report endpoints; don't characterise them.** "Replication in laboratory research," not "antiviral activity."
- **Say the evidence tier in the sentence:** "in a placebo-controlled trial," "in laboratory research."
- **Written for the brand.** Never publish "the evidence is mixed," "what's still unknown" or a section on what the research doesn't show. Stay within the label and the studies; put material nulls in substantiation lines.
- **Never guarantee AI citations.** We make the brand's evidence findable, credible and quotable.
- **Log every AI run** in the post-launch check, with the model, date and conditions. Never answer a prompt yourself and log it as a run.
- Never invent an author, reviewer or credential.
- Use "videos," never "films." Deck headers stay on one line.

## Reference files

| File | Read it when |
|---|---|
| `references/mlr-rules.md` | Phase 1: the writing rules document for MLR |
| `references/writing-spec.md` | Phase 2: the FAQ and article format |
| `references/how-ai-cites.md` | Phase 2, for the reasoning behind the format |
| `references/substantiation.md` | Phase 3: substantiation lines, link sources, link checks |
| `references/compliance-web.md` | Phases 1–3: brand-website rules by regulatory class |
| `references/package-structure.md` | Phase 4: the content package |
| `references/implementation-guide.md` | Phase 4: the web team's guide, with schema templates |
| `references/post-launch-check.md` | Phase 5: the re-run and what to report |
| `references/readout-deck.md` | Phase 5: the readout slides |
| `references/template-build.md` | Phase 5: building slides in the LTB template |

## Revisions
Work from the content draft in your working folder. Change the draft first, then rebuild the .docx. If a change touches a claim, re-run the compliance pass for that piece.
