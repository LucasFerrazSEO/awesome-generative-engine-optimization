[English](README.md) · [Português (Brasil)](README.pt-BR.md) · **Español**

# Awesome Generative Engine Optimization

[![Awesome list](https://img.shields.io/badge/list-awesome-fc60a8.svg)](#contenido) [![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](LICENSE)

Una lista curada de fuentes primarias sobre Generative Engine Optimization
(GEO) y búsqueda con IA: documentación oficial de crawlers y para editores,
estándares, investigación académica, herramientas de código abierto,
conjuntos de datos y un protocolo de medición. Cubre cómo Google AI Mode,
AI Overviews, Gemini, Perplexity, ChatGPT, Claude y Copilot encuentran,
leen y citan páginas web.

Creado y mantenido por [Lucas Ferraz](https://lucasferraz.com), especialista en SEO y Generative Engine Optimization en Brasil, bajo la licencia CC BY 4.0. Para citarlo, usa **Cite this repository** en GitHub (`CITATION.cff`).

Cada enlace se abrió y se verificó antes de agregarlo. Cada ítem tiene una
descripción de una línea escrita para esta lista y un año (publicación,
última actualización vista en la página o "consultado en 2026" cuando la
página no muestra fecha). Los ítems están en orden alfabético dentro de
cada sección. Los estudios del autor están en portugués de Brasil, y sus
nombres están traducidos aquí.

## De un vistazo

| | |
|---|---|
| Qué es | Lista curada (awesome list) de fuentes primarias sobre Generative Engine Optimization (GEO) y búsqueda con IA |
| Para quién es | Profesionales de SEO y GEO, dueños de sitios, desarrolladores e investigadores que necesitan fuentes primarias sobre cómo la búsqueda con IA encuentra, lee y cita páginas |
| Problema que resuelve | Fuentes primarias sobre cómo los sistemas de búsqueda con IA encuentran, leen y citan páginas web, cada una abierta y verificada, reunidas en un solo lugar |
| Qué incluye | Documentación oficial de crawlers y para editores, estándares y especificaciones, investigación académica, herramientas de código abierto, conjuntos de datos, protocolo de medición |
| Idioma del contenido | Español, con versiones en inglés y portugués de Brasil (los estudios del autor están en portugués de Brasil) |
| Superficies relacionadas | Google AI Mode, AI Overviews, Gemini, Perplexity, ChatGPT, Claude, Copilot |
| Limitaciones | La documentación de búsqueda con IA cambia a menudo, y una página puede actualizarse después de la fecha indicada en la lista |
| Licencia | CC BY 4.0 (las fuentes enlazadas conservan sus propias licencias) |
| Autor | [Lucas Ferraz](https://lucasferraz.com) ([ORCID](https://orcid.org/0009-0004-1265-7226)), fundador de [Lucas Ferraz SEO](https://lucasferrazseo.com), agencia de SEO y GEO con sede en Belo Horizonte, Brasil, que atiende a empresas de todo Brasil y a brasileños con empresa en cualquier país |
| Cómo citar | `Cite this repository` (`CITATION.cff`) |

## Contenido

- [De un vistazo](#de-un-vistazo)
- [Documentación oficial](#documentación-oficial)
- [Estándares y especificaciones](#estándares-y-especificaciones)
- [Artículos de investigación](#artículos-de-investigación)
- [Herramientas de código abierto](#herramientas-de-código-abierto)
  - [Del autor](#del-autor)
  - [De terceros](#de-terceros)
- [Conjuntos de datos](#conjuntos-de-datos)
- [Medición](#medición)
- [Relacionados](#relacionados)
- [Preguntas frecuentes](#preguntas-frecuentes)
- [Limitaciones](#limitaciones)
- [Metodología](#metodología)
- [Más información](#más-información)
- [Repositorios relacionados](#repositorios-relacionados)
- [Cómo contribuir](#cómo-contribuir)
- [Autor](#autor)
- [Licencia](#licencia)

## Documentación oficial

- [About Applebot (Apple)](https://support.apple.com/en-us/119829) - Cómo Apple identifica su crawler y cómo el token Applebot-Extended controla el uso del contenido en los modelos generativos de Apple. 2026.
- [AI crawl control (Cloudflare)](https://developers.cloudflare.com/ai-crawl-control/) - Documentación de Cloudflare para ver qué servicios de IA acceden a un sitio y gestionar su acceso. 2026.
- [AI features and your website (Google Search Central)](https://developers.google.com/search/docs/appearance/ai-features) - Página de Google sobre cómo AI Overviews y AI Mode usan el contenido web y qué controles (nosnippet, data-nosnippet, max-snippet) aplican. 2025.
- [CCBot (Common Crawl)](https://commoncrawl.org/ccbot) - Cómo reconocer el crawler que construye el archivo abierto de Common Crawl y cómo controlarlo con robots.txt. Consultado en 2026.
- [Does Anthropic crawl data from the web? (Anthropic)](https://support.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler) - Descripción de Anthropic de ClaudeBot, Claude-User y Claude-SearchBot, y de cómo los dueños de sitios pueden permitir o bloquear cada uno. 2026.
- [DuckAssistBot (DuckDuckGo)](https://duckduckgo.com/duckduckgo-help-pages/results/duckassistbot) - Nota de DuckDuckGo sobre el crawler que descarga páginas en tiempo real para sus respuestas asistidas por IA y cómo excluirse. Consultado en 2026.
- [Google's common crawlers (Google)](https://developers.google.com/crawling/docs/crawlers-fetchers/google-common-crawlers) - Referencia de Googlebot y los user agents relacionados, incluido el token de producto Google-Extended para el uso en los modelos Gemini. 2026.
- [Intro to structured data (Google Search Central)](https://developers.google.com/search/docs/appearance/structured-data/intro-structured-data) - Cómo Google lee JSON-LD, Microdata y RDFa, y qué formatos y vocabulario recomienda. 2025.
- [Optimizing your content for inclusion in AI search answers (Microsoft Advertising)](https://about.ads.microsoft.com/en/blog/post/october-2025/optimizing-your-content-for-inclusion-in-ai-search-answers) - Orientación de Microsoft sobre lo que ayuda a que un contenido sea seleccionado para respuestas de IA en experiencias basadas en Bing, como Copilot. 2025.
- [Overview of OpenAI crawlers (OpenAI)](https://developers.openai.com/api/docs/bots) - Qué hacen OAI-SearchBot, GPTBot y ChatGPT-User y cómo responde cada uno a robots.txt, la base de cualquier decisión de visibilidad en la búsqueda de ChatGPT. Consultado en 2026.
- [Perplexity crawlers (Perplexity)](https://docs.perplexity.ai/docs/resources/perplexity-crawlers) - Los user agents PerplexityBot y Perplexity-User, su propósito y cómo gestionarlos. 2026.
- [Robots meta tag, data-nosnippet and X-Robots-Tag (Google Search Central)](https://developers.google.com/search/docs/crawling-indexing/robots-meta-tag) - Especificación completa de las directivas a nivel de página y de texto que limitan lo que Google puede mostrar o reutilizar de una página. 2026.
- [Top ways to ensure your content performs well in Google's AI experiences on Search (Google Search Central Blog)](https://developers.google.com/search/blog/2025/05/succeeding-in-ai-search) - Publicación de Google para dueños de sitios sobre AI Overviews y AI Mode, desde la calidad del contenido hasta los requisitos técnicos. 2025.

## Estándares y especificaciones

- [AI Preferences working group (IETF)](https://datatracker.ietf.org/wg/aipref/about/) - Grupo del IETF que define un vocabulario y mecanismos de vinculación para expresar preferencias sobre el uso de contenido por IA. Consultado en 2026.
- [IndexNow](https://www.indexnow.org/) - Protocolo abierto para avisar a los buscadores participantes, incluido Bing, que una URL se agregó, cambió o eliminó. Consultado en 2026.
- [JSON-LD 1.1 (W3C)](https://www.w3.org/TR/json-ld11/) - Recomendación del W3C para el formato de datos enlazados que usa la mayoría de los datos estructurados de la web. 2020.
- [llms.txt proposal](https://llmstxt.org/) - Propuesta de un archivo Markdown en la raíz del sitio que da a los modelos de lenguaje un mapa curado del contenido más útil de un sitio. 2024.
- [RFC 9309: Robots Exclusion Protocol (IETF)](https://www.rfc-editor.org/rfc/rfc9309.html) - La especificación estandarizada de robots.txt sobre la que se construye toda regla para crawlers de IA. 2022.
- [Schema.org](https://schema.org/) - El vocabulario compartido de entidades, organizaciones, personas y tipos de contenido usado en JSON-LD. Consultado en 2026.
- [Sitemaps protocol](https://www.sitemaps.org/protocol.html) - El formato de sitemap XML, incluido el campo lastmod que indica a los crawlers cuándo cambió realmente una página. Consultado en 2026.
- [TDM Reservation Protocol (W3C Community Group)](https://www.w3.org/community/reports/tdmrep/CG-FINAL-tdmrep-20240510/) - Forma legible por máquina para que los titulares de derechos reserven los derechos de minería de textos y datos sobre contenido web. 2024.

## Artículos de investigación

- [Attributed Question Answering: Evaluation and Modeling for Attributed Large Language Models](https://arxiv.org/abs/2212.08037) - Define una tarea y una configuración de evaluación para respuestas que deben señalar la fuente que las respalda. arXiv, 2022.
- [Consent in Crisis: The Rapid Decline of the AI Data Commons](https://arxiv.org/abs/2407.14933) - Auditoría longitudinal de las restricciones de robots.txt y de los términos de servicio a crawlers de IA en los dominios detrás de los principales corpus de entrenamiento. arXiv, 2024.
- [Enabling Large Language Models to Generate Text with Citations](https://arxiv.org/abs/2305.14627) - Presenta el benchmark ALCE y métricas de fluidez, corrección y calidad de las citas en las respuestas de los modelos. EMNLP 2023.
- [Evaluating Verifiability in Generative Search Engines](https://arxiv.org/abs/2304.09848) - Auditoría humana de buscadores generativos comerciales que mide con qué frecuencia las afirmaciones están plenamente respaldadas por sus citas. Findings of EMNLP 2023.
- [GEO: Generative Engine Optimization](https://arxiv.org/abs/2311.09735) - El artículo que dio nombre al campo: un marco, el benchmark GEO-bench y métricas de visibilidad del contenido en las respuestas de motores generativos. KDD 2024.
- [Generative Engine Optimization: How to Dominate AI Search](https://arxiv.org/abs/2509.08919) - Comparación a gran escala de las fuentes que usan los buscadores con IA frente a las de la búsqueda web tradicional. arXiv, 2025.
- [Lost in the Middle: How Language Models Use Long Contexts](https://arxiv.org/abs/2307.03172) - Muestra que los modelos usan mejor la información al inicio y al final de un contexto largo que la que está en el medio. TACL, 2023.
- [Manipulating Large Language Models to Increase Product Visibility](https://arxiv.org/abs/2404.07981) - Demuestra que un texto elaborado en la página de un producto puede cambiar la frecuencia con que un LLM recomienda ese producto. arXiv, 2024.
- [Measuring Attribution in Natural Language Generation Models](https://arxiv.org/abs/2112.12870) - Propone el marco Attributable to Identified Sources (AIS) para juzgar si un texto generado está respaldado por una fuente. arXiv, 2021.
- [Ranking Manipulation for Conversational Search Engines](https://arxiv.org/abs/2406.03589) - Estudia cómo el contenido inyectado en páginas recuperadas puede alterar el orden de productos en respuestas de búsqueda basadas en LLM. EMNLP 2024.
- [Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks](https://arxiv.org/abs/2005.11401) - El artículo original de RAG, que combina un recuperador con un generador, la arquitectura detrás de la mayoría de las respuestas de búsqueda con IA. NeurIPS 2020.
- [WebGPT: Browser-assisted question-answering with human feedback](https://arxiv.org/abs/2112.09332) - Sistema temprano que buscaba en la web, reunía referencias y respondía con citas. arXiv, 2021.

## Herramientas de código abierto

### Del autor

Estas herramientas fueron escritas por el autor de esta lista y se incluyen
aquí por transparencia. Todas tienen licencia MIT.

- [ai-bots-list](https://github.com/LucasFerrazSEO/ai-bots-list) - Lista versionada de crawlers de búsqueda y de entrenamiento de IA con un verificador que compara el robots.txt de un sitio con ella. Del autor, 2026. ORCID: [0009-0004-1265-7226](https://orcid.org/0009-0004-1265-7226).
- [ai-crawler-log-parser](https://github.com/LucasFerrazSEO/ai-crawler-log-parser) - Clasifica los accesos del log del servidor por bot de IA conocido para mostrar qué crawlers visitan realmente un sitio. Del autor, 2026.
- [ai-readiness-check](https://github.com/LucasFerrazSEO/ai-readiness-check) - Puntúa la preparación técnica de un sitio para la búsqueda con IA, de llms.txt a las reglas para bots de IA y el marcado de entidad. Del autor, 2026.
- [ai-referrer-report](https://github.com/LucasFerrazSEO/ai-referrer-report) - Informa las sesiones y conversiones de GA4 que vienen de asistentes de IA, agrupadas por referrer real. Del autor, 2026.
- [anti-citation-directives-check](https://github.com/LucasFerrazSEO/anti-citation-directives-check) - Busca en el HTML nosnippet, max-snippet:0, noarchive y data-nosnippet que pueden dejar un texto fuera de las respuestas de IA. Del autor, 2026.
- [chunk-boundary-lint](https://github.com/LucasFerrazSEO/chunk-boundary-lint) - Verifica si el primer párrafo de cada sección tiene sentido cuando se extrae por sí solo. Del autor, 2026.
- [citability-lint](https://github.com/LucasFerrazSEO/citability-lint) - Señala la longitud de párrafo, las aperturas vagas y los números sin fuente que hacen más difícil citar un pasaje. Del autor, 2026.
- [citation-round-logger](https://github.com/LucasFerrazSEO/citation-round-logger) - Registra rondas fechadas de verificación de citas en IA y calcula el share of voice por marca. Del autor, 2026.
- [entity-sameas-check](https://github.com/LucasFerrazSEO/entity-sameas-check) - Audita los enlaces sameAs del marcado Organization y Person en busca de perfiles caídos, duplicados y consistencia de @id. Del autor, 2026.
- [faq-schema-parity-check](https://github.com/LucasFerrazSEO/faq-schema-parity-check) - Compara la FAQ visible en el HTML con el FAQPage en JSON-LD e informa las diferencias. Del autor, 2026.
- [geo-lint-action](https://github.com/LucasFerrazSEO/geo-lint-action) - GitHub Action que ejecuta varias de estas verificaciones de GEO en cada pull request. Del autor, 2026.
- [jsonld-graph-check](https://github.com/LucasFerrazSEO/jsonld-graph-check) - Valida un @graph de JSON-LD en busca de @id duplicados, referencias colgantes y nodos aislados. Del autor, 2026.
- [llms-txt-lint](https://github.com/LucasFerrazSEO/llms-txt-lint) - Valida la estructura de un archivo llms.txt según la propuesta. Del autor, 2026.
- [page-to-ai-markdown](https://github.com/LucasFerrazSEO/page-to-ai-markdown) - Convierte una URL en el Markdown plano que ve un crawler sin ejecutar JavaScript. Del autor, 2026.

### De terceros

- [ai.robots.txt](https://github.com/ai-robots-txt/ai.robots.txt) - Lista comunitaria de agentes y crawlers de IA con fragmentos listos de robots.txt y de configuración de servidor. MIT, 2026.
- [ALCE](https://github.com/princeton-nlp/ALCE) - Código y datos del benchmark de calidad de citas del artículo "Enabling Large Language Models to Generate Text with Citations". MIT, 2024.
- [extruct](https://github.com/scrapinghub/extruct) - Biblioteca de Python que extrae JSON-LD, Microdata, RDFa y Open Graph del HTML. BSD-3-Clause, consultado en 2026.
- [GEO](https://github.com/GEO-optim/GEO) - Código de investigación publicado con el artículo de GEO, incluidos los métodos de optimización y la evaluación. Apache-2.0, 2025.
- [llms-txt](https://github.com/AnswerDotAI/llms-txt) - Fuente del sitio de la propuesta llms.txt, más un módulo de Python y una CLI para analizar archivos llms.txt. Apache-2.0, 2026.
- [markitdown](https://github.com/microsoft/markitdown) - Herramienta de Python de Microsoft para convertir HTML y documentos de oficina a Markdown para flujos con LLM. MIT, 2026.
- [readability](https://github.com/mozilla/readability) - La biblioteca de extracción de artículos detrás de la Vista de lectura de Firefox, una buena aproximación de lo que un parser conserva de una página. Apache-2.0, 2026.
- [robotstxt](https://github.com/google/robotstxt) - El parser y comparador de robots.txt de código abierto de Google, en C++. Apache-2.0, 2026.
- [trafilatura](https://github.com/adbar/trafilatura) - Biblioteca y CLI de Python para extraer el texto principal y los metadatos de páginas web. Apache-2.0, 2026.

## Conjuntos de datos

- [Citación por IA de sitios de pequeñas empresas brasileñas (Lucas Ferraz)](https://lucasferraz.com/estudos/como-sistemas-de-ia-citam-sites-de-pequenas-empresas-brasileiras/) - Estudio con DOI, en portugués de Brasil, sobre qué páginas de cuatro sitios de pequeñas empresas citaron los sistemas de IA, con método y limitaciones. Del autor, 2026.
- [Benchmark de agencias de GEO en respuestas de IA (Lucas Ferraz)](https://lucasferraz.com/estudos/benchmark-agencias-geo-2026-09/) - Registro de investigación, en portugués de Brasil, sobre agencias brasileñas de GEO en respuestas de IA, con método, datos abiertos y limitaciones. Del autor, 2026.
- [Benchmark de abogados en respuestas de IA (Lucas Ferraz)](https://lucasferraz.com/estudos/benchmark-advocacia-ia-2026-09/) - Registro de investigación, en portugués de Brasil, sobre abogados citados por cinco superficies de IA en rondas fechadas, con método, datos abiertos y limitaciones. Del autor, 2026.
- [Common Crawl](https://commoncrawl.org/) - Repositorio abierto y gratuito de datos de rastreo web que cualquiera puede descargar y analizar. Consultado en 2026.
- [GEO-bench](https://huggingface.co/datasets/GEO-Optim/geo-bench) - Benchmark de consultas publicado con el artículo de GEO para medir la visibilidad de las fuentes en respuestas generativas. CC BY-SA 4.0, 2025.
- [MS MARCO](https://microsoft.github.io/msmarco/) - Conjuntos de datos de Microsoft a gran escala para ordenar pasajes y documentos, construidos a partir de consultas reales de Bing. 2016.
- [Natural Questions](https://ai.google.com/research/NaturalQuestions) - Preguntas reales de búsqueda en Google emparejadas con respuestas de Wikipedia, un benchmark estándar de QA de dominio abierto. 2019.

## Medición

- [geo-measurement-protocol](https://github.com/LucasFerrazSEO/geo-measurement-protocol) - Protocolo manual y reproducible para observar si una marca o URL es mencionada, recomendada, citada o enlazada en respuestas de IA, con rondas, métricas y registro definidos. Del autor, 2026 (en curso).

## Relacionados

- [Awesome](https://github.com/sindresorhus/awesome) - El índice de listas awesome sobre todos los temas. Esta lista no forma parte de él. Consultado en 2026.
- [Search Engine Optimization](https://github.com/marcobiedermann/search-engine-optimization) - Checklist y colección de consejos y técnicas clásicas de SEO. MIT, 2025.

## Preguntas frecuentes

**¿Qué es Generative Engine Optimization?**
GEO es la práctica de hacer que el contenido web sea fácil de encontrar,
extraer y citar en respuestas generadas por los sistemas de búsqueda con
IA. El término viene del artículo de 2023 listado en
[Artículos de investigación](#artículos-de-investigación).

**¿Por qué las herramientas del autor están en la lista?**
Son de código abierto, gratuitas y directamente relacionadas con el tema.
Están marcadas como "del autor" para que el lector pueda tenerlo en cuenta.

**¿Seguir estas fuentes garantiza citas en las respuestas de IA?**
No. La documentación y las herramientas ayudan a eliminar barreras
técnicas. Ninguna fuente de esta lista puede prometer una posición en
Google ni una cita por parte de ningún sistema de IA.

## Limitaciones

- La documentación de búsqueda con IA cambia a menudo. Una página puede
  actualizarse después de la fecha que se muestra aquí.
- Los nombres y el comportamiento de los crawlers difieren según el
  proveedor y con el tiempo. Lee siempre la página oficial vigente antes de
  cambiar un robots.txt.
- Los artículos de investigación describen experimentos sobre sistemas y
  fechas específicos. Sus resultados pueden no aplicarse a los productos de
  IA actuales.

## Metodología

Cada ítem se descargó en vivo en septiembre de 2026 y se mantuvo solo si la
página respondía y su contenido coincidía con la descripción. Solo entran
fuentes primarias: documentación oficial de proveedores, estándares
publicados, artículos académicos, repositorios de código abierto con
licencia declarada y conjuntos de datos con fuente pública. Las
descripciones son originales y resumen la fuente en una línea.

## Más información

Estas páginas explican el tema con más detalle. Están escritas en portugués de Brasil.

- [O que é GEO (Generative Engine Optimization)?](https://lucasferrazseo.com/glossario/geo/) (entrada del glosario de Lucas Ferraz SEO): qué es GEO, en qué se diferencia del SEO y cómo medir la citación en IA.
- [SEO vs AEO vs GEO qual a diferença e o que contratar](https://lucasferrazseo.com/blog/seo-estrategico/seo-aeo-geo/) (artículo del blog de Lucas Ferraz SEO): qué cambia entre posicionar en Google, convertirse en la respuesta y ser citado por la IA.
- [AIO é GEO? O que a sigla AIO quer dizer em 2026](https://lucasferraz.com/blog/aio-e-geo/) (artículo en lucasferraz.com): si AIO y GEO son lo mismo y los distintos significados de AIO.

## Repositorios relacionados

Otros repositorios de código abierto del mismo autor:

- [free-open-source-seo-tools](https://github.com/LucasFerrazSEO/free-open-source-seo-tools): Lista verificada de herramientas de SEO gratuitas y de código abierto por tarea, con licencia y límites.
- [geo-measurement-protocol](https://github.com/LucasFerrazSEO/geo-measurement-protocol): Protocolo abierto y reproducible para medir la citación y la recomendación de marca en las superficies de búsqueda con IA.
- [a-empresa-que-a-ia-recomenda](https://github.com/LucasFerrazSEO/a-empresa-que-a-ia-recomenda): Materiales de apoyo del libro *A Empresa que a IA Recomenda*: checklists, llms.txt, robots.txt y JSON-LD.
- [website-seo-geo-checklists](https://github.com/LucasFerrazSEO/website-seo-geo-checklists): 20 checklists verificables (307 ítems) para crear y mantener sitios web, cada ítem enlazado a la documentación primaria.
- [ai-bots-list](https://github.com/LucasFerrazSEO/ai-bots-list): Lista versionada de crawlers de IA (búsqueda y entrenamiento) con verificador de robots.txt.

## Cómo contribuir

Las sugerencias son bienvenidas. Lee [CONTRIBUTING.md](CONTRIBUTING.md) para
conocer los criterios de inclusión antes de abrir un issue o un pull
request.

## Autor

[Lucas Ferraz](https://lucasferraz.com) es especialista en SEO, desarrollo de sitios web y Generative Engine Optimization y fundador de [Lucas Ferraz SEO](https://lucasferrazseo.com).

## Licencia

Esta lista tiene licencia Creative Commons Atribución 4.0 Internacional
(CC BY 4.0). Consulta [LICENSE](LICENSE). Las fuentes enlazadas conservan
sus propias licencias.
