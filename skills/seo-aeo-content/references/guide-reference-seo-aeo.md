# SEO and AEO Reference Guide

Use this guide for deeper SEO/AEO reasoning and operational playbooks. Reusable output formats live in `templates.md`. Dated findings, evidence levels, failed tactics, and the AI-search measurement protocol live in `geo-ai-search-2026.md`.

The first version drew on six private research transcripts covering SEO, content strategy, AEO, authority, distribution, and measurement. Those transcripts are not distributed in this repository. Do not present them as independently checkable evidence. Use the linked public sources and new observations to verify claims.

## 1. Scope And Mental Model

SEO makes content eligible, findable, understandable, useful, and trustworthy for search engines. AEO and GEO name the related goal of making a brand or page usable as an answer, source, or recommendation in an AI interface. Do not build separate strategies for each label.

Keep three outcomes separate:

- retrieval: an engine finds and returns the page;
- citation: the answer visibly cites the page;
- mention: the answer names the brand, with or without citing the brand's site.

SEO fundamentals remain the foundation for Google's AI features. Other answer engines can retrieve different sources and cite different pages. Report each engine separately.

Search intent is what the user is trying to accomplish:

- informational: understand, learn, or solve a problem;
- commercial: compare and evaluate options;
- transactional: buy, book, subscribe, or download;
- navigational: reach a known brand, page, or account;
- local: find a nearby or location-specific solution.

A page can serve mixed intent. Answer the primary problem first, then help the user take the next step.

## 2. The Unified Strategy

### Technical Eligibility

Important pages need to work, return indexable content, and remain accessible to the intended crawlers. Check rendering, status codes, canonicals, robots rules, metadata, mobile usability, internal links, and structured data when used.

Technical work creates eligibility, not guaranteed rankings or citations. For crawl files, AI crawler policy, markdown delivery, and redesign preservation, use the `ai-visibility-stack` skill when installed.

### Content

Build each page around a real audience, business role, and primary intent. Start with the useful answer, then add context, examples, proof, comparisons, limitations, and follow-up questions where needed.

Match the depth to the decision. Do not dilute a page with tangential sections or inflate it to reach a word count.

### Trust And Authority

Trust comes from accurate content, identifiable authorship where expected, real experience, sources, reviews, case studies, customer proof, relevant backlinks, and credible third-party mentions.

Backlinks remain useful, but relevance and editorial quality matter more than raw quantity. Avoid link networks, mass purchased links, and over-optimized anchors.

### Distribution

Distribution belongs in the content plan. Potential surfaces include:

- the brand's own site, documentation, and help center;
- videos, podcasts, newsletters, and expert profiles;
- specialist media and partner resources;
- genuine reviews and customer stories;
- relevant comparison pages and directories;
- communities where real participation is welcome.

Choose channels because the audience uses them, not because every channel is mandatory.

### Measurement

Track rankings, clicks, conversions, citations, mentions, competitor presence, and third-party sources separately. AI answers vary by prompt, engine, language, location, account, and time. Use samples and trends rather than treating one answer as a stable ranking.

## 3. Research And Architecture

### Start With The Business Role

Give every page a role:

- acquisition: reach people who do not know the brand;
- conversion: help a prospect choose or act;
- retention: help an existing customer succeed;
- proof: demonstrate experience or results;
- brand protection: keep branded results accurate and useful;
- support: answer specific product, integration, or workflow questions.

A page without a role often becomes interchangeable content.

### Separate Brand And Non-Brand Demand

Non-brand SEO helps people discover a solution before they know the brand. Brand SEO helps people who already know it find accurate pricing, reviews, comparisons, support, contact details, and other decision information.

Do not force both onto every page. A non-brand guide should not become a sales page. A branded comparison can focus more directly on proof and objections.

### Select Priority Topics

Start with a manageable set of topics that have direct business value:

- clear intent and connection to the offer;
- realistic competitive feasibility;
- an opportunity to add experience, evidence, or a better explanation;
- observed search or answer-engine demand;
- competitors or third-party sources already visible.

Prioritize existing important pages with correctable gaps before creating new content.

### Turn Topics Into Questions

For each topic, collect:

