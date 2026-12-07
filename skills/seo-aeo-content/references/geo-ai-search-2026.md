# GEO And AI Search: Evidence Reference

Use this reference when the task involves AI search visibility, GEO, LLMO, AIO, citation tracking, or a request to "optimize for ChatGPT, Perplexity, Gemini, Copilot". It records what the evidence supports, with dates and confidence, so this skill does not recycle laboratory tactics that fail on live engines.

Checked: December 7, 2026 against the linked official documentation, primary papers, and the named secondary review. This is a source review, not an independent replication. AI search behavior changes fast. Re-verify anything older than a quarter before relying on it.

## Vocabulary

- SEO: making a site eligible, findable, understandable, and trustworthy for search engines.
- AEO, answer engine optimization: making content usable as an answer, source, or recommendation in an interface that generates the response.
- GEO, generative engine optimization: the same goal, named for generative engines. Academic work and vendors treat it as a synonym for AEO.
- LLMO, AIO, GSO: other labels for the same work. Treat all of them as synonyms, never as separate disciplines.

Google states the position plainly in its own generative AI guide: from Google Search's perspective, optimizing for generative AI search is still SEO, and third-party "AEO" or "GEO" advice should be evaluated against official guidance. Use the vocabulary for routing and for matching what a client asks for, not as a reason to build three plans.

## The Pipeline You Are Optimizing

Every AI answer is produced in stages, and only part of that chain is on-page work:

1. Fan-out: the engine rewrites the question into several short web searches.
2. Retrieval: the engine's own index returns candidate pages. That index is not Google's.
3. Rerank and context: a shortlist is placed in the model's context, in some order.
4. Generation and citation: the model writes the answer and attaches citations to some of those pages.
5. Brand mention: the answer names brands, sometimes from memory instead of from a cited page.

A page that retrieval never returns cannot be cited, whatever its structure. Studies that hand documents directly to a model measure stages 3 to 5 only, so they cannot tell you whether a change gets a page found. Ask which stage a claim comes from before repeating it.

## Evidence Levels

Use these labels when you cite a finding:

- **A**: field trial or quasi-experiment with logs and a control group.
- **B**: live commercial engines, with repeated runs, paraphrases, or several dates.
- **C**: commercial system with URLs supplied by the researcher.
- **D**: reproducible pipeline with retrieval, reranking, and generation.
- **E**: fixed context, synthetic ranker, or LLM judge. Shows a mechanism, not a visibility gain.

Most published GEO tactics rest on level E. Use A and B for live visibility claims. Use C, D, and E to explain mechanisms within their tested setups, not to promise live gains.

## What Holds Up

### Being retrieved dominates

- Chen and Koudas 2026 (level B for the live-engine collection, preprint): 158,099 answers and 468,037 citations from ChatGPT, Gemini, and Perplexity over 90 days, in a consumer and a niche B2B market. In the ChatGPT replay, retrieval explained 32% of the within-website variation in 90-day citation counts, against 2.8% for measured page features. These are explanatory shares, not causal effects. The API-based study used small models and platform-authored commercial queries, not a random sample of user questions.
- Rank inside that search is steep: in replay, ChatGPT cited 43.8% of pages ranked first, 12.2% at ranks 6 to 10, 3.5% at ranks 11 to 20.
- Google's index is a weak proxy. In the same study, 97% of pages ChatGPT retrieved were outside Google's top 50 for the query. Elsewhere, 53% of AI Overview domains were outside the organic top 10, and URL overlap between Google organic, AI Overviews, and Gemini ranged from 0.11 to 0.18 Jaccard.
- Pages whose main text needed JavaScript received 10.6% fewer Gemini citations within the same site in that study. ChatGPT and Perplexity differences were not significant. This is an association, not a measured loss caused by JavaScript.

### Query-content match is the only consistently positive on-page lever

- Same study, within site: a one standard deviation increase in title match to the question went with 14.1% more citations, and the same increase for the best-matching paragraph with 15.5%. Both passed the study's robustness tests.
- Six positive findings out of seven across the wider base, at every evidence level, including live and Chinese-language engines.
- Paired fixed-context trials across six models (252,000 pairs, level E) found four factors deciding which of two injected documents was cited first: topic match, price, recency, and list position. Formatting was negligible in this setup. Production retrieval and multi-source competition were not tested.

### Brand mentions come from third-party pages and model memory

- In the 90-day study, 46% of brand mentions where the question did not name the brand had no cited page naming it: the model named it from memory.
- Third-party pages carry the weight for unknown brands: in the niche B2B market, a third-party page naming the vendor multiplied the odds of a ChatGPT brand mention by 39.7, and by 4.2 in the consumer market.
- Most citations go to sites the brand does not own: 75.0% third-party in the consumer market, 50.8% in niche B2B, against 11.1% and 2.6% for the client's own sites.
- Ranked "best-of" lists are the format to aim for: listicles were 35.7% of content citations in one vendor dataset, and nearly 90% of third-party brand mentions came from listicles, comparison pages, and review roundups (vendor data, level B at best).
- Recognition is not discovery: one preprint covering 112 startups and two models found products recognized 99.4% of the time when named, but surfaced in only 3.32% of unbranded discovery queries on ChatGPT. Single study, treat as a hypothesis.

