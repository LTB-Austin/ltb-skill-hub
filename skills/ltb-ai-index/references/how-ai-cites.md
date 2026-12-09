# How AI assistants choose what to cite — and how sure we are

This field moves fast, and much of what's written about it is vendor marketing. Every point below is marked by how strong the evidence is. Say the same in client work: what's measured, what's best practice, what's a bet. Re-check this file against current sources when it's more than six months old (last reviewed December 2026).

**Confidence key:** **Measured** (a study with real or simulated engines) · **Vendor data** (large datasets from tool vendors; directionally useful, not peer reviewed) · **Official** (the platform says so) · **Best practice** (recommended, not proven) · **Myth** (tested, no effect)

## 1. How the assistants find pages
- **They split the question into sub-queries** and retrieve pages for each. In Ahrefs' study of 1.4M ChatGPT prompts, cited pages' titles were closer in meaning to the prompt (0.60 vs 0.48 similarity) and to its sub-queries (0.66) than pages retrieved but not cited. Natural-language URL slugs were cited more (89.8% vs 81.1%). *(Vendor data)*
- **ChatGPT search draws heavily on Bing's index; Google's AI features use Google's index** ("indexed and eligible to be shown in Google Search with a snippet"); **Perplexity also runs its own crawler.** *(Official for Google; reported for the others)*
- **They cite few sources, and they differ.** Across 55,936 queries, LLM search engines cited about 4.3 URLs per answer versus about 10 results on a search page, and over a third of the domains they cited never appeared in traditional results. Per prompt, ChatGPT cited about 7 sources, Google about 12 and Perplexity about 16. *(Measured: Zhang et al. 2025; Kai et al. 2026)* More citations per answer means more room for a brand page; test every assistant.
- **Overlap with Google rankings is partial.** About 37% of AI Overview citations rank in Google's organic top 10, and about 37% don't rank in the top 100. *(Vendor data: Ahrefs)*

## 2. Which part of a page gets cited
- **The top.** 44% of ChatGPT citations came from the first 30% of the page, 31% from the middle and 25% from the last third. *(Measured: Indig, about 18,000 citations)* Retrieval experiments also favor earlier chunks. *(Measured: Ma et al. 2025)*
- **The paragraph under a question heading.** 78% of question-linked citations came from a heading phrased as a question plus the paragraph after it. *(Measured: Indig)*
- **Passages, not pages.** Retrieval works on chunks, so a cited passage has to stand alone. *(Measured: Ma et al. modeled citation at the chunk level)*

## 3. What the cited text looks like
| Feature | Finding | Confidence |
|---|---|---|
| **Definitional language** ("X is Y," "refers to") | In 36% of cited passages vs 20% of others | Measured (Indig) |
| **Named entities** (people, studies, products, places) | About 21% of words in cited text vs 5–8% in typical English | Measured (Indig) |
| **Readability** | Cited text read at about grade 16 vs 19 for lower performers: clearer, not dumbed down | Measured (Indig) |
| **Predictable, plainly written text** (lower perplexity) | A one-standard-deviation drop raised the chance of citation from about 47% to 56% | Measured (Ma et al., Google AI Overviews) |
| **Statistics, quotations, citations to sources** | Raised a source's visibility in generated answers by up to about 40%, most for lower-ranked sources. Keyword stuffing didn't help | Measured (GEO paper, Aggarwal et al., KDD 2024; simulated engine) |
| **Evidence, specifics, confident statements** | Each strongly raised the odds of being cited first in controlled two-page tests across six models | Measured (Vishwakarma et al., SIGIR 2026; simulated) |
| **Numbers, definitions, comparisons, how-to steps** | Pages with these shaped answers more than pages without | Measured, correlational (Kai et al. 2026) |
| **Length plus structure** | The most influential pages averaged about 1,900 words and about 10 headings; length helped only with structure and evidence | Measured, correlational (Kai et al.) |
| **Pure Q&A format** | Slightly less influence on answers than other formats (−6%) | Measured, correlational (Kai et al.) |
| **FAQ sections with descriptive headings; last-updated dates; author bios; outbound links; 7–15 H2s** | Correlated with citation | Vendor data (HubSpot, Wix/Peec), no effect sizes |
| **Title pattern by assistant** | "What is X" in AI Overviews and Gemini; "X vs. Y" in ChatGPT; "How to" in AI Mode and Perplexity | Vendor data |
| **Recency** | A recent timestamp was a strong gatekeeper in controlled tests; for health, 36% of ChatGPT's cited pages dated from 2024–26 | Measured (Vishwakarma; Jacques et al.) |

