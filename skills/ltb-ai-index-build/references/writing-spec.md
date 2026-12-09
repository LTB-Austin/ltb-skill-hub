# Writing spec — built for how AI assistants read

This format comes from the research on how AI assistants retrieve and cite pages (summarized in `how-ai-cites.md`), not from any earlier LTB document. Each rule says which finding it rests on. Examples use Cold-EEZE facts as illustration only.

## How an assistant reads a page (why the format looks like this)
1. **It splits the question.** A prompt like "how do I get over a cold faster" is broken into sub-queries ("do zinc lozenges work," "how long does a cold last," "when to take zinc"). Pages are retrieved for those sub-queries, and ChatGPT's cited pages have titles noticeably closer to the prompt and its sub-queries than pages it retrieved but didn't cite.
2. **It reads passages, not pages.** Retrieval works on chunks of text. The chunk that gets cited has to make sense on its own.
3. **It prefers the top.** About 44% of ChatGPT citations come from the first 30% of a page, and retrieval experiments show earlier chunks are favored.
4. **It quotes the paragraph under a question heading.** In one study of ChatGPT citations, 78% of citations tied to a question came from a heading phrased as the question followed by the paragraph that answers it.
5. **It favors clear, definite, specific text.** Cited passages use definitional language ("X is Y") almost twice as often, have far more named entities (people, places, studies, products), and read more easily than passages that aren't cited. Text that's more predictable and plainly written is more likely to be cited. In controlled tests, pages with evidence, specifics and confident statements beat pages without them.
6. **It checks credibility signals.** For health questions, ChatGPT cites institutions three times out of four. The commercial health sites it does cite mostly carry a medical-review statement (about 71%), schema markup (about 87%) and in-depth content (about 68% over 1,500 words).

So every page is written as a set of self-contained, question-led, evidence-dense passages, with the best answer at the top and the credibility signals on show.

## Articles

### Anatomy (in this order)

| # | Element | Spec | Why |
|---|---|---|---|
| 1 | **Title (H1)** | The consumer's question, in their words, plus what the page delivers. ≤ 65 characters where possible. "Do Zinc Lozenges Work for Colds? What the Research Shows" | Title match to the prompt and sub-queries predicts citation |
| 2 | **URL** | Natural-language slug from the title: `/science/do-zinc-lozenges-work-for-colds` | Natural-language slugs were cited more often |
| 3 | **Byline block** | Author and credentials; "Medically reviewed by [name, credentials]"; published date; **last-updated date** | Credibility signals the cited commercial health sites carry; recency checks |
| 4 | **The short answer** | 50–80 words directly under the byline, in a labeled box ("The short answer"). Opens with a definite answer, names the key study and its number, states who and when it applies to (population, timing, dose) | The top of the page is cited most; it's the chunk built to be lifted |
| 5 | **At a glance** (optional) | 3–5 bullets of key facts, each a complete sentence with a number or a named source | Lists are easy to extract; each bullet stands alone |
| 6 | **Body sections** | 6–10 H2s, each a sub-question someone actually asks, in their words. 120–250 words per section | Question heading → answer paragraph is the most-cited pattern; sections match the sub-queries |
| 7 | **Evidence table** | "The key studies at a glance": study (author, year, journal) · design · who was studied · N · what was measured · result | Entity-dense, specific and easy to extract; reports endpoints exactly |
| 8 | **Using it as studied** | How the studied product was used: dose, timing, who was studied, as the label directs | Keeps every claim inside the evidence, and answers the how-to sub-queries |
| 9 | **The bottom line** | 2–4 sentences answering the title question. The product appears only through its approved claim, with its qualifier | Closes the loop; the product stays second |
| 10 | **Related questions** | 3–5 short Q&As under a descriptive H2 ("Common questions about zinc lozenges and colds"), each 40–80 words | Catches adjacent sub-queries; FAQ blocks with descriptive headings correlate with citation |
| 11 | **References** | Every source, live-linked (PMC, PubMed or DOI first) | Outbound links to primary sources; PMC is the single most-cited domain for health questions |

**Length:** 1,500–2,200 words. Cited health pages and high-influence pages run long, but only when the length is structure and evidence. Never pad.

### Every body section
1. **The H2 is the question**, phrased the way people ask it ("How long does a cold last?"), not a label ("Duration").
2. **The first one or two sentences answer it outright,** naming the subject ("Zinc lozenges…", not "They…") so the passage stands alone if lifted.
3. **A definition** the first time a term appears: "Free zinc ions are zinc in its charged form, released into saliva as a lozenge dissolves."
4. **At least one specific:** a number, a named study (author, year, journal, design, N), a dose or a timeframe.
5. **The evidence tier, in the sentence:** "in a placebo-controlled trial," "in laboratory research," "traditionally used."
6. **A list or a small table** when the content is a set of parallel items (symptoms, ingredients, steps). Prose for reasoning.
7. **No cross-references that break the passage** ("as mentioned above"). Repeat the key noun instead.