- the main question and natural follow-up questions;
- objections, comparisons, and decision criteria;
- use cases, constraints, and common mistakes;
- alternatives and post-purchase or support questions.

Useful sources include Search Console, search results, related questions, sales calls, support tickets, customer reviews, community discussions, video comments, paid-search data, and observed answer-engine results. Label observations with their date, engine, language, and market.

### Build Clusters Without Page Farms

A cluster connects pages around a problem, category, or customer journey. It can include a core guide, a commercial page, a comparison, integration documentation, proof, and support content.

Prefer one strong page per distinct intent. Keep close question variants and natural follow-up questions on that page. Create another page only when the user task, evidence, or expected format changes materially. Do not create near-identical pages for keyword variants.

Use descriptive internal links to help readers continue their journey and crawlers discover related pages. Connect guides, offers, case studies, comparisons, and documentation where the relationship is real. Avoid orphan pages.

### Use Documentation And Support Content

Documentation can answer specific questions about features, integrations, compatibility, limits, and workflows. Keep it public when appropriate, crawlable, current, and linked to relevant product pages and case studies. Add questions observed in sales and support rather than inventing a FAQ.

## 4. Page Structure And Editorial Quality

### Page Structure

Adapt the structure to the intent:

1. Use a clear title that matches the main task without forcing question wording.
2. Provide a direct, self-contained answer near the top when the page addresses a question.
3. Develop the necessary context, steps, comparisons, examples, and limitations.
4. Add proof, sources, authorship, dates, and update notes when they help trust.
5. Include only real follow-up questions that add new information.
6. Align the CTA with the user's readiness.
7. Add relevant internal links and a maintenance plan.

A direct answer should be concise, accurate, and usable alone. No fixed word count fits every question. One short paragraph may be enough; complex decisions need more.

Use descriptive headings tied to real questions or decisions. Avoid vague marketing headings that hide the section's content. An FAQ is optional and must not repeat the page or serve as a keyword container.

### People-First Content

Ask why the page exists. Good reasons include helping a user decide, explaining a subject, sharing tested experience, documenting proof, or answering a neglected question.

Avoid publishing only to fill a calendar, copy competitors, target a keyword list, or manipulate an AI system. Google's scaled-content and spam policies still apply to AI-assisted production.

### Experience And Trust

E-E-A-T means experience, expertise, authoritativeness, and trustworthiness. It is a quality framework, not a tag or a single ranking factor to add.

Translate it into concrete evidence:

- relevant author or organization identity;
- real tests, screenshots, data, or methodology;
- sources and meaningful limitations;
- dates and substantive updates;
- clear separation of facts, opinions, and recommendations;
- extra care for sensitive or high-impact topics.

### Information Gain

Add something the user cannot get from a generic rewrite:

- internal or customer data that can be published;
- direct experience and observed mistakes;
- real comparisons and decision criteria;
- examples, screenshots, and benchmarks;
- a method that another practitioner can reproduce;
- an argued position, including cases where the solution is not a fit.

### AI Assistance

AI can help list angles, collect questions, challenge an outline, compare a draft with the intent, and find vague claims. It must not invent sources, experience, comparisons, figures, or customer proof.

Review the result against real user needs and primary sources. Use the `copy-angle` skill when installed to choose the opening based on audience awareness, and `prose` for the wording. Technical optimization cannot rescue an unsupported claim.

## 5. Structured Data

Structured data helps eligible search features understand visible content. Depending on current eligibility, it can describe articles, products, organizations, people, local businesses, breadcrumbs, videos, events, recipes, software, and other supported types.

It does not guarantee rankings, rich results, AI citations, or recommendations. There is no special schema required for Google's AI features.

When used:

- mark up only visible, accurate, current content;
- choose the most specific supported type;
- follow current eligibility and quality guidelines;
- validate implementation with the appropriate testing tools;
- keep structured data consistent with the rendered page;
- never mark up fake reviews or misleading claims.

Clear content, intent match, proof, links, and crawl access remain higher priorities than adding schema for its own sake.

## 6. Authority And Distribution

### Third-Party Presence

Useful third-party evidence includes relevant backlinks, unlinked brand mentions, detailed reviews, media citations, case studies, comparisons, expert contributions, and partner resources. Do not treat correlation between mentions and AI visibility as proof of causation.

