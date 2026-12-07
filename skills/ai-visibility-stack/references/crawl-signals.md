# Crawl Signals

Use this reference for `sitemap.xml`, `robots.txt`, AI crawler policy, `Content-Signal`, and Google Search Console handoff.

## Objective

Crawl hygiene is the highest-value layer in this skill, because a page an engine never retrieves can never be cited. Keep both layers healthy:

- search-engine crawl and indexing signals
- access policy for AI training, retrieval, and agents

## Rendering Comes First

Check which important content, links, and controls are present in the initial served HTML and after rendering. Prefer critical content in the served HTML when practical, especially for clients that do not execute JavaScript. In a within-site study of 158,099 AI answers, pages whose main text needed JavaScript received 10.6% fewer Gemini citations. Treat this as an observed association in one study, not a universal loss. Verify:

- the main text and important links available in the served HTML;
- any important content or action available only after rendering or interaction;
- canonical, `hreflang`, and metadata matching the rendered page;
- the final public URL returning `200` without authentication or cookies.

## Portable Retrieval Checks

Test representative page types from an unauthenticated session. Use GET rather than relying only on HEAD, which some hosts handle differently:

```sh
tmp_dir="$(mktemp -d)"
url="https://example.com/page"
curl -sS -L -D "$tmp_dir/headers.txt" -o "$tmp_dir/page.html" "$url"
curl -sS -L -o /dev/null -w 'final_url=%{url_effective}\nstatus=%{http_code}\ncontent_type=%{content_type}\n' "$url"
curl -sS -L https://example.com/robots.txt
```

Inspect the saved headers and HTML for redirects, `X-Robots-Tag`, canonical, meta robots, main content, and important links. Follow the sitemap URL declared in `robots.txt` rather than assuming `/sitemap.xml`. Parse the sitemap with a repo-native XML parser and test a sample of listed URLs. A `200` response alone does not prove indexability, canonicalization, or useful content.

## `sitemap.xml`

The sitemap should list important canonical pages and omit junk.

Include:

- homepage
- primary service or product pages
- about, contact, pricing, and policy pages when indexable
- blog posts, guides, case studies, and other real content assets

Exclude:

- `404` pages
- thank-you pages
- filtered duplicates
- soft duplicates
- `noindex` pages

## Sitemap Metadata

- Include only canonical public URLs that should be discovered.
- Use `lastmod` only when it reflects a real substantive modification date.
- Do not invent default `priority` or `changefreq` values. Keep site-specific values only when the operator has a documented reason for them.
- Do not use sitemap metadata to compensate for duplicate, non-canonical, or stale pages.

## `robots.txt`

`robots.txt` should:

- allow crawling for public pages unless the user wants stricter rules
- point to the sitemap URL
- avoid accidental blocking of key pages, assets, or mirror files

Do not treat `robots.txt` as hard access control, and do not tell the user it is one. Compliance is voluntary, and audits find cited pages that disallowed the crawler citing them. It is a declared policy, not enforcement.

Common crawler names worth checking for:

- `Googlebot`: search indexing, which also grounds Google's AI features
- `Google-Extended`: training and grounding control for certain non-Search Google generative AI products; not a Search ranking or inclusion signal
- `GPTBot`: OpenAI training
- `OAI-SearchBot`: ChatGPT search retrieval
- `ChatGPT-User`: user-triggered fetch during a conversation
- `ClaudeBot`: Anthropic training
- `Claude-SearchBot`, `Claude-User`: retrieval and user-triggered fetch
- `PerplexityBot`, `Perplexity-User`: retrieval and user-triggered fetch

Verify current token names, purposes, and official documentation before changing a policy. Record the verification date and do not infer behavior from a token name alone.

One observational study found that sites blocking `Google-Extended` were less likely to be retrieved by AI Overviews. It also found no Gemini citations for 21 large blocking publishers in its sample. These are associations, not proof that blocking caused the loss.

Google's current documentation says `Google-Extended` does not affect Search ranking or inclusion. To opt out of Search generative AI features, use the separate Search Console control. Explain this distinction, the user's policy goal, and the remaining uncertainty instead of promising that blocking is free or inherently costly.

## Content Signals

`Content-Signal` is a Cloudflare-led convention introduced in 2025, carried inside `robots.txt`, that states preferences per use case instead of per bot. It is not a universally adopted standard:

```text
User-Agent: *
Content-Signal: search=yes, ai-input=yes, ai-train=no
Allow: /
```

- `search`: indexing for search results
- `ai-input`: use as input for real-time AI answers
- `ai-train`: use for model training

Adoption and enforcement remain limited and can change. Propose it when a site wants to separate search visibility from training and answer use. Explain that it declares a preference, honored only by crawlers that choose to, and keep it consistent with any per-bot `Disallow` rules rather than mixing contradictory signals. Verify current support before relying on it.

## Google Search Console

Treat Search Console as a user or operator handoff step.

The agent should:

- explain the property type to use
- identify what DNS verification requires
- tell the user where to submit the sitemap
- mention the eligibility setting for generative AI features, since a site must be included in AI features in Search Console to be eligible for display there
- point to the Generative AI performance report to see how content performs in those features
- explain what data to inspect after collection starts

The agent should not imply it can complete account, DNS, or ownership verification on its own.

## Reading The Data

Once data exists, guide the user toward:

- high impressions and low clicks
- terms ranking just off page one
- pages with weak CTR relative to impression volume
- generative AI impressions and clicks, reported separately from classic search

Translate this into concrete next actions: stronger titles, clearer descriptions, better page structure, richer supporting content, or stronger internal linking.

## Validation Checklist

- important content availability is checked in served HTML and after rendering, with limitations recorded
- key final URLs return `200` to an unauthenticated GET
- redirects, response content types, `X-Robots-Tag`, canonicals, and meta robots are inspected
- sitemap lists canonical public URLs only
- `lastmod` is accurate where used, with no invented `priority` or `changefreq` defaults
- sitemap and robots agree on crawlable surfaces
- sitemap URL is discoverable from `robots.txt`
- mirror URLs are not blocked accidentally
- `Content-Signal` values, when used, match the stated policy per use case
- any selective AI-crawler policy is explicit, internally consistent, and its cost explained
- Search Console steps cover verification, sitemap submission, AI features eligibility, and generative AI reporting
- manual Search Console steps are clearly separated from repo changes

## Sources To Reverify

Check these primary sources when crawler behavior or provider controls matter:

- [Google generative AI optimization guide](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide)
- [Google generative AI controls](https://developers.google.com/search/docs/fundamentals/gen-ai-controls) and [Google-Extended](https://developers.google.com/crawling/docs/google-extended)
- [OpenAI crawlers](https://developers.openai.com/api/docs/bots)
- [Anthropic crawlers](https://support.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler)
- [Perplexity crawlers](https://docs.perplexity.ai/docs/resources/perplexity-crawlers)
- [Content Signals](https://contentsignals.org/) and the [Cloudflare policy announcement](https://blog.cloudflare.com/content-signals-policy/)
- [Chen and Koudas, What Drives AI Citations?](https://arxiv.org/abs/2610.15033) for the JavaScript association
- [Grossman et al., How Generative AI Disrupts Search](https://arxiv.org/abs/2604.27790) for the crawler-access associations

These sources were reviewed on December 7, 2026. Provider behavior and Search Console controls remain volatile.
