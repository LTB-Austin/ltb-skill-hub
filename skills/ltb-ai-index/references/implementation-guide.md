# Implementation guide — for the client's web team

The web team builds the pages; this guide tells them exactly how. Write it for a developer and a content manager who weren't in any of our meetings. Plain steps, checklists and copy-paste markup.

## Sections

### 1. What's being published, and where
A table: piece · type (FAQ or article) · page or proposed URL · status (approved / pending MLR). Articles get clean, descriptive URLs (`/science/can-you-shorten-a-cold-zinc`).

### 2. Page structure
- **FAQs** sit on the product page in a visible FAQ section. Accordions are fine **only if the answer text is in the page HTML on load** (not fetched on click, not rendered only by JavaScript). Each question is a heading; each answer follows directly.
- **Articles:** one H1 (the title, exactly as approved); the byline block; "The short answer" box directly under it, as real text (not an image); a short table of contents with anchor links; one H2 per question section; the evidence table as an HTML `<table>`; the related-questions block; references at the end as a list of live links.
- **URLs:** natural-language slugs taken from the title (`/science/do-zinc-lozenges-work-for-colds`). Don't change a URL after launch without a redirect.
- **Dates:** show both published and last-updated dates on the page, and keep them in step with the schema.
- **Byline block** on every article: author name and credentials, reviewer name and credentials, linked to bio pages; published and last-reviewed dates, visible.
- **Disclaimers and qualifiers** in the visible text, never behind a tooltip or expander.
- **Internal links:** each article links to the relevant product page; each product FAQ links to its article for "read the research." Product pages don't copy claim language into articles.
- Keep the copy exactly as approved. Any edit for space goes back through MLR.

### 3. Author and reviewer pages
A bio page per author and reviewer: name, credentials, role, relationship to the brand (disclosed), and links to their professional profiles. Plus an **editorial standards page**: how the content is researched, reviewed, cited and updated. Link it from every article.

### 4. Schema markup (JSON-LD)
Provide the filled-in markup for every page. Tell the web team plainly: this helps machines read the page; it isn't a guarantee of AI citation, and Google says no special markup is required for its AI features. **The text in the markup must match the visible text exactly,** disclaimer included.

**Product page FAQs:**
```json
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "Is Cold-EEZE clinically studied?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Yes. Cold-EEZE's zinc gluconate glycine formula was tested in a placebo-controlled trial published in the Annals of Internal Medicine in 1996, and it is clinically studied to shorten the duration of the common cold from 7 days to 4.* *When taken at the first sign of a cold and used as directed."
      }
    }
  ]
}
```

**Articles:**
```json
{
  "@context": "https://schema.org",
  "@type": "Article",
  "headline": "Can You Actually Shorten a Cold? What the Research Says About Zinc",
  "datePublished": "2027-02-01",
  "dateModified": "2027-02-01",
  "author": {
    "@type": "Person",
    "name": "[Author name]",
    "jobTitle": "[Credential / role]",
    "url": "https://www.example.com/about/[author]"
  },
  "publisher": { "@type": "Organization", "name": "[Brand]", "url": "https://www.example.com" },
  "mainEntityOfPage": {
    "@type": "WebPage",
    "@id": "https://www.example.com/science/can-you-shorten-a-cold-zinc",
    "reviewedBy": { "@type": "Person", "name": "[Reviewer name]", "jobTitle": "[Credential]" },
    "lastReviewed": "2027-02-01"
  },
  "citation": [
    {
      "@type": "ScholarlyArticle",
      "name": "Zinc gluconate lozenges for treating the common cold",
      "url": "https://pubmed.ncbi.nlm.nih.gov/8678384/"
    }
  ]
}
```
Validate every block with Google's Rich Results Test and the Schema.org validator before launch.

### 5. Crawling and indexing checklist
- [ ] Pages are public, return 200, and aren't blocked by robots.txt or `noindex`.
- [ ] No `nosnippet` or restrictive `max-snippet` on the content (Google requires snippet eligibility for AI features).
- [ ] robots.txt allows the search and AI crawlers the brand wants to be cited by: Googlebot, Bingbot, OAI-SearchBot and ChatGPT-User (ChatGPT search), PerplexityBot, Claude-SearchBot and Claude-User. Training crawlers (such as GPTBot, Google-Extended, ClaudeBot) are a separate business decision for the client; say so and let them choose.
- [ ] Content renders in the HTML without JavaScript (view source shows the text).
- [ ] The new URLs are in the XML sitemap with accurate `lastmod` dates.
- [ ] Submitted in Google Search Console and Bing Webmaster Tools (ChatGPT search draws heavily on Bing). IndexNow enabled if the CMS supports it.
- [ ] Pages load fast and work on mobile.
- [ ] Search Console's generative AI reports are set up to watch the pages.
- llms.txt: optional. Current evidence shows no effect; don't spend time on it.

### 6. Keeping it current
Review every page at least yearly, and whenever a new study, a label change or an MLR change lands. Update the last-reviewed date only when the content was actually reviewed.

### 7. The working session (agenda, 60 minutes)
1. What we're publishing and why (10 min)
2. Page structure and placement, walked through on their CMS (15 min)
3. Schema, author pages and the crawl checklist (20 min)
4. Open items and who owns them (10 min)
5. Launch date and the post-launch citation check (5 min)