A citation strategy can include:

- the brand's site as the official product and policy source;
- video for demonstrations and visual explanations;
- media for independent reporting and expert commentary;
- reviews for customer experience;
- comparisons for commercial evaluation;
- documentation for functional questions;
- expert profiles for reusable ideas and field experience.

### Communities

Participate only with a real identity, transparent affiliation, and a useful answer. Do not use fake accounts, hidden promotion, self-upvotes, repetitive comments, or manufactured consensus. Community participation is not a placement channel to exploit.

### Multimodal Content

Use video when demonstration adds something text cannot provide or observed results already show relevant videos. A useful video can have a descriptive title, a direct opening, chapters, a transcript, and a linked page with a text summary.

Reuse expert material across articles, newsletters, talks, and videos only when each version fits its audience. Do not create every format by default.

## 7. Measurement And Experimentation

### Classic SEO Indicators

Track Search Console impressions and clicks, organic conversions, important landing pages, brand and non-brand demand, indexing coverage, relevant technical errors, and business results. Treat average position and raw traffic as context, not the sole objectives.

### AI Answer Indicators

Track these separately:

- whether the brand is mentioned;
- whether a page owned by the brand is cited;
- which competitors and third-party pages are cited;
- how the answer frames the brand;
- referral traffic and conversions when measurable;
- subsequent branded search or self-reported discovery where available.

Do not infer a citation, traffic gain, or revenue effect from visibility alone.

### Experimental Method

1. Define a stable prompt set and record engine, language, location, date, and branded versus unbranded status.
2. Measure a baseline over several runs and days.
3. Change selected pages or prompts while retaining comparable controls.
4. Repeat measurements over a period suited to the sales and content cycle.
5. Report averages, variance, and missing observations per engine.
6. Claim an effect only when the comparison supports one.

Use the repetition counts and evidence cautions in `geo-ai-search-2026.md`. Reverify that protocol when it becomes older than a quarter.

## 8. Playbooks

### Create Or Rewrite A Page

1. Define the audience, business role, intent, journey stage, desired action, and cost of leaving the need unanswered.
2. Inspect current search results and answer surfaces. Record recurring formats, cited sources, competitors, and gaps without inventing observations.
3. Build a brief with the angle, audience knowledge, proof, sources, structure, CTA, internal links, and review date.
4. Write the direct answer, then add the depth and limitations the decision requires.
5. Add original value through examples, tests, data, methods, comparisons, or experience.
6. Publish with crawl access and internal links. Distribute through channels that fit the audience.
7. Measure search and answer outcomes separately. Update when intent, facts, or evidence changes.

### Thirty-Day Audit

Adapt the counts and pace to the site. Do not turn them into quotas.

- Week 1: verify measurement and indexing, identify technical blockers, list important pages and business-critical queries, and separate brand from non-brand demand.
- Week 2: map intents and questions, inspect current search and answer surfaces, identify competitors and recurring third-party sources, and prioritize a small set of opportunities.
- Week 3: improve existing pages first, correct intent and structure, add proof and internal links, and create pages only for material gaps.
- Week 4: establish a repeatable measurement sample, identify relevant mention or distribution opportunities, and schedule the next review.

For crawl files and machine-readable infrastructure, use `ai-visibility-stack` rather than duplicating that audit here.

### Protect Brand SEO

Monitor accurate branded demand such as reviews, pricing, alternatives, comparisons, problems, contact, support, and login. Track common misspellings as queries when they matter, but do not create thin pages solely for misspellings.

Create or improve pages only when users need them: pricing, transparent comparisons, case studies, support, contact, security, or compliance. Keep claims current and correct misleading third-party information through appropriate outreach rather than manipulation.

### B2B SaaS

Prioritize use cases, comparisons, alternatives, integrations, documentation, case studies, and relevant third-party evaluations. Common questions cover fit, integrations, alternatives, constraints, and choosing between named options.

Attribution can be indirect. A post-conversion "How did you hear about us?" field can include search, AI tools, social platforms, recommendations, media, and other sources. Treat self-reported answers as one signal, not proof.

### E-Commerce

