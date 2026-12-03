[English](README.md) · [Português (Brasil)](README.pt-BR.md) · **Español**

# page-to-ai-markdown

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE) ![Python 3](https://img.shields.io/badge/python-3-blue.svg)

`page-to-ai-markdown` es una herramienta de línea de comandos gratuita y de
código abierto que descarga una URL, elimina el menú, el pie de página, los
formularios y otros elementos de interfaz, y muestra lo que queda como
markdown limpio. Se aproxima a lo que un crawler de búsqueda con IA (GPTBot,
ClaudeBot, PerplexityBot, OAI-SearchBot y similares) tiene para leer cuando
el HTML inicial ya viene renderizado en el servidor, sin ejecutar
JavaScript. La página se descarga con una sola solicitud GET y se procesa
localmente.

Creado y mantenido por [Lucas Ferraz](https://lucasferraz.com), especialista en SEO y Generative Engine Optimization en Brasil, bajo la licencia MIT. Para citarlo, usa **Cite this repository** en GitHub (`CITATION.cff`).

## De un vistazo

| | |
|---|---|
| Qué es | Herramienta de línea de comandos que convierte una URL en markdown tal como la ve un crawler de IA |
| Para quién es | Profesionales de SEO, desarrolladores y dueños de sitios que revisan páginas hechas con SPA, Lovable, Framer o React |
| Problema que resuelve | Páginas que se ven completas en el navegador pueden entregar un HTML casi vacío a crawlers que no ejecutan JavaScript |
| Qué verifica | Texto que queda tras eliminar la interfaz, número de palabras restantes, título, meta description |
| Entrada | URL pública (con `--cache-bust` opcional) |
| Salida | Archivo `.md` con frontmatter (o salida en la terminal con `--stdout`) y número de palabras restantes |
| Requisitos | Python 3, requests, beautifulsoup4, markdownify, lxml |
| Dónde se ejecuta | Localmente, con una sola solicitud GET a la URL probada y sin ejecutar JavaScript |
| Idioma del informe | Portugués de Brasil (mensajes y claves del frontmatter) |
| Superficies relacionadas | Crawlers de IA (GPTBot, ClaudeBot, PerplexityBot, OAI-SearchBot), Google Search Console |
| Limitaciones | La eliminación del ruido es heurística, así que en páginas fuera de lo común puede quedar ruido o cortarse contenido real |
| Licencia | MIT |
| Autor | [Lucas Ferraz](https://lucasferraz.com) ([ORCID](https://orcid.org/0009-0004-1265-7226)), fundador de [Lucas Ferraz SEO](https://lucasferrazseo.com), agencia de SEO y GEO con sede en Belo Horizonte, Brasil, que atiende a empresas de todo Brasil y a brasileños con empresa en cualquier país |
| Cómo citar | `Cite this repository` (`CITATION.cff`) |

## Contenido

- [De un vistazo](#de-un-vistazo)
- [Antecedentes](#antecedentes)
- [Cómo funciona](#cómo-funciona)
- [Requisitos](#requisitos)
- [Instalación](#instalación)
- [Uso](#uso)
- [Preguntas frecuentes](#preguntas-frecuentes)
- [Limitaciones](#limitaciones)
- [Metodología](#metodología)
- [Más información](#más-información)
- [Repositorios relacionados](#repositorios-relacionados)
- [Cómo contribuir](#cómo-contribuir)
- [Autor](#autor)
- [Licencia](#licencia)

## Antecedentes

Muchas páginas modernas (SPA, sitios hechos con Lovable, Framer o React sin
renderizado del lado del servidor) se ven completas en el navegador pero
entregan un HTML casi vacío al crawler, porque el contenido solo aparece
después de que se ejecuta JavaScript. Un crawler de IA que no ejecuta
JavaScript ve el armazón vacío, no el sitio que ves tú. `page-to-ai-markdown`
lee la página de la misma forma: descarga el HTML bruto, elimina solo el
ruido de interfaz y muestra lo que realmente queda.

## Cómo funciona

La herramienta descarga la URL, elimina `script`, `style`, `nav`, `header`,
`footer`, `form` y `aside`, además de bloques de ruido comunes (menú, aviso
de cookies, barra lateral, botones para compartir en redes, testimonios), y
convierte el resto a markdown. **No ejecuta JavaScript** a propósito. Ese es
el objetivo de la herramienta, no un defecto.

## Requisitos

- Python 3
- Los paquetes listados en `requirements.txt`:
  - `requests>=2.31`
  - `beautifulsoup4>=4.12`
  - `markdownify>=0.13`
  - `lxml>=5.0`

## Instalación

```bash
git clone https://github.com/LucasFerrazSEO/page-to-ai-markdown.git
cd page-to-ai-markdown
pip install -r requirements.txt
```

## Uso

La herramienta imprime sus mensajes y escribe las claves del frontmatter en
portugués de Brasil.

**1. Apúntala a la URL que quieres probar.**

```bash
python page_to_ai_markdown.py https://exemplo.com/pagina/
```

Por defecto, la herramienta guarda en el directorio actual un archivo `.md`
con el nombre de la URL, con frontmatter (URL, título, meta description,
fecha de descarga, número de palabras).

**2. O imprime directamente en la terminal**, sin guardar un archivo:

```bash
python page_to_ai_markdown.py https://exemplo.com/pagina/ --stdout
```

**3. Lee el número de palabras restantes.** Si un artículo de 1.200 palabras
se convierte en 40 palabras tras la limpieza, es una señal fuerte de que el
contenido real depende de JavaScript y de que un crawler que no ejecuta JS
ve casi nada:

```
pagina.md | Título da Página | 38 palavras restantes
```

**4. Elige el nombre y la ubicación del archivo de salida**, si quieres:

```bash
python page_to_ai_markdown.py https://exemplo.com/pagina/ --out diagnostico.md
```

**5. Usa `--cache-bust`** en sitios detrás de una caché agresiva (LiteSpeed,
Cloudflare) que servirían un HTML antiguo para la URL exacta sin este
parámetro. Añade `?v=<timestamp>` a la URL antes de descargarla:

```bash
python page_to_ai_markdown.py https://exemplo.com/pagina/ --cache-bust
```

## Preguntas frecuentes

**¿page-to-ai-markdown es realmente gratuito?**
Sí. Es de código abierto con licencia MIT.

**¿Sustituye a "Fetch as Google" de Search Console?**
No hace el mismo trabajo. La herramienta de Search Console usa el
renderizador completo de Google (con JavaScript). `page-to-ai-markdown`
muestra a propósito la versión SIN JavaScript, porque esa es la limitación
que muchos crawlers de IA todavía tienen. Los dos diagnósticos se
complementan.

**¿Funciona con cualquier sitio?**
Funciona con cualquier URL pública accesible por HTTP. Un sitio detrás de un
inicio de sesión o de un bloqueo de bots no responderá a la solicitud.

**¿La herramienta modifica el sitio probado?**
No. Solo hace una solicitud GET, como cualquier visitante, y procesa la
respuesta localmente.

## Limitaciones

HTML simple, sin ejecución de JavaScript, a propósito. La eliminación del
ruido es una heurística basada en clases e ids de interfaz comunes. En una
página que no siga patrones comunes, puede quedar algo de ruido residual o
puede cortarse contenido real por error. Trata el resultado como un
diagnóstico, no como una copia fiel del contenido editorial.

## Metodología

Es una generalización de un script de consulta usado internamente en
[lucasferrazseo.com](https://lucasferrazseo.com) para ahorrar tokens al leer
páginas en sesiones de IA. Aquí no tiene reglas específicas de un sitio: los
patrones de ruido que elimina son patrones genéricos de interfaz web.

## Más información

Estas páginas explican el tema con más detalle. Están escritas en portugués de Brasil.

- [Markdown para agentes de IA sem quebrar cache e SEO](https://lucasferraz.com/blog/markdown-para-agentes-de-ia/) (artículo en lucasferraz.com): cómo servir y probar una versión en markdown de una página para agentes de IA sin romper la caché ni el SEO.
- [JavaScript e crawlers de IA e o HTML que cada robô lê](https://lucasferraz.com/blog/javascript-e-crawlers-de-ia/) (artículo en lucasferraz.com): qué crawlers de IA ejecutan JavaScript y cómo probar en el servidor lo que lee cada uno.

## Repositorios relacionados

Otros repositorios de código abierto del mismo autor:

- [ai-bots-list](https://github.com/LucasFerrazSEO/ai-bots-list): Lista versionada de crawlers de IA (búsqueda y entrenamiento) con verificador de robots.txt.
- [llms-txt-lint](https://github.com/LucasFerrazSEO/llms-txt-lint): CLI que valida la estructura de un archivo llms.txt.
- [ai-readiness-check](https://github.com/LucasFerrazSEO/ai-readiness-check): CLI que puntúa la preparación técnica de un sitio para la búsqueda con IA (llms.txt, bots de IA en robots.txt, schema de entidad).
- [ai-crawler-log-parser](https://github.com/LucasFerrazSEO/ai-crawler-log-parser): CLI que clasifica los accesos del log del servidor por bot de IA conocido (GPTBot, ClaudeBot, PerplexityBot y otros).
- [chunk-boundary-lint](https://github.com/LucasFerrazSEO/chunk-boundary-lint): CLI que comprueba si el primer párrafo de cada sección se sostiene solo cuando una IA lo extrae.

## Cómo contribuir

Los reportes de errores y las sugerencias son bienvenidos a través de [GitHub Issues](https://github.com/LucasFerrazSEO/page-to-ai-markdown/issues).

## Autor

[Lucas Ferraz](https://lucasferraz.com) es especialista en SEO, desarrollo de sitios web y Generative Engine Optimization y fundador de [Lucas Ferraz SEO](https://lucasferrazseo.com). ORCID: [0009-0004-1265-7226](https://orcid.org/0009-0004-1265-7226).

## Licencia

MIT. Consulta [LICENSE](LICENSE).
