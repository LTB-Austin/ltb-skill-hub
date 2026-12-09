# Cited-source audit — why those pages, and what we'd do better

Take the 10–15 pages the baseline shows the assistants citing most for the category and ingredient prompts, plus the top 3–5 competitors' own sites. Read each with Claude in Chrome or web fetch. Public pages only.

## For each page, capture

| Field | What to look for |
|---|---|
| URL, owner, type | Competitor, health publisher, government/academic, retailer, forum |
| Which prompts cited it | From the run log |
| Answer position | Does the page answer the question in its first sentence or paragraph? |
| Structure | Question-phrased headings? Short self-contained sections? Lists or tables? |
| Evidence | Does it name studies, give numbers, link to primary sources? How many? |
| Authorship | Named author? Credentials? "Medically reviewed by"? Bio page? |
| Dates | Published and updated dates visible? |
| Schema | View the page source and note the JSON-LD types (FAQPage, Article, MedicalWebPage, Person, Organization) |
| What it says about the brand or its ingredient | Anything we'd want to correct or go deeper on |
| Weakness | What it leaves out, gets vague about, or gets wrong that our evidence can answer better |

## Competitor sites, additionally
- Do they have FAQ blocks on product pages? Articles or a science hub? How are they cited?
- Any brand claiming strong AI visibility (in press or case studies)? Reverse-engineer what they did.
- What claims do they make on those pages? (Report what they say; never call it false.)

## What to write up
1. **The pattern:** what the cited pages have in common (three to five points).
2. **The gaps:** questions the cited pages answer vaguely or not at all, where the brand's evidence is specific. These are the strongest content opportunities.
3. **Errors to correct:** wrong or outdated statements about the brand or its ingredients that a well-sourced brand page could correct.
4. **Page recommendations** that carry into the proposals, and later into the implementation guide (`ltb-ai-index-build`).

This feeds the Sources and Gaps slides of the kickoff deck and can be a tab in the baseline workbook.