Prioritize accurate product data, price, availability, reviews, images, useful category pages, buying guides, comparisons, and post-purchase support. Use product structured data and feeds when supported and relevant. Keep visible content and machine-readable data consistent.

### Local

Keep business identity, address or service area, phone, hours, reviews, photos, and relevant profiles current. Create local pages only when they contain distinct, useful information. Use local structured data when supported and relevant, and answer real local needs.

## 9. Common Failure Modes

- Declaring SEO dead instead of checking retrieval and changing search behavior.
- Producing more pages instead of improving usefulness and proof.
- Treating schema, FAQ blocks, `llms.txt`, or markdown as guaranteed AI-citation tactics.
- Adding statistics, quotations, or claims without authentic sources.
- Creating a page for every keyword variant and producing near-duplicates.
- Measuring one prompt once, then reporting it as stable visibility.
- Combining branded and unbranded prompts and hiding weak discovery.
- Optimizing for a machine while making the page worse for a person.
- Buying irrelevant links or manufacturing community mentions.
- Ignoring existing pages that already have impressions, authority, or business value.

## 10. Review Checklists

### Before Creating A Page

- Business objective, audience, and primary intent are explicit.
- Current search and answer observations are dated, or their absence is stated.
- The page adds proof, experience, data, or a better explanation.
- Natural follow-up questions belong on this page rather than forcing another URL.
- The CTA, internal links, distribution, measurement, and review date are defined.

### Before Publishing

- The opening answers the actual need without a generic introduction.
- Headings and sections match the user's decisions.
- Facts, quotations, sources, comparisons, and experience are verified.
- The page adds original value and states important limitations.
- Indexing, canonical, internal links, mobile use, and structured data are checked where relevant.
- No keyword stuffing, invented FAQ, or unsupported AI-generated claim remains.

### Monthly Review

- Inspect search performance and priority page changes.
- Review branded and unbranded demand separately.
- Update time-sensitive facts and add real questions from sales or support.
- Repeat the defined AI prompt sample and record variance.
- Review cited competitors and third-party sources.
- Choose the next content, distribution, or authority action from observed evidence.

## 11. Sources

Use primary documentation for current search behavior and official requirements. The dated AI-search studies and their limitations are listed in `geo-ai-search-2026.md`.

### Google Search Central

- [AI features and your website](https://developers.google.com/search/docs/appearance/ai-features)
- [Top ways to ensure your content performs well in Google's AI experiences on Search](https://developers.google.com/search/blog/2025/05/succeeding-in-ai-search)
- [Guidance on using generative AI content](https://developers.google.com/search/docs/fundamentals/using-gen-ai-content)
- [Creating helpful, reliable, people-first content](https://developers.google.com/search/docs/fundamentals/creating-helpful-content)
- [SEO Starter Guide](https://developers.google.com/search/docs/fundamentals/seo-starter-guide)
- [Technical requirements](https://developers.google.com/search/docs/essentials/technical)
- [Structured data introduction](https://developers.google.com/search/docs/appearance/structured-data/intro-structured-data)
- [Structured data guidelines](https://developers.google.com/search/docs/appearance/structured-data/sd-policies)
- [Robots meta tags](https://developers.google.com/search/docs/crawling-indexing/robots-meta-tag)
- [Optimizing your website for generative AI features](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide)
- [AI Overviews and AI Mode in Search](https://search.google/pdf/google-about-AI-overviews-AI-Mode.pdf)

### Additional Context

These sources provide observations and correlations, not universal causal rules:

- [Semrush AI Overviews study](https://www.semrush.com/blog/semrush-ai-overviews-study/)
- [Ahrefs AI Overview brand visibility factors](https://ahrefs.com/blog/ai-overview-brand-correlation/)
- [Ahrefs guidance on ranking in AI Overviews](https://ahrefs.com/blog/how-to-rank-in-ai-overviews/)
- [Pew Research Center on clicks when an AI summary appears](https://www.pewresearch.org/short-reads/2025/07/22/google-users-are-less-likely-to-click-on-links-when-an-ai-summary-appears-in-the-results/)
- [Amsive on AI Overviews and click-through rates](https://www.amsive.com/insights/seo/google-ai-overviews-new-research-reveals-how-to-navigate-click-drop-off/)
