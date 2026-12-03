# The content package (.docx)

One Word document per client: `<Brand>_AI_Index_Content_Package_v<n>.docx`. It's the file MLR reviews and the web team publishes from. Build it with the docx skill if it's available; otherwise python-docx.

## Formatting
- Title page: "[Brand] AI Index: FAQs and Articles," the date, "DRAFT — subject to MLR review."
- **Consumer-facing text** (FAQ answers, article body) laid out as it will publish: headings as headings, the short-answer box as a shaded box, the evidence table as a table.
- **Substantiation lines** in smaller grey text, starting "Substantiation:".
- **Review notes** in red, starting "Review note:".
- **Every citation is a live hyperlink.** References sections render every entry as a link.
- Headings use Word heading styles, so the document has a navigable outline.

## Sections

1. **Read this first.** The operating assumption (website content treated as labeling and advertising) and the writing rules that follow from it, as bullets. Taken from `compliance-web.md`, adapted to the product's regulatory class.
2. **How to read this document.** Which text publishes, which is for review, what red notes mean.
3. **Why the accurate version is also the discoverable version.** One short paragraph for the client team.
4. **Product-page FAQs,** one heading per product: each question, bold answer, substantiation line, review note.
5. **Articles,** one heading per article:
   - target queries and proposed URL (italic, not published);
   - title, byline, reviewer and dates;
   - the short answer and the at-a-glance bullets;
   - the question sections, each with its substantiation line and notes;
   - the evidence table;
   - what the research doesn't show;
   - the bottom line, with the disclaimer;
   - related questions;
   - references (publish, live links).
6. **Open items.**
   - **Blocking before publication:** equivalence letters, missing sources, unsigned comparisons, legal questions. Each with an owner.
   - **Needs approval:** each claim pending MLR, with where it appears.
7. **Source check log** (appendix): every link, date checked, status.

## The implementation guide is a separate file
`<Brand>_AI_Index_Implementation_Guide.docx`, for the web team (see `implementation-guide.md`). Keeping it separate keeps MLR's document focused on the words.
