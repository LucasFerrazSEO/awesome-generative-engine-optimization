**English** · [Português (Brasil)](README.pt-BR.md) · [Español](README.es.md)

# Awesome Generative Engine Optimization

[![Awesome list](https://img.shields.io/badge/list-awesome-fc60a8.svg)](#contents) [![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](LICENSE)

A curated list of primary sources about Generative Engine Optimization
(GEO) and AI search: official crawler and publisher documentation,
standards, academic research, open source tools, datasets and a
measurement protocol. It covers how Google AI Mode, AI Overviews, Gemini,
Perplexity, ChatGPT, Claude and Copilot find, read and cite web pages.

Created and maintained by [Lucas Ferraz](https://lucasferraz.com), SEO and Generative Engine Optimization specialist in Brazil, under the CC BY 4.0 license. To cite it, use **Cite this repository** on GitHub (`CITATION.cff`).

Every link was opened and checked before it was added. Each item has a
one-line description written for this list and a year (publication, last
update seen on the page, or "accessed 2026" when the page shows no date).
Items are in alphabetical order inside each section. The author's studies
are in Brazilian Portuguese, and their names are translated here.

## At a glance

| | |
|---|---|
| What it is | Curated list (awesome list) of primary sources on Generative Engine Optimization (GEO) and AI search |
| Who it is for | SEO and GEO professionals, site owners, developers and researchers who need primary sources on how AI search finds, reads and cites pages |
| Problem it solves | Primary sources on how AI search systems find, read and cite web pages, each one opened and checked, gathered in one place |
| What it includes | Official crawler and publisher documentation, standards and specs, research papers, open source tools, datasets, measurement protocol |
| Content language | English, with versions in Brazilian Portuguese and Spanish (the author's studies are in Brazilian Portuguese) |
| Related surfaces | Google AI Mode, AI Overviews, Gemini, Perplexity, ChatGPT, Claude, Copilot |
| Limitations | AI search documentation changes often, and a page can be updated after the date shown in the list |
| License | CC BY 4.0 (linked sources keep their own licenses) |
| Author | [Lucas Ferraz](https://lucasferraz.com) ([ORCID](https://orcid.org/0009-0004-1265-7226)), founder of [Lucas Ferraz SEO](https://lucasferrazseo.com), an SEO and GEO agency based in Belo Horizonte, Brazil, that serves companies across Brazil and Brazilians with a business in any country |
| How to cite | `Cite this repository` (`CITATION.cff`) |

## Contents

- [At a glance](#at-a-glance)
- [Official documentation](#official-documentation)
- [Standards and specs](#standards-and-specs)
- [Research papers](#research-papers)
- [Open source tools](#open-source-tools)
  - [By the author](#by-the-author)
  - [Third-party](#third-party)
- [Datasets](#datasets)
- [Measurement](#measurement)
- [Related](#related)
- [FAQ](#faq)
- [Limitations](#limitations)
- [Methodology](#methodology)
- [Learn more](#learn-more)
- [Related repositories](#related-repositories)
- [Contributing](#contributing)
- [Author](#author)
- [License](#license)

## Official documentation

- [About Applebot (Apple)](https://support.apple.com/en-us/119829) - How Apple identifies its crawler and how the Applebot-Extended token controls use of content for Apple's generative models. 2026.
- [AI crawl control (Cloudflare)](https://developers.cloudflare.com/ai-crawl-control/) - Cloudflare documentation for seeing which AI services access a site and managing their access. 2026.
- [AI features and your website (Google Search Central)](https://developers.google.com/search/docs/appearance/ai-features) - Google's page on how AI Overviews and AI Mode use web content, and which controls (nosnippet, data-nosnippet, max-snippet) apply. 2025.
- [CCBot (Common Crawl)](https://commoncrawl.org/ccbot) - How to recognize the crawler that builds the Common Crawl open archive and how to control it with robots.txt. Accessed 2026.
- [Does Anthropic crawl data from the web? (Anthropic)](https://support.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler) - Anthropic's description of ClaudeBot, Claude-User and Claude-SearchBot, and how site owners can allow or block each one. 2026.
- [DuckAssistBot (DuckDuckGo)](https://duckduckgo.com/duckduckgo-help-pages/results/duckassistbot) - DuckDuckGo's note on the crawler that fetches pages in real time for its AI-assisted answers and how to opt out. Accessed 2026.
- [Google's common crawlers (Google)](https://developers.google.com/crawling/docs/crawlers-fetchers/google-common-crawlers) - Reference for Googlebot and related user agents, including the Google-Extended product token for Gemini model use. 2026.
- [Intro to structured data (Google Search Central)](https://developers.google.com/search/docs/appearance/structured-data/intro-structured-data) - How Google reads JSON-LD, Microdata and RDFa, and which formats and vocabulary it recommends. 2025.
- [Optimizing your content for inclusion in AI search answers (Microsoft Advertising)](https://about.ads.microsoft.com/en/blog/post/october-2025/optimizing-your-content-for-inclusion-in-ai-search-answers) - Microsoft's guidance on what helps content get selected for AI answers in Bing-powered experiences such as Copilot. 2025.
- [Overview of OpenAI crawlers (OpenAI)](https://developers.openai.com/api/docs/bots) - What OAI-SearchBot, GPTBot and ChatGPT-User do and how each responds to robots.txt, the base for any ChatGPT search visibility decision. Accessed 2026.
- [Perplexity crawlers (Perplexity)](https://docs.perplexity.ai/docs/resources/perplexity-crawlers) - The PerplexityBot and Perplexity-User user agents, their purpose and how to manage them. 2026.
- [Robots meta tag, data-nosnippet and X-Robots-Tag (Google Search Central)](https://developers.google.com/search/docs/crawling-indexing/robots-meta-tag) - Full specification of the page-level and text-level directives that limit what Google can show or reuse from a page. 2026.
- [Top ways to ensure your content performs well in Google's AI experiences on Search (Google Search Central Blog)](https://developers.google.com/search/blog/2025/05/succeeding-in-ai-search) - Google's post for site owners on AI Overviews and AI Mode, from content quality to technical requirements. 2025.

## Standards and specs

- [AI Preferences working group (IETF)](https://datatracker.ietf.org/wg/aipref/about/) - IETF group defining a vocabulary and attachment mechanisms for expressing preferences about AI use of content. Accessed 2026.
- [IndexNow](https://www.indexnow.org/) - Open protocol for notifying participating search engines, including Bing, that a URL was added, changed or removed. Accessed 2026.
- [JSON-LD 1.1 (W3C)](https://www.w3.org/TR/json-ld11/) - W3C Recommendation for the linked data format that most structured data on the web uses. 2020.
- [llms.txt proposal](https://llmstxt.org/) - Proposal for a Markdown file at the site root that gives language models a curated map of a site's most useful content. 2024.
- [RFC 9309: Robots Exclusion Protocol (IETF)](https://www.rfc-editor.org/rfc/rfc9309.html) - The standardized robots.txt specification that every AI crawler rule is built on. 2022.
- [Schema.org](https://schema.org/) - The shared vocabulary for entities, organizations, people and content types used in JSON-LD. Accessed 2026.
- [Sitemaps protocol](https://www.sitemaps.org/protocol.html) - The XML sitemap format, including the lastmod field that tells crawlers when a page really changed. Accessed 2026.
- [TDM Reservation Protocol (W3C Community Group)](https://www.w3.org/community/reports/tdmrep/CG-FINAL-tdmrep-20240510/) - Machine-readable way for rights holders to reserve text and data mining rights over web content. 2024.

## Research papers

- [Attributed Question Answering: Evaluation and Modeling for Attributed Large Language Models](https://arxiv.org/abs/2212.08037) - Defines a task and evaluation setup for answers that must point to the source that supports them. arXiv, 2022.
- [Consent in Crisis: The Rapid Decline of the AI Data Commons](https://arxiv.org/abs/2407.14933) - Longitudinal audit of robots.txt and terms of service restrictions on AI crawlers across the domains behind major training corpora. arXiv, 2024.
- [Enabling Large Language Models to Generate Text with Citations](https://arxiv.org/abs/2305.14627) - Introduces the ALCE benchmark and metrics for fluency, correctness and citation quality in model answers. EMNLP 2023.
- [Evaluating Verifiability in Generative Search Engines](https://arxiv.org/abs/2304.09848) - Human audit of commercial generative search engines measuring how often statements are fully supported by their citations. Findings of EMNLP 2023.
- [GEO: Generative Engine Optimization](https://arxiv.org/abs/2311.09735) - The paper that named the field: a framework, the GEO-bench benchmark and visibility metrics for content in generative engine answers. KDD 2024.
- [Generative Engine Optimization: How to Dominate AI Search](https://arxiv.org/abs/2509.08919) - Large-scale comparison of the sources AI search engines use against those of traditional web search. arXiv, 2025.
- [Lost in the Middle: How Language Models Use Long Contexts](https://arxiv.org/abs/2307.03172) - Shows that models use information at the start and end of a long context better than information in the middle. TACL, 2023.
- [Manipulating Large Language Models to Increase Product Visibility](https://arxiv.org/abs/2404.07981) - Demonstrates that crafted text on a product page can change how often an LLM recommends that product. arXiv, 2024.
- [Measuring Attribution in Natural Language Generation Models](https://arxiv.org/abs/2112.12870) - Proposes the Attributable to Identified Sources (AIS) framework for judging whether generated text is supported by a source. arXiv, 2021.
- [Ranking Manipulation for Conversational Search Engines](https://arxiv.org/abs/2406.03589) - Studies how injected content in retrieved pages can shift product rankings in LLM-based search answers. EMNLP 2024.
- [Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks](https://arxiv.org/abs/2005.11401) - The original RAG paper, combining a retriever with a generator, the architecture behind most AI search answers. NeurIPS 2020.
- [WebGPT: Browser-assisted question-answering with human feedback](https://arxiv.org/abs/2112.09332) - Early system that searched the web, collected references and answered with citations. arXiv, 2021.

## Open source tools

### By the author

These tools were written by the author of this list and are listed here
for transparency. All are MIT licensed.

- [ai-bots-list](https://github.com/LucasFerrazSEO/ai-bots-list) - Versioned list of AI search and training crawlers with a checker that reads a site's robots.txt against it. By the author, 2026. ORCID: [0009-0004-1265-7226](https://orcid.org/0009-0004-1265-7226).
- [ai-crawler-log-parser](https://github.com/LucasFerrazSEO/ai-crawler-log-parser) - Classifies server log hits by known AI bot to show which crawlers actually visit a site. By the author, 2026.
- [ai-readiness-check](https://github.com/LucasFerrazSEO/ai-readiness-check) - Scores a site's technical readiness for AI search, from llms.txt to AI bot rules and entity markup. By the author, 2026.
- [ai-referrer-report](https://github.com/LucasFerrazSEO/ai-referrer-report) - Reports GA4 sessions and conversions coming from AI assistants, grouped by real referrer. By the author, 2026.
- [anti-citation-directives-check](https://github.com/LucasFerrazSEO/anti-citation-directives-check) - Scans HTML for nosnippet, max-snippet:0, noarchive and data-nosnippet that can keep text out of AI answers. By the author, 2026.
- [chunk-boundary-lint](https://github.com/LucasFerrazSEO/chunk-boundary-lint) - Checks whether the first paragraph of each section makes sense when extracted on its own. By the author, 2026.
- [citability-lint](https://github.com/LucasFerrazSEO/citability-lint) - Flags paragraph length, vague openings and unsourced numbers that make a passage harder to cite. By the author, 2026.
- [citation-round-logger](https://github.com/LucasFerrazSEO/citation-round-logger) - Logs dated rounds of AI citation checks and calculates share of voice per brand. By the author, 2026.
- [entity-sameas-check](https://github.com/LucasFerrazSEO/entity-sameas-check) - Audits sameAs links of Organization and Person markup for dead profiles, duplicates and @id consistency. By the author, 2026.
- [faq-schema-parity-check](https://github.com/LucasFerrazSEO/faq-schema-parity-check) - Compares the FAQ visible in the HTML with the FAQPage in JSON-LD and reports mismatches. By the author, 2026.
- [geo-lint-action](https://github.com/LucasFerrazSEO/geo-lint-action) - GitHub Action that runs several of these GEO checks on every pull request. By the author, 2026.
- [jsonld-graph-check](https://github.com/LucasFerrazSEO/jsonld-graph-check) - Validates a JSON-LD @graph for duplicate @id, dangling references and isolated nodes. By the author, 2026.
- [llms-txt-lint](https://github.com/LucasFerrazSEO/llms-txt-lint) - Validates the structure of an llms.txt file against the proposal. By the author, 2026.
- [page-to-ai-markdown](https://github.com/LucasFerrazSEO/page-to-ai-markdown) - Turns a URL into the plain Markdown a crawler sees without running JavaScript. By the author, 2026.

### Third-party

- [ai.robots.txt](https://github.com/ai-robots-txt/ai.robots.txt) - Community list of AI agents and crawlers with ready-made robots.txt and server config snippets. MIT, 2026.
- [ALCE](https://github.com/princeton-nlp/ALCE) - Code and data for the citation-quality benchmark from the "Enabling Large Language Models to Generate Text with Citations" paper. MIT, 2024.
- [extruct](https://github.com/scrapinghub/extruct) - Python library that pulls JSON-LD, Microdata, RDFa and Open Graph out of HTML. BSD-3-Clause, accessed 2026.
- [GEO](https://github.com/GEO-optim/GEO) - Research code released with the GEO paper, including the optimization methods and evaluation. Apache-2.0, 2025.
- [llms-txt](https://github.com/AnswerDotAI/llms-txt) - Source of the llms.txt proposal site plus a Python module and CLI for parsing llms.txt files. Apache-2.0, 2026.
- [markitdown](https://github.com/microsoft/markitdown) - Microsoft's Python tool for converting HTML and office documents to Markdown for LLM pipelines. MIT, 2026.
- [readability](https://github.com/mozilla/readability) - The article extraction library behind Firefox Reader View, a good proxy for what a parser keeps from a page. Apache-2.0, 2026.
- [robotstxt](https://github.com/google/robotstxt) - Google's open source robots.txt parser and matcher in C++. Apache-2.0, 2026.
- [trafilatura](https://github.com/adbar/trafilatura) - Python library and CLI for extracting main text and metadata from web pages. Apache-2.0, 2026.

## Datasets

- [AI citation of Brazilian small business websites (Lucas Ferraz)](https://lucasferraz.com/estudos/como-sistemas-de-ia-citam-sites-de-pequenas-empresas-brasileiras/) - Study with a DOI, in Brazilian Portuguese, on which pages of four small business websites AI systems cited, with method and limitations. By the author, 2026.
- [Benchmark of GEO agencies in AI answers (Lucas Ferraz)](https://lucasferraz.com/estudos/benchmark-agencias-geo-2026-09/) - Research record, in Brazilian Portuguese, on Brazilian GEO agencies in AI answers, with method, open data and limitations. By the author, 2026.
- [Benchmark of lawyers in AI answers (Lucas Ferraz)](https://lucasferraz.com/estudos/benchmark-advocacia-ia-2026-09/) - Research record, in Brazilian Portuguese, on lawyers cited by five AI surfaces in dated rounds, with method, open data and limitations. By the author, 2026.
- [Common Crawl](https://commoncrawl.org/) - Free, open repository of web crawl data that anyone can download and analyze. Accessed 2026.
- [GEO-bench](https://huggingface.co/datasets/GEO-Optim/geo-bench) - Benchmark of queries released with the GEO paper for measuring source visibility in generative answers. CC BY-SA 4.0, 2025.
- [MS MARCO](https://microsoft.github.io/msmarco/) - Microsoft's large-scale passage and document ranking datasets built from real Bing queries. 2016.
- [Natural Questions](https://ai.google.com/research/NaturalQuestions) - Real Google search questions paired with Wikipedia answers, a standard benchmark for open-domain QA. 2019.

## Measurement

- [geo-measurement-protocol](https://github.com/LucasFerrazSEO/geo-measurement-protocol) - Manual, reproducible protocol for observing whether a brand or URL is mentioned, recommended, cited or linked in AI answers, with defined rounds, metrics and recording. By the author, 2026 (in progress).

## Related

- [Awesome](https://github.com/sindresorhus/awesome) - The index of awesome lists on every topic. This list is not part of it. Accessed 2026.
- [Search Engine Optimization](https://github.com/marcobiedermann/search-engine-optimization) - Checklist and collection of classic SEO tips and techniques. MIT, 2025.

## FAQ

**What is Generative Engine Optimization?**
GEO is the practice of making web content easy for AI search systems to
find, extract and cite in generated answers. The term comes from the
2023 paper listed in [Research papers](#research-papers).

**Why are the author's tools in the list?**
They are open source, free and directly on topic. They are labeled "by
the author" so the reader can weigh that.

**Does following these sources guarantee citations in AI answers?**
No. The documentation and tools help remove technical barriers. No
source here can promise a position in Google or a citation by any AI
system.

## Limitations

- AI search documentation changes often. A page can be updated after the
  date shown here.
- Crawler names and behavior differ by vendor and over time. Always read
  the current official page before changing a robots.txt.
- The research papers describe experiments on specific systems and
  dates. Their results may not hold for current AI products.

## Methodology

Each item was fetched live in September 2026 and kept only if the page
answered and its content matched the description. Only primary sources
enter: official vendor documentation, published standards, academic
papers, open source repositories with a declared license, and datasets
with a public source. Descriptions are original and summarize the source
in one line.

## Learn more

These pages explain the subject in more depth. They are written in Brazilian Portuguese.

- [O que é GEO (Generative Engine Optimization)?](https://lucasferrazseo.com/glossario/geo/) (glossary entry, Lucas Ferraz SEO): what GEO is, how it differs from SEO and how to measure AI citation.
- [SEO vs AEO vs GEO qual a diferença e o que contratar](https://lucasferrazseo.com/blog/seo-estrategico/seo-aeo-geo/) (article on the Lucas Ferraz SEO blog): what changes between ranking on Google, becoming the answer and being cited by AI.
- [AIO é GEO? O que a sigla AIO quer dizer em 2026](https://lucasferraz.com/blog/aio-e-geo/) (article on lucasferraz.com): whether AIO and GEO mean the same thing, and the different meanings of AIO.

## Related repositories

Other open source repositories by the same author:

- [free-open-source-seo-tools](https://github.com/LucasFerrazSEO/free-open-source-seo-tools): Verified list of free and open source SEO tools by task, with license and limits.
- [geo-measurement-protocol](https://github.com/LucasFerrazSEO/geo-measurement-protocol): Open, reproducible protocol to measure brand citation and recommendation across AI search surfaces.
- [a-empresa-que-a-ia-recomenda](https://github.com/LucasFerrazSEO/a-empresa-que-a-ia-recomenda): Companion materials for the book *A Empresa que a IA Recomenda*: checklists, llms.txt, robots.txt and JSON-LD.
- [website-seo-geo-checklists](https://github.com/LucasFerrazSEO/website-seo-geo-checklists): 20 verifiable checklists (307 items) for building and running websites, each item linked to primary documentation.
- [ai-bots-list](https://github.com/LucasFerrazSEO/ai-bots-list): Versioned list of AI crawlers (search and training) with a robots.txt checker.

## Contributing

Suggestions are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) for the
inclusion criteria before opening an issue or pull request.

## Author

[Lucas Ferraz](https://lucasferraz.com) is an SEO, website development and Generative Engine Optimization specialist and the founder of [Lucas Ferraz SEO](https://lucasferrazseo.com).

## License

This list is licensed under Creative Commons Attribution 4.0
International (CC BY 4.0). See [LICENSE](LICENSE). Linked sources keep
their own licenses.