### Example section

> **How long does a cold usually last?**
> A common cold usually lasts about 7 to 10 days in adults. In the placebo group of a 1996 randomized trial published in the *Annals of Internal Medicine*, colds lasted a median of 7.6 days. Adults who started zinc gluconate lozenges within 24 hours of their first symptoms had colds lasting a median of 4.4 days.

Note what it does: the answer in sentence one, the subject named, a number, a named study with its design and journal, and the result in absolute terms.

## Product-page FAQs

| Element | Spec |
|---|---|
| **Section heading** | Descriptive, not "FAQ": "Questions about Cold-EEZE Zinc Lozenges" |
| **Each question** | An H3 in the consumer's words |
| **Answer length** | 40–80 words |
| **Sentence one** | A definite answer that stands alone and names the product or ingredient ("Yes. Cold-EEZE is…"; "No. Cold-EEZE is not intended to…") |
| **Sentence two** | The evidence: the study, its design, the number |
| **Sentence three** (optional) | The use direction or the condition (when to start, who it's for) |
| **Link** | "Read the research" to the relevant article |
| **Count per page** | As the agreed plan sets. Most pages carry 4–8; the hero product's page can run longer. Q&A blocks alone carry less weight in answers than in-depth pages do, so keep answers short and point to the articles for depth |

Every product page should cover, where the evidence allows: how it works; whether it's clinically studied and what was found; when and how to take it; who it's for and who it isn't; and what it's for, in the label's words (the clear answer to prevention-type questions).

## Sentence rules (both formats)

**Definite, not hedged, about what was found.** Controlled tests favor confident statements, and compliance needs precise scope. Both are met by being certain about the finding and exact about its scope:
- Write: "A 1996 trial of 100 adults found colds lasted a median of 4.4 days versus 7.6 on placebo."
- Not: "Some research may possibly suggest zinc could help."
- Keep the required regulatory qualifiers on product claims ("may help," "supports," the disclaimer). Precision is the hedge.

**Specific and entity-rich.** Name the study, journal, year, design, population, N and result. Name the ingredient and the product rather than using pronouns.

**Readable.** Aim for a grade 9–12 reading level: sentences under about 25 words, one idea per sentence, technical terms defined once. Cited passages read more easily than uncited ones.

**Numbers with bases.** "4.4 days versus 7.6 days," not "42% faster."

**Endpoints as measured.** "Immune-cell counts," "replication in laboratory research," "symptom scores." Never upgrade them.

**One source's fact per sentence** when facts come from different studies.

**No hype:** "proven," "miracle," "powerful," "breakthrough," "cure," "best."

**Publisher voice,** not brand voice. No "we believe," no exclamation marks.

**Written for the brand.** These pages exist to win customers. Never publish a section, title or line that argues against the product: no "what the research doesn't show," "the evidence is mixed," "what's still unknown." State what the studies found and the conditions they found it under. Material nulls go in the substantiation line, where MLR sees them.

**Follow the writing rules MLR pre-approved.** They override this spec where the two differ.

## Article types and title patterns
Different assistants lean toward different title patterns in vendor data: "What is X" in Google AI Overviews and Gemini, "X vs. Y" in ChatGPT, "How to" in AI Mode and Perplexity. Spread the article set across types so it reaches all of them:

| Type | Title pattern | Example |
|---|---|---|
| **The direct question** | "Does X work for Y? What the research shows" | Do Zinc Lozenges Work for Colds? What the Research Shows |
| **The explainer** | "What is X? / How does X work?" | What Is Ionic Zinc, and Why Does the Formula Matter? |
| **The comparison** | "X vs. Y: …" | Zinc Lozenges vs. Cold Medicine: What Each One Does |
| **The how-to** | "How to …" | How to Choose a Zinc Lozenge: What the Studies Looked At |
| **The safety question** | "Is X safe …?" | Is Cold-EEZE Safe to Take Every Day During a Cold? |
| **The myth check** | "Why is X …?" / "Is X …?" | Why Is Cold-EEZE Labeled Homeopathic? |

## Check every piece before handover
- Does the title match how people ask the question?
- Does the first sentence of the page, and of every section, answer its question alone?
- Does each section make sense if lifted out by itself?
- Does every section carry a specific (number, named study, definition)?
- Is the evidence tier named wherever a study is mentioned?
- Does every claim stay within the label and the studies (population, dose, timing)?
- Is anything on the page written against the product ("mixed evidence," "still unknown")? Remove it; material nulls go in the substantiation line for MLR.
- Are the byline, reviewer and last-updated date in place?
- Would any sentence, read alone, imply a claim the evidence doesn't support?
- Are the disclaimer and qualifiers in the visible text?