### Recency and price matter for time-sensitive and commercial questions

- In the paired fixed-context trials, a current timestamp beat an old one and a visible price beat no price in every model tested. This does not establish the same effect in live retrieval.
- Live data is weaker: within site, page age moved citations by about -5.1% per standard deviation, and the number of prices on a page had no effect.
- ChatGPT added the current year to 23% of its searches in the Chen and Koudas study. Show dates when they are accurate and useful. Do not change dates without a substantive update.

### Structure concentrates credit, it does not buy admission

- Replaying frozen agent transcripts and changing only the rendering added 0.50 citations per answer to the target document in one post-retrieval study (level C). The effect on whether it was cited at all was inconclusive. One retriever and one generation model limit generalization.
- Chunks under 150 words fragment text and reduced citation probability by 23% in one study. Paragraphs of 150 to 300 words performed best in that study. This is study context, not a universal word-count target. There is no evidence that micro-chunking helps.
- Headings went with 7.7% more citations in one market and had no effect in another. Treat structural gains as small and conditional.

## What Does Not Hold Up

### FAQ blocks, schema, summary boxes, author boxes

- Across sites, pages carrying these were cited 7.5% to 20.9% more. Within the same site, the effects collapsed to FAQ -3.4%, schema -5.3%, summary +6.9%, and author -4.6%, none significant. Popular sites use these elements and popular sites get cited.
- An Ahrefs matched difference-in-differences study compared 1,885 pages that added JSON-LD with 4,000 control pages. It found no positive uplift on AI Mode or ChatGPT and a small, unexplained relative decline on AI Overviews. Assignment was not randomized and both groups were already declining, so do not infer that schema caused the decline.
- Google states that structured data is not required for generative AI search and that there is no special schema to add. Keep schema for rich results and clarity, never as an AI-citation tactic.

### Rewrite recipes: "add statistics", "add quotations", "sound more authoritative"

- The original GEO paper reported large gains from these rewrites in a fixed context of five documents.
- C-SEO Bench (NeurIPS Datasets and Benchmarks 2025) retested common rewrite methods across six domains: 3 of 54 method-domain cases were significantly positive, and none in question answering. The authors conclude that most conversational SEO methods are ineffective or harmful, that traditional SEO work is more effective, and that gains shrink as more actors adopt the same method.
- In e-commerce, 10 of 15 common heuristics were neutral or negative.
- In the live-web ranking test (LIVE-GEO, October 2026), product URLs were supplied to the engines, so this is level C for ranking, not a test of earning organic retrieval. "Statistics Addition" won the top position for 5.0% to 11.3% of brands against 66.3% to 76.3% for CORE. The numerical-faithfulness verifier flagged all 80 Statistics Addition descriptions. The verifier agreed with reference labels in 90.7% of benchmark cases, so treat its flags as evidence to review, not infallible proof.
- When run through a full retrieval pipeline, body-only rewrites cut top-20 retrieval by about 9% and final citation by 6%.

### `llms.txt` and markdown copies of pages

- 28% of 137,210 monitored domains publish an `llms.txt`, and 97% of those files received zero requests in May 2026. AI retrieval bots made 1.1% of the few requests that happened. Coding agents such as Claude Code fetched the file more than any retrieval bot (Ahrefs server-log study, June 2026). The customer sample skews technical and SEO-aware, so treat the adoption figure as an upper bound for that sample.
- A randomized controlled test on 381 pages across six sites found no statistically significant change in AI bot traffic when markdown was served instead of HTML. The median page gained about one bot visit over 20 days, and the study did not measure citations (Profound, February 2026).
- Google states that Search ignores `llms.txt` and does not need markdown versions to appear in generative AI features.
- These files remain useful for coding agents and documentation. They are not citation levers, and saying otherwise is a promise the evidence does not support.

### Stuffing, hidden instructions, and inauthentic mentions

- Keyword stuffing does not transfer from classic SEO and is filtered by retrieval stacks.
- Hidden instructions still work in controlled tests and are being closed with detection and defenses.
- Google lists seeking inauthentic mentions as a myth: ranking systems and spam systems both apply to generative features.

## What This Means For A Content Plan

- Prefer one strong page per distinct intent. Let the title and opening answer match the main question clearly without forcing question wording. Keep natural follow-up questions on the same page unless their intent differs.
- Write for retrieval, then for credit: renderable HTML, crawlable links, plain text in the main content.
- Use complete, readable paragraphs and headings that mirror real questions. Do not turn the observed paragraph-length ranges into quotas, and avoid artificial micro-chunks.
- For commercial questions, show prices, dates, versions, and constraints explicitly.
- Budget distribution to third-party surfaces, comparison pages, and listicles. On-site work alone caps the ceiling.
- Keep schema, FAQ blocks, and author boxes where they serve readers and rich results, and stop counting them as AI tactics.
- Refuse the non-tactics above when a client or a brief asks for them, and say what the evidence is.

