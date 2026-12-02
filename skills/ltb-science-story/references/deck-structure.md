# Deck structure — mapped to the template

Template: **LTB Template — Science Story & Claim Clusters** (https://claude.ai/artifact/Qm7HgGxbT7os4Lz8jD2cqY), built from the Designs for Health Complete Commensal Probiotic™ V4 deck. Slide ids are in brackets. Any DFH content still on the template is a placeholder and never carries over.

Headlines stay on one line. Every slide gets speaker notes. The deck leads with the market and the ideas; the science sits behind each idea as its support.

## Stage 1 — Three concepts for testing

| # | Screen | Template slide | Content |
|---|---|---|---|
| 1 | Title | `s01-title` | Product · "Science Story™" · prepared for · month and year |
| 2 | The challenge | `s02-the-challenge` | The brand's problem, in its commercial terms, and what the campaign has to do |
| 3 | What a Science Story is | `s03-what-is-a-science-story` | A big idea, earned by the science; why we test three |
| 4 | What we heard | `s04-feedback-confirmation` | The client's feedback (on Science Intelligence, or on their brief and claims), and how it shaped the concepts |
| 5 | **The landscape** (new) | Duplicate `s05` as `s04b-the-landscape` | Open table, one column per brand (client first, then competitors). Rows: lead claim · campaigns in market · the idea they run on · creative world · tone |
| 5b | **Campaigns that worked** (new) | Duplicate `s05` as `s04c-campaigns-that-worked` | Open table, one row per campaign: brand and campaign · the problem it solved · the idea and device · the principle we took · the concept it informed. Names and links only, no copied ads |
| 6 | **The open lane** (new) | Duplicate `s02` as `s04d-the-open-lane` | The category codes we'll break, then the open lane sentence in bold |
| 7 | Three concepts at a glance | `s05-the-three-concepts-at-a-glance` | One column per concept. Rows: campaign line · who it's for · what they're thinking · the idea · device · creative world · the one takeaway · the science that earns it |
| 8 | Concept A divider | `s06-concept-a-divider` | Concept A pill · campaign line · "For [the person]" |
| 9 | **Concept A: the idea** (new) | Duplicate `s09` as `s07-concept-a-the-idea` | The idea in one sentence (large) · the device · the world (look, sound, tone, mood words) · the category codes it breaks |
| 10 | Concept A Science Story | `s09-concept-a-science-story` | Science Story wordmark and Concept A pill · story headline (one line) · story paragraphs · bold sign-off · footnotes and disclaimer |
| 11 | **Concept A in the world** (new) | Duplicate `s05` as `s08-concept-a-in-the-world` | Open table, one column per execution: 15-second ad · social or out-of-home · Amazon or PDP frame. A row underneath for the mechanism picture |
| 12 | Concept A claims behind the story | `s10-concept-a-claims-behind-the-story` | Table: line · support (claim ID and source) · type (hero / supporting / positioning, with tier or status) · what keeps it safe |
| 13–20 | Concepts B and C | `s11`, `s14`, `s15`, `s16`, `s19`, `s20`, plus new `s12-concept-b-the-idea`, `s13-concept-b-in-the-world`, `s17-concept-c-the-idea`, `s18-concept-c-in-the-world` | Same as A |
| 21 | **The bridge slide** (new) | Duplicate `s10` as `s20b-how-the-science-shows-up` | "From Science Intelligence to Science Story," or "From your science to Science Story" for science on file. One row per concept: concept · direction (ID and name) · claims used · how the science sits (device / proof moment / reframe) · tier or status, and risk. One line under: the directions not used, and why |
| 22 | The test | `s21-the-test` | The design from `message-testing.md` |
| 23 | Language calls | `s22-language-calls` | One entry per call: the line, the risk, our recommendation, the fallback. Up to six; group the smaller ones |
| 24 | Next steps | `s23-next-steps` | Settle the language calls → field the test → results → choose the winner → the Science Story playbook |
| 25 | End card | `s24-end-card` | As in the template |
| Ref | Reference section | `s25`–`s45` | Divider · claim index · claims set aside · substantiation · references (published studies, then client sources) · competitor and campaign sources (URL and read date). Duplicate or drop slides to fit |

All new slides are duplicates of existing layouts under new ids. Tables stay open (no tiles). Keep the slide order above in `deck.json`.

## Stage 2 — The playbook

Use the same template, with the closest layouts:

| Screen | Layout |
|---|---|
| Title | `s01-title` |
| The idea, in one line | `s06` divider style |
| What testing told us | `s21` layout (step columns) for the results, or the at-a-glance table for scores by concept |
| The creative world | `s07` idea layout (duplicated from `s09`) |
| Headline family | `s05` table layout |
| Science Story (long), and the short version | `s09` story layout, twice |
| Reasons to believe, ranked | `s10` claims table |
| The campaign in the world | `s05` table layout |
| Language bank | `s05` table layout (keep · avoid · why) |
| Guardrails and next steps | `s22`, `s23` |
| Reference | `s25`–`s45` as needed |