## 4. Health questions specifically
- **Institutions dominate.** In 615 sources ChatGPT cited for 100 consumer health questions, 76% were institutional: medical institutions 31%, government 19%, encyclopedias 11%. Commercial health platforms were 12%. *(Measured: Jacques et al. 2026)*
- **The commercial sites that do get cited look like this:** 71% had a medical-review statement, 87% had schema markup, and 68% ran over 1,500 words. Across all cited sources, 48% were over 1,500 words, but only 7% named an author with credentials and only 39% listed references. *(Measured: Jacques et al.)* A brand page with a named credentialed reviewer and a real reference list stands out.
- **The primary research itself is the most-cited health domain.** PMC (pmc.ncbi.nlm.nih.gov) was the single most-cited domain in 825,000 health citations, ahead of YouTube and Reddit. *(Vendor data: LLM Pulse, 2026)* The assistants go to the studies. A brand page earns its place by being the clearest synthesis of the studies, linked to them.
- **The assistants differ.** ChatGPT leans hardest on government and institutional sources and barely cites video. Google's AI Overviews and AI Mode cite Reddit and YouTube 4–5 times more and are far more volatile from week to week. *(Vendor data: LLM Pulse, BrightEdge)*

## 5. What doesn't work, or isn't proven
- **Schema as a citation switch.** Google says no special markup is needed for AI features *(Official)*; an Ahrefs matched test of 1,885 pages found no citation lift from adding JSON-LD *(Vendor data)*. We provide it because it helps machines read the page and the SOW includes it, not as a lever.
- **llms.txt.** Google ignores it *(Official)*; no relationship to ChatGPT citations across about 300,000 domains *(Vendor data)*. Not recommended.
- **Mass-produced pages for every query variant.** Google warns against scaled content *(Official)*. Up to 20 strong pieces, not 200 thin ones.
- **Named author credentials as a proven lift.** Recommended, consistent with what cited health pages show, but no study isolates the effect yet *(Best practice)*. Never invent a byline.

## 6. Beyond the page (context, not a recommendation)
- **Everyday health questions are answered from neutral sources.** Assistants favor sources with nothing to sell for general questions, which is why brand sites are rarely cited there and why the AI Index focuses on the answers that name the brand. Present this to clients as education, not as work they should take on.
- **YouTube** is the second most-cited health domain overall and is cited much more by Google's AI *(Vendor data)*, and **mentions of a brand elsewhere** correlate with AI Overview visibility *(Vendor data: Ahrefs)*. Both sit outside the AI Index. Raise them only if the client asks.

## What we tell clients
1. We make the brand's evidence findable, credible and quotable. No one can guarantee a citation.
2. Results take time: pages must be crawled and indexed, and each assistant refreshes differently.
3. We measure before and after, under logged conditions, so the client sees what changed.

## Sources
- Google Search Central, "Optimizing your website for generative AI features on Google Search."
- Aggarwal et al., "GEO: Generative Engine Optimization," KDD 2024 (arXiv 2311.09735).
- Vishwakarma, Kumar, Jamidar, "What Gets Cited: Competitive GEO in AI Answer Engines," SIGIR 2026 (arXiv 2605.25517).
- Kai, He, Yao, "From Citation Selection to Citation Absorption," 2026 (arXiv 2604.25707).
- Zhang et al., "Source Coverage and Citation Bias in LLM-based vs. Traditional Search Engines," 2025 (arXiv 2512.09483).
- Ma et al., "When Content is Goliath and Algorithm is David," 2025 (arXiv 2509.14436).
- Jacques et al., "Authority Signals in AI Cited Health Sources," 2026 (arXiv 2601.17109).
- Indig, "The science of how AI pays attention," Search Engine Journal, Feb 2026.
- Ahrefs, "Why ChatGPT cites one page over another (1.4M prompts)," 2026.
- LLM Pulse, "What sources does AI trust for health questions? 825,000 citations," 2026.
- BrightEdge, "Healthcare AI citations: ChatGPT vs Google," Jan 2026.
- HubSpot, "On-page content formats answer engines favor," 2026.
- CXL, "Generative engine optimization: what the research says works," Nov 2026.