## Measurement Protocol

AI visibility is noisy enough that single runs mislead:

- Start with 7 to 8 runs per prompt and engine when feasible, then add runs until the estimate is precise enough for the decision. This starting point came from a small Swiss-German query set with at most ten repeats; it is not a universal sample-size rule.
- Day-to-day source-set overlap averaged 0.34 to 0.42 Jaccard in one four-engine Swiss-German study over 45 to 46 days. Do not generalize those exact values to every market.
- Repeat overlap in the Chen and Koudas collections decays fast: 63% to 67% inside a test window, but 14% for ChatGPT and 29% for Gemini ten weeks later.
- Report each engine separately. ChatGPT, Gemini, Perplexity, and AI Overviews cite different pages. One older audit found only 26% of domains shared between Bing Chat and Perplexity for the same queries.
- Split branded from unbranded prompts. In the reviewed vendor datasets, branded prompts name the brand in 94% to 100% of first runs, unbranded prompts in 12% to 52%. Branded prompts hide the discovery problem.
- Report "brand named in the answer" and "client page cited" as two metrics.
- Report over multiple days, usually two to four weeks for comparisons. Treat a single-day result as a snapshot.
- To claim an effect, compare changed pages or prompts with unchanged controls. Only two studies in the current base measure traffic, and neither establishes a causal traffic effect.

## Sources

### Official Documentation

- Google Search Central, [Optimizing your website for generative AI features on Google Search](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide), checked December 2026: SEO fundamentals, `llms.txt`, chunking, structured data, Search Console reporting, and agentic guidance.
- Google Search Central, [Generative AI performance report](https://support.google.com/webmasters/answer/16984139) and [AI features eligibility setting](https://support.google.com/webmasters/answer/16908024), checked December 2026.
- Google Search Central, [Control how your content is used for generative AI](https://developers.google.com/search/docs/fundamentals/gen-ai-controls): training, Search grounding, non-Search grounding, and available controls.

### Primary Papers And Studies

- Chen and Koudas, [What Drives AI Citations?](https://arxiv.org/abs/2610.15033), October 2026, preprint.
- Puerto et al., [C-SEO Bench: Does Conversational SEO Work?](https://arxiv.org/abs/2506.11097), NeurIPS Datasets and Benchmarks 2025.
- Kong et al., [Do GEO Gains Survive the Live Web? LIVE-GEO](https://arxiv.org/abs/2611.01126), October 2026, preprint.
- Grossman et al., [How Generative AI Disrupts Search](https://arxiv.org/abs/2604.27790), SIGIR 2026: source overlap and crawler-access associations.
- Schulte et al., [Don't Measure Once](https://arxiv.org/abs/2604.07585), 2026: repeated measurement and source volatility.
- Vishwakarma et al., [What Gets Cited](https://arxiv.org/abs/2605.25517), SIGIR 2026: fixed-context paired citation trials.
- Selvam and Ghosh, [CITECHOICE](https://arxiv.org/abs/2609.15164), 2026: post-retrieval presentation replay.
- Yu et al., [Structural Feature Engineering for GEO](https://arxiv.org/abs/2603.29979), 2026: laboratory structure and chunk-length findings.
- Sharma, [The Discovery Gap](https://arxiv.org/abs/2601.00912), January 2026, preprint: 112 startups and two models.
- Ahrefs, [We Analyzed 137K Sites: 97% of llms.txt Files Never Get Read](https://ahrefs.com/blog/llmstxt-study/), June 2026.
- Ahrefs, [We Tracked 1,885 Pages Adding Schema](https://ahrefs.com/blog/schema-ai-citations/), May 2026.
- Profound, [Markdown versus HTML controlled experiment](https://www.tryprofound.com/blog/does-markdown-increase-ai-bot-traffic), February 2026: 381 pages, bot traffic rather than citations.
- Dries Buytaert, [Markdown, llms.txt and AI crawlers](https://dri.es/markdown-llms-txt-and-ai-crawlers), March 2026: one site's logs and a separate hosting-fleet sample.
- Checkly, [The current state of content negotiation for AI agents](https://www.checklyhq.com/blog/state-of-ai-agent-content-negotation/), February 2026: seven specifically tested tool versions.

### Secondary Review

- Martinez, [Optimizing Visibility in Generative Engines: A Critical Survey of GEO, 2023-2026](https://arxiv.org/html/2607.14035), July 2026.
- Waniwani, [What makes AI engines cite a page: a review of 68 studies](https://www.waniwani.ai/research/what-makes-ai-engines-cite-a-page), November 2026. Vendor review used for its evidence levels, vote counts, and source map.

Vendor studies are self-interested and several key studies are preprints. Use them for direction, and prefer controlled designs plus official documentation when they disagree. A fetched file is not proof that its content was read, cited, or acted on.
