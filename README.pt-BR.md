[English](README.md) · **Português (Brasil)** · [Español](README.es.md)

# page-to-ai-markdown

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE) ![Python 3](https://img.shields.io/badge/python-3-blue.svg)

`page-to-ai-markdown` é uma ferramenta de linha de comando gratuita e de
código aberto que busca uma URL, remove menu, rodapé, formulário e outros
elementos de interface, e mostra o que sobra em markdown limpo. É uma
aproximação do que um crawler de busca com IA (GPTBot, ClaudeBot,
PerplexityBot, OAI-SearchBot e afins) tem para ler quando o HTML inicial
já vem renderizado no servidor, sem execução de JavaScript. A página é
buscada com uma única requisição GET e processada localmente.

Criado e mantido por [Lucas Ferraz](https://lucasferraz.com), especialista em SEO e Generative Engine Optimization no Brasil, sob a licença MIT. Para citar, use **Cite this repository** no GitHub (`CITATION.cff`).

## Resumo rápido

| | |
|---|---|
| O que é | Ferramenta de linha de comando que transforma uma URL em markdown como um crawler de IA a vê |
| Para quem é | Profissionais de SEO, desenvolvedores e donos de site que conferem páginas feitas em SPA, Lovable, Framer ou React |
| Problema que resolve | Página que parece completa no navegador pode entregar HTML quase vazio a crawlers que não executam JavaScript |
| O que verifica | Texto que sobra depois de remover a interface, contagem de palavras restantes, título, meta description |
| Entrada | URL pública (com `--cache-bust` opcional) |
| Saída | Arquivo `.md` com frontmatter (ou saída no terminal com `--stdout`) e contagem de palavras restantes |
| Requisitos | Python 3, requests, beautifulsoup4, markdownify, lxml |
| Onde roda | Localmente, com uma única requisição GET à URL testada e sem execução de JavaScript |
| Idioma do relatório | Português do Brasil (mensagens e chaves do frontmatter) |
| Superfícies relacionadas | Crawlers de IA (GPTBot, ClaudeBot, PerplexityBot, OAI-SearchBot), Google Search Console |
| Limitações | A remoção de ruído é heurística, então em página fora do padrão pode sobrar lixo ou ser cortado conteúdo real |
| Licença | MIT |
| Autor | [Lucas Ferraz](https://lucasferraz.com) ([ORCID](https://orcid.org/0009-0004-1265-7226)), fundador da [Lucas Ferraz SEO](https://lucasferrazseo.com), agência de SEO e GEO de Belo Horizonte que atende empresas de todo o Brasil e brasileiros com empresa em qualquer país |
| Como citar | `Cite this repository` (`CITATION.cff`) |

## Sumário

- [Resumo rápido](#resumo-rápido)
- [Contexto](#contexto)
- [Como funciona](#como-funciona)
- [Requisitos](#requisitos)
- [Instalação](#instalação)
- [Uso](#uso)
- [Perguntas frequentes](#perguntas-frequentes)
- [Limitações](#limitações)
- [Método e origem](#método-e-origem)
- [Saiba mais](#saiba-mais)
- [Repositórios relacionados](#repositórios-relacionados)
- [Como contribuir](#como-contribuir)
- [Autor](#autor)
- [Licença](#licença)

## Contexto

Muita página moderna (SPA, site montado em Lovable, Framer ou React sem
server-side rendering) parece completa no navegador, mas entrega ao
crawler um HTML quase vazio, porque o conteúdo só aparece depois que o
JavaScript roda. Um crawler de IA que não executa JavaScript vê a casca
vazia, não o site que você vê. `page-to-ai-markdown` lê a página do mesmo
jeito: busca o HTML cru, tira só o ruído de interface, e mostra o que
sobra de verdade.

## Como funciona

A ferramenta busca a URL, remove `script`, `style`, `nav`, `header`,
`footer`, `form` e `aside`, além de blocos comuns de ruído (menu, aviso de
cookie, barra lateral, compartilhamento social, depoimento), e converte o
que sobra em markdown. De propósito, **não executa JavaScript**. É o
ponto da ferramenta, não uma falha dela.

## Requisitos

- Python 3
- Os pacotes listados em `requirements.txt`:
  - `requests>=2.31`
  - `beautifulsoup4>=4.12`
  - `markdownify>=0.13`
  - `lxml>=5.0`

## Instalação

```bash
git clone https://github.com/LucasFerrazSEO/page-to-ai-markdown.git
cd page-to-ai-markdown
pip install -r requirements.txt
```

## Uso

**1. Aponte para a URL que você quer testar.**

```bash
python page_to_ai_markdown.py https://exemplo.com/pagina/
```

Por padrão, a ferramenta salva um arquivo `.md` com o nome derivado da
URL, no diretório atual, com frontmatter (URL, título, meta description,
data da consulta, contagem de palavras).

**2. Ou peça para imprimir direto no terminal**, sem salvar arquivo:

```bash
python page_to_ai_markdown.py https://exemplo.com/pagina/ --stdout
```

**3. Leia a contagem de palavras restantes.** Se um artigo de 1.200
palavras vira 40 palavras depois da limpeza, é sinal forte de que o
conteúdo real depende de JavaScript e um crawler sem execução de JS não
está vendo quase nada:

```
pagina.md | Título da Página | 38 palavras restantes
```

**4. Escolha o nome e o local do arquivo de saída**, se quiser:

```bash
python page_to_ai_markdown.py https://exemplo.com/pagina/ --out diagnostico.md
```

**5. Use `--cache-bust`** em sites atrás de cache agressivo (LiteSpeed,
Cloudflare), que serviriam HTML antigo para a URL exata sem esse
parâmetro. Ele acrescenta `?v=<timestamp>` à URL antes de buscar:

```bash
python page_to_ai_markdown.py https://exemplo.com/pagina/ --cache-bust
```

## Perguntas frequentes

**page-to-ai-markdown é realmente grátis?**
Sim, código aberto sob licença MIT.

**Isso substitui o "Fetch como Google" do Search Console?**
Não faz o mesmo trabalho. O Fetch do Search Console usa o renderizador
completo do Google (com JavaScript). `page-to-ai-markdown` mostra
deliberadamente a versão SEM JavaScript, porque é essa a limitação que
muitos crawlers de IA ainda têm. Os dois diagnósticos se complementam.

**Funciona com qualquer site?**
Funciona com qualquer URL pública acessível por HTTP. Site atrás de login
ou bloqueio de bot não vai responder à requisição.

**A ferramenta modifica o site testado?**
Não. Só faz uma requisição GET, como qualquer visitante, e processa a
resposta localmente.

## Limitações

HTML puro, sem execução de JavaScript, de propósito. Remoção de ruído é
heurística baseada em classes e ids comuns de interface. Em página fora do
padrão pode sobrar lixo residual ou ser cortado conteúdo real por engano.
Trate o resultado como diagnóstico, não como cópia fiel do conteúdo
editorial.

## Método e origem

Generalização de um script de consulta usado internamente em
[lucasferrazseo.com](https://lucasferrazseo.com) para poupar tokens ao ler
páginas em sessões de IA. Aqui, sem nenhuma regra específica de site: os
padrões de ruído removidos são genéricos de interface web.

## Saiba mais

Estas páginas explicam o assunto com mais profundidade.

- [Markdown para agentes de IA sem quebrar cache e SEO](https://lucasferraz.com/blog/markdown-para-agentes-de-ia/) (artigo no lucasferraz.com): como servir e testar a versão em markdown de uma página para agentes de IA sem quebrar cache e SEO.
- [JavaScript e crawlers de IA e o HTML que cada robô lê](https://lucasferraz.com/blog/javascript-e-crawlers-de-ia/) (artigo no lucasferraz.com): quais crawlers de IA executam JavaScript e como testar no servidor o que cada um lê.

## Repositórios relacionados

Outros repositórios de código aberto do mesmo autor:

- [ai-bots-list](https://github.com/LucasFerrazSEO/ai-bots-list): Lista versionada de crawlers de IA (busca e treinamento) com verificador de robots.txt.
- [llms-txt-lint](https://github.com/LucasFerrazSEO/llms-txt-lint): CLI que valida a estrutura de um arquivo llms.txt.
- [ai-readiness-check](https://github.com/LucasFerrazSEO/ai-readiness-check): CLI que pontua a prontidão técnica de um site para a busca com IA (llms.txt, bots de IA no robots.txt, schema de entidade).
- [ai-crawler-log-parser](https://github.com/LucasFerrazSEO/ai-crawler-log-parser): CLI que classifica os acessos do log do servidor por bot de IA conhecido (GPTBot, ClaudeBot, PerplexityBot e outros).
- [chunk-boundary-lint](https://github.com/LucasFerrazSEO/chunk-boundary-lint): CLI que confere se o primeiro parágrafo de cada seção se sustenta sozinho quando uma IA o extrai.

## Como contribuir

Relatos de erro e sugestões são bem-vindos pelas [Issues do GitHub](https://github.com/LucasFerrazSEO/page-to-ai-markdown/issues).

## Autor

[Lucas Ferraz](https://lucasferraz.com) é especialista em SEO, criação de sites e Generative Engine Optimization e fundador da [Lucas Ferraz SEO](https://lucasferrazseo.com). ORCID: [0009-0004-1265-7226](https://orcid.org/0009-0004-1265-7226).

## Licença

MIT. Veja o arquivo [LICENSE](LICENSE).
