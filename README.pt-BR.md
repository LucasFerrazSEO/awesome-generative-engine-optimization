[English](README.md) · **Português (Brasil)** · [Español](README.es.md)

# Awesome Generative Engine Optimization

[![Awesome list](https://img.shields.io/badge/list-awesome-fc60a8.svg)](#sumário) [![Licença: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](LICENSE)

Uma lista curada de fontes primárias sobre Generative Engine Optimization
(GEO) e busca com IA: documentação oficial de crawlers e para
publicadores, padrões, pesquisa acadêmica, ferramentas de código aberto,
conjuntos de dados e um protocolo de medição. Cobre como Google AI Mode,
AI Overviews, Gemini, Perplexity, ChatGPT, Claude e Copilot encontram,
leem e citam páginas da web.

Criado e mantido por [Lucas Ferraz](https://lucasferraz.com), especialista em SEO e Generative Engine Optimization no Brasil, sob a licença CC BY 4.0. Para citar, use **Cite this repository** no GitHub (`CITATION.cff`).

Cada link foi aberto e conferido antes de entrar. Cada item tem uma
descrição de uma linha escrita para esta lista e um ano (publicação,
última atualização vista na página ou "acesso em 2026" quando a página
não mostra data). Os itens estão em ordem alfabética dentro de cada
seção. Nomes de páginas e de artigos ficam no idioma original.

## Resumo rápido

| | |
|---|---|
| O que é | Lista curada (awesome list) de fontes primárias sobre Generative Engine Optimization (GEO) e busca com IA |
| Para quem é | Profissionais de SEO e GEO, donos de site, desenvolvedores e pesquisadores que precisam de fontes primárias sobre como a busca com IA encontra, lê e cita páginas |
| Problema que resolve | Fontes primárias sobre como os sistemas de busca com IA encontram, leem e citam páginas, cada uma aberta e conferida, reunidas em um só lugar |
| O que inclui | Documentação oficial de crawlers e para publicadores, padrões e especificações, pesquisa acadêmica, ferramentas de código aberto, conjuntos de dados, protocolo de medição |
| Idioma do conteúdo | Português do Brasil, com versões em inglês e espanhol (os estudos do autor estão em português do Brasil) |
| Superfícies relacionadas | Google AI Mode, AI Overviews, Gemini, Perplexity, ChatGPT, Claude, Copilot |
| Limitações | A documentação de busca com IA muda com frequência, e uma página pode ser atualizada depois da data indicada na lista |
| Licença | CC BY 4.0 (as fontes linkadas mantêm as próprias licenças) |
| Autor | [Lucas Ferraz](https://lucasferraz.com) ([ORCID](https://orcid.org/0009-0004-1265-7226)), fundador da [Lucas Ferraz SEO](https://lucasferrazseo.com), agência de SEO e GEO de Belo Horizonte que atende empresas de todo o Brasil e brasileiros com empresa em qualquer país |
| Como citar | `Cite this repository` (`CITATION.cff`) |

## Sumário

- [Resumo rápido](#resumo-rápido)
- [Documentação oficial](#documentação-oficial)
- [Padrões e especificações](#padrões-e-especificações)
- [Artigos de pesquisa](#artigos-de-pesquisa)
- [Ferramentas de código aberto](#ferramentas-de-código-aberto)
  - [Do autor](#do-autor)
  - [De terceiros](#de-terceiros)
- [Conjuntos de dados](#conjuntos-de-dados)
- [Medição](#medição)
- [Relacionados](#relacionados)
- [Perguntas frequentes](#perguntas-frequentes)
- [Limitações](#limitações)
- [Metodologia](#metodologia)
- [Saiba mais](#saiba-mais)
- [Repositórios relacionados](#repositórios-relacionados)
- [Como contribuir](#como-contribuir)
- [Autor](#autor)
- [Licença](#licença)

## Documentação oficial

- [About Applebot (Apple)](https://support.apple.com/en-us/119829) - Como a Apple identifica o próprio crawler e como o token Applebot-Extended controla o uso do conteúdo nos modelos generativos da Apple. 2026.
- [AI crawl control (Cloudflare)](https://developers.cloudflare.com/ai-crawl-control/) - Documentação da Cloudflare para ver quais serviços de IA acessam um site e gerenciar esse acesso. 2026.
- [AI features and your website (Google Search Central)](https://developers.google.com/search/docs/appearance/ai-features) - Página do Google sobre como AI Overviews e AI Mode usam o conteúdo da web e quais controles (nosnippet, data-nosnippet, max-snippet) valem. 2025.
- [CCBot (Common Crawl)](https://commoncrawl.org/ccbot) - Como reconhecer o crawler que monta o arquivo aberto do Common Crawl e como controlá-lo pelo robots.txt. Acesso em 2026.
- [Does Anthropic crawl data from the web? (Anthropic)](https://support.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler) - Descrição da Anthropic para ClaudeBot, Claude-User e Claude-SearchBot, e de como o dono do site libera ou bloqueia cada um. 2026.
- [DuckAssistBot (DuckDuckGo)](https://duckduckgo.com/duckduckgo-help-pages/results/duckassistbot) - Nota do DuckDuckGo sobre o crawler que busca páginas em tempo real para as respostas assistidas por IA e sobre como sair delas. Acesso em 2026.
- [Google's common crawlers (Google)](https://developers.google.com/crawling/docs/crawlers-fetchers/google-common-crawlers) - Referência do Googlebot e dos user agents relacionados, incluindo o token Google-Extended para uso em modelos Gemini. 2026.
- [Intro to structured data (Google Search Central)](https://developers.google.com/search/docs/appearance/structured-data/intro-structured-data) - Como o Google lê JSON-LD, Microdata e RDFa, e quais formatos e vocabulário ele recomenda. 2025.
- [Optimizing your content for inclusion in AI search answers (Microsoft Advertising)](https://about.ads.microsoft.com/en/blog/post/october-2025/optimizing-your-content-for-inclusion-in-ai-search-answers) - Orientação da Microsoft sobre o que ajuda um conteúdo a ser selecionado para respostas de IA em experiências apoiadas no Bing, como o Copilot. 2025.
- [Overview of OpenAI crawlers (OpenAI)](https://developers.openai.com/api/docs/bots) - O que fazem OAI-SearchBot, GPTBot e ChatGPT-User e como cada um responde ao robots.txt, a base de qualquer decisão de visibilidade no ChatGPT search. Acesso em 2026.
- [Perplexity crawlers (Perplexity)](https://docs.perplexity.ai/docs/resources/perplexity-crawlers) - Os user agents PerplexityBot e Perplexity-User, a finalidade de cada um e como gerenciá-los. 2026.
- [Robots meta tag, data-nosnippet and X-Robots-Tag (Google Search Central)](https://developers.google.com/search/docs/crawling-indexing/robots-meta-tag) - Especificação completa das diretivas de página e de trecho que limitam o que o Google pode mostrar ou reaproveitar de uma página. 2026.
- [Top ways to ensure your content performs well in Google's AI experiences on Search (Google Search Central Blog)](https://developers.google.com/search/blog/2025/05/succeeding-in-ai-search) - Post do Google para donos de site sobre AI Overviews e AI Mode, da qualidade do conteúdo aos requisitos técnicos. 2025.

## Padrões e especificações

- [AI Preferences working group (IETF)](https://datatracker.ietf.org/wg/aipref/about/) - Grupo do IETF que define um vocabulário e formas de anexar ao conteúdo preferências sobre o uso por IA. Acesso em 2026.
- [IndexNow](https://www.indexnow.org/) - Protocolo aberto para avisar os buscadores participantes, entre eles o Bing, que uma URL foi criada, alterada ou removida. Acesso em 2026.
- [JSON-LD 1.1 (W3C)](https://www.w3.org/TR/json-ld11/) - Recomendação do W3C para o formato de dados ligados que a maior parte dos dados estruturados da web usa. 2020.
- [llms.txt proposal](https://llmstxt.org/) - Proposta de um arquivo Markdown na raiz do site que entrega aos modelos de linguagem um mapa curado do conteúdo mais útil. 2024.
- [RFC 9309: Robots Exclusion Protocol (IETF)](https://www.rfc-editor.org/rfc/rfc9309.html) - A especificação padronizada do robots.txt, sobre a qual toda regra para crawler de IA se apoia. 2022.
- [Schema.org](https://schema.org/) - O vocabulário compartilhado de entidades, organizações, pessoas e tipos de conteúdo usado no JSON-LD. Acesso em 2026.
- [Sitemaps protocol](https://www.sitemaps.org/protocol.html) - O formato de sitemap XML, incluindo o campo lastmod que informa ao crawler quando a página mudou de fato. Acesso em 2026.
- [TDM Reservation Protocol (W3C Community Group)](https://www.w3.org/community/reports/tdmrep/CG-FINAL-tdmrep-20240510/) - Forma legível por máquina de o titular reservar os direitos de mineração de texto e dados sobre o conteúdo da web. 2024.

## Artigos de pesquisa

- [Attributed Question Answering: Evaluation and Modeling for Attributed Large Language Models](https://arxiv.org/abs/2212.08037) - Define uma tarefa e um modo de avaliação para respostas que precisam apontar a fonte que as sustenta. arXiv, 2022.
- [Consent in Crisis: The Rapid Decline of the AI Data Commons](https://arxiv.org/abs/2407.14933) - Auditoria ao longo do tempo das restrições de robots.txt e termos de uso a crawlers de IA nos domínios por trás dos grandes corpora de treino. arXiv, 2024.
- [Enabling Large Language Models to Generate Text with Citations](https://arxiv.org/abs/2305.14627) - Apresenta o benchmark ALCE e métricas de fluência, correção e qualidade de citação nas respostas de modelos. EMNLP 2023.
- [Evaluating Verifiability in Generative Search Engines](https://arxiv.org/abs/2304.09848) - Auditoria humana de buscadores generativos comerciais que mede com que frequência as afirmações são de fato sustentadas pelas citações. Findings of EMNLP 2023.
- [GEO: Generative Engine Optimization](https://arxiv.org/abs/2311.09735) - O artigo que deu nome à área: um framework, o benchmark GEO-bench e métricas de visibilidade do conteúdo em respostas de buscadores generativos. KDD 2024.
- [Generative Engine Optimization: How to Dominate AI Search](https://arxiv.org/abs/2509.08919) - Comparação em larga escala entre as fontes que os buscadores com IA usam e as da busca tradicional na web. arXiv, 2025.
- [Lost in the Middle: How Language Models Use Long Contexts](https://arxiv.org/abs/2307.03172) - Mostra que os modelos aproveitam melhor a informação do início e do fim de um contexto longo do que a do meio. TACL, 2023.
- [Manipulating Large Language Models to Increase Product Visibility](https://arxiv.org/abs/2404.07981) - Demonstra que um texto elaborado na página de um produto pode mudar a frequência com que um LLM recomenda esse produto. arXiv, 2024.
- [Measuring Attribution in Natural Language Generation Models](https://arxiv.org/abs/2112.12870) - Propõe o framework Attributable to Identified Sources (AIS) para julgar se um texto gerado é sustentado por uma fonte. arXiv, 2021.
- [Ranking Manipulation for Conversational Search Engines](https://arxiv.org/abs/2406.03589) - Estuda como conteúdo injetado em páginas recuperadas pode mudar a ordem de produtos em respostas de busca baseadas em LLM. EMNLP 2024.
- [Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks](https://arxiv.org/abs/2005.11401) - O artigo original de RAG, que combina um recuperador com um gerador, a arquitetura por trás da maioria das respostas de busca com IA. NeurIPS 2020.
- [WebGPT: Browser-assisted question-answering with human feedback](https://arxiv.org/abs/2112.09332) - Sistema pioneiro que pesquisava na web, reunia referências e respondia com citações. arXiv, 2021.

## Ferramentas de código aberto

### Do autor

Estas ferramentas foram escritas pelo autor desta lista e aparecem aqui
com essa indicação, por transparência. Todas têm licença MIT.

- [ai-bots-list](https://github.com/LucasFerrazSEO/ai-bots-list) - Lista versionada de crawlers de IA de busca e de treino, com um verificador que confere o robots.txt de um site contra ela. Do autor, 2026. ORCID: [0009-0004-1265-7226](https://orcid.org/0009-0004-1265-7226).
- [ai-crawler-log-parser](https://github.com/LucasFerrazSEO/ai-crawler-log-parser) - Classifica os acessos do log do servidor por bot de IA conhecido, para mostrar quais crawlers visitam o site de verdade. Do autor, 2026.
- [ai-readiness-check](https://github.com/LucasFerrazSEO/ai-readiness-check) - Dá uma nota à prontidão técnica de um site para a busca com IA, do llms.txt às regras para bots e à marcação de entidade. Do autor, 2026.
- [ai-referrer-report](https://github.com/LucasFerrazSEO/ai-referrer-report) - Relatório de sessões e conversões do GA4 vindas de assistentes de IA, agrupadas pelo referenciador real. Do autor, 2026.
- [anti-citation-directives-check](https://github.com/LucasFerrazSEO/anti-citation-directives-check) - Varre o HTML atrás de nosnippet, max-snippet:0, noarchive e data-nosnippet, que podem deixar o texto fora das respostas de IA. Do autor, 2026.
- [chunk-boundary-lint](https://github.com/LucasFerrazSEO/chunk-boundary-lint) - Confere se o primeiro parágrafo de cada seção faz sentido quando recortado sozinho. Do autor, 2026.
- [citability-lint](https://github.com/LucasFerrazSEO/citability-lint) - Aponta tamanho de parágrafo, abertura vaga e número sem fonte, que dificultam a citação de uma passagem. Do autor, 2026.
- [citation-round-logger](https://github.com/LucasFerrazSEO/citation-round-logger) - Registra rodadas datadas de checagem de citação em IA e calcula o share of voice por marca. Do autor, 2026.
- [entity-sameas-check](https://github.com/LucasFerrazSEO/entity-sameas-check) - Audita os links sameAs da marcação de Organization e Person atrás de perfis mortos, duplicados e inconsistência de @id. Do autor, 2026.
- [faq-schema-parity-check](https://github.com/LucasFerrazSEO/faq-schema-parity-check) - Compara o FAQ visível no HTML com o FAQPage do JSON-LD e aponta as diferenças. Do autor, 2026.
- [geo-lint-action](https://github.com/LucasFerrazSEO/geo-lint-action) - GitHub Action que roda várias destas checagens de GEO em cada pull request. Do autor, 2026.
- [jsonld-graph-check](https://github.com/LucasFerrazSEO/jsonld-graph-check) - Valida um @graph de JSON-LD atrás de @id duplicado, referência solta e nó isolado. Do autor, 2026.
- [llms-txt-lint](https://github.com/LucasFerrazSEO/llms-txt-lint) - Valida a estrutura de um arquivo llms.txt conforme a proposta. Do autor, 2026.
- [page-to-ai-markdown](https://github.com/LucasFerrazSEO/page-to-ai-markdown) - Transforma uma URL no Markdown simples que um crawler vê sem executar JavaScript. Do autor, 2026.

### De terceiros

- [ai.robots.txt](https://github.com/ai-robots-txt/ai.robots.txt) - Lista comunitária de agentes e crawlers de IA, com trechos prontos de robots.txt e de configuração de servidor. MIT, 2026.
- [ALCE](https://github.com/princeton-nlp/ALCE) - Código e dados do benchmark de qualidade de citação do artigo "Enabling Large Language Models to Generate Text with Citations". MIT, 2024.
- [extruct](https://github.com/scrapinghub/extruct) - Biblioteca Python que extrai JSON-LD, Microdata, RDFa e Open Graph do HTML. BSD-3-Clause, acesso em 2026.
- [GEO](https://github.com/GEO-optim/GEO) - Código de pesquisa publicado com o artigo de GEO, com os métodos de otimização e a avaliação. Apache-2.0, 2025.
- [llms-txt](https://github.com/AnswerDotAI/llms-txt) - Fonte do site da proposta llms.txt, mais um módulo Python e uma CLI para ler arquivos llms.txt. Apache-2.0, 2026.
- [markitdown](https://github.com/microsoft/markitdown) - Ferramenta Python da Microsoft que converte HTML e documentos de escritório em Markdown para fluxos com LLM. MIT, 2026.
- [readability](https://github.com/mozilla/readability) - A biblioteca de extração de artigo por trás do Modo Leitura do Firefox, uma boa aproximação do que um parser aproveita de uma página. Apache-2.0, 2026.
- [robotstxt](https://github.com/google/robotstxt) - O parser e verificador de robots.txt do Google, de código aberto, em C++. Apache-2.0, 2026.
- [trafilatura](https://github.com/adbar/trafilatura) - Biblioteca Python e CLI que extrai o texto principal e os metadados de páginas web. Apache-2.0, 2026.

## Conjuntos de dados

- [Common Crawl](https://commoncrawl.org/) - Repositório aberto e gratuito de dados de rastreamento da web, que qualquer pessoa pode baixar e analisar. Acesso em 2026.
- [Como sistemas de IA citam sites de PMEs brasileiras (Lucas Ferraz)](https://lucasferraz.com/estudos/como-sistemas-de-ia-citam-sites-de-pequenas-empresas-brasileiras/) - Estudo com DOI sobre quais páginas de quatro sites de pequenas empresas os sistemas de IA citaram, com método e limitações. Do autor, 2026.
- [GEO-bench](https://huggingface.co/datasets/GEO-Optim/geo-bench) - Benchmark de consultas publicado com o artigo de GEO para medir a visibilidade das fontes em respostas generativas. CC BY-SA 4.0, 2025.
- [MS MARCO](https://microsoft.github.io/msmarco/) - Conjuntos de dados da Microsoft, em larga escala, de ranqueamento de passagens e documentos, feitos a partir de perguntas reais do Bing. 2016.
- [Natural Questions](https://ai.google.com/research/NaturalQuestions) - Perguntas reais da busca do Google com respostas da Wikipedia, benchmark padrão de perguntas e respostas de domínio aberto. 2019.
- [Registro do benchmark de advocacia nas IAs de 2026 (Lucas Ferraz)](https://lucasferraz.com/estudos/benchmark-advocacia-ia-2026-09/) - Ficha de pesquisa sobre advogados citados por cinco superfícies de IA em rodadas datadas, com método, dados abertos e limitações. Do autor, 2026.
- [Registro do benchmark de agências de GEO de 2026 (Lucas Ferraz)](https://lucasferraz.com/estudos/benchmark-agencias-geo-2026-09/) - Ficha de pesquisa sobre agências brasileiras de GEO nas respostas de IA, com método, dados abertos e limitações. Do autor, 2026.

## Medição

- [geo-measurement-protocol](https://github.com/LucasFerrazSEO/geo-measurement-protocol) - Protocolo manual e reproduzível para observar se uma marca ou URL é mencionada, recomendada, citada ou linkada em respostas de IA, com rodadas, métricas e registro definidos. Do autor, 2026 (em construção).

## Relacionados

- [Awesome](https://github.com/sindresorhus/awesome) - O índice de listas awesome sobre todos os assuntos. Esta lista não faz parte dele. Acesso em 2026.
- [Search Engine Optimization](https://github.com/marcobiedermann/search-engine-optimization) - Checklist e coleção de dicas e técnicas de SEO clássico. MIT, 2025.

## Perguntas frequentes

**O que é Generative Engine Optimization?**
GEO é a prática de deixar o conteúdo da web fácil de encontrar, recortar
e citar por sistemas de busca com IA em respostas geradas. O termo vem do
artigo de 2023 listado em [Artigos de pesquisa](#artigos-de-pesquisa).

**Por que as ferramentas do autor estão na lista?**
Elas são de código aberto, gratuitas e tratam direto do tema. Estão
marcadas como "do autor" para o leitor levar isso em conta.

**Seguir estas fontes garante citação em respostas de IA?**
Não. A documentação e as ferramentas ajudam a tirar barreiras técnicas.
Nenhuma fonte daqui promete posição no Google nem citação por qualquer
sistema de IA.

## Limitações

- A documentação de busca com IA muda com frequência. Uma página pode ter
  sido atualizada depois da data mostrada aqui.
- Nome e comportamento dos crawlers variam por empresa e ao longo do
  tempo. Leia sempre a página oficial atual antes de mudar um robots.txt.
- Os artigos de pesquisa descrevem experimentos em sistemas e datas
  específicos. Os resultados podem não valer para os produtos de IA de
  hoje.

## Metodologia

Cada item foi aberto ao vivo em setembro de 2026 e só ficou se a página
respondeu e o conteúdo correspondia à descrição. Entram apenas fontes
primárias: documentação oficial das empresas, padrões publicados, artigos
acadêmicos, repositórios de código aberto com licença declarada e
conjuntos de dados com fonte pública. As descrições são originais e
resumem a fonte em uma linha.

## Saiba mais

Estas páginas explicam o assunto com mais profundidade.

- [O que é GEO (Generative Engine Optimization)?](https://lucasferrazseo.com/glossario/geo/) (verbete do glossário da Lucas Ferraz SEO): o que é GEO, a diferença para o SEO e como medir a citação em IA.
- [SEO vs AEO vs GEO qual a diferença e o que contratar](https://lucasferrazseo.com/blog/seo-estrategico/seo-aeo-geo/) (artigo do blog da Lucas Ferraz SEO): o que muda entre ranquear no Google, virar resposta e ser citado pela IA.
- [AIO é GEO? O que a sigla AIO quer dizer em 2026](https://lucasferraz.com/blog/aio-e-geo/) (artigo no lucasferraz.com): se AIO e GEO são a mesma coisa e os diferentes significados de AIO.

## Repositórios relacionados

Outros repositórios de código aberto do mesmo autor:

- [free-open-source-seo-tools](https://github.com/LucasFerrazSEO/free-open-source-seo-tools): Lista conferida de ferramentas de SEO gratuitas e de código aberto por tarefa, com licença e limites.
- [geo-measurement-protocol](https://github.com/LucasFerrazSEO/geo-measurement-protocol): Protocolo aberto e reproduzível para medir citação e recomendação de marca nas superfícies de busca com IA.
- [a-empresa-que-a-ia-recomenda](https://github.com/LucasFerrazSEO/a-empresa-que-a-ia-recomenda): Materiais de apoio do livro *A Empresa que a IA Recomenda*: checklists, llms.txt, robots.txt e JSON-LD.
- [website-seo-geo-checklists](https://github.com/LucasFerrazSEO/website-seo-geo-checklists): 20 checklists verificáveis (307 itens) para criar e manter sites, cada item ligado à documentação primária.
- [ai-bots-list](https://github.com/LucasFerrazSEO/ai-bots-list): Lista versionada de crawlers de IA (busca e treinamento) com verificador de robots.txt.

## Como contribuir

Sugestões são bem-vindas. Leia o [CONTRIBUTING.pt-BR.md](CONTRIBUTING.pt-BR.md)
com os critérios de inclusão antes de abrir uma issue ou um pull request.

## Autor

[Lucas Ferraz](https://lucasferraz.com) é especialista em SEO, criação de sites e Generative Engine Optimization e fundador da [Lucas Ferraz SEO](https://lucasferrazseo.com).

## Licença

Esta lista está sob a licença Creative Commons Atribuição 4.0
Internacional (CC BY 4.0). Veja o arquivo [LICENSE](LICENSE). As fontes
linkadas mantêm as próprias licenças.
