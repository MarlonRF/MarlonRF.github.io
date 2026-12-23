# Contexto do projeto

> **Atualizado em:** 2026-12-23
> **Base adotada:** base-projetos 0.2.0

Este documento descreve a pilha, a estrutura real, os comandos de validação e as armadilhas do site Jekyll. A finalidade e o público estão no [README](README.md).

## Stack e ambiente

| Componente | Escolha e versão | Fonte ou motivo |
|---|---|---|
| Gerador do site | Jekyll (versão não fixada no Gemfile) | Gemfile |
| Tema | jekyll-theme-chirpy `~> 7.0`, `>= 7.0.1` | Gemfile, `_config.yml` (`theme:`) |
| Checagem de HTML | html-proofer `~> 5.0`, no grupo `test` do Gemfile | Gemfile |
| Ruby no CI | 3.3 | .github/workflows/pages-deploy.yml |
| Idioma do site | pt-br | _config.yml (`lang:`) |
| Publicação | GitHub Pages via GitHub Actions, em push para `main` ou `master` | .github/workflows/pages-deploy.yml |
| Submódulo de assets | `assets/lib` (chirpy-static-assets) | .gitmodules |
| Dependências travadas | Gemfile.lock existe na pasta | Gemfile.lock (ver armadilhas) |

## Estrutura real

- `_config.yml`: configuração do site (título, URL, autor, links sociais).
- `_data/`: `contact.yml` e `share.yml`, dados usados pelo tema.
- `_plugins/posts-lastmod-hook.rb`: plugin que lê a data de última alteração de cada post pelo histórico git.
- `_posts/`: quatro posts publicados (`2024-01-08-hello.md`, `2024-01-09-curriculum vitæ.md`, `2024-01-10-portifolio.md`, `2024-07-16-record_linkage.md`) e `template.md`, modelo para novos posts.
- `_tabs/`: páginas de abas do menu (sobre, arquivos, categorias, tags, portfólio, currículo completo).
- `assets/`: imagens, favicons e figuras. `assets/lib` é o submódulo do tema, sem arquivos na árvore lida.
- `index.html`: página inicial.
- `teste_html.rb`: script de checagem do HTML gerado em `_site/`, com html-proofer.
- `Instruções.md`: passos de instalação local em Windows (Ruby, Jekyll, bundle).
- `_site/`: saída gerada pelo Jekyll, já presente na pasta. Não é fonte; está no `.gitignore`.
- `.jekyll-cache/`: cache do Jekyll, também no `.gitignore`.

## Execução e verificações

| Finalidade | Comando e diretório | Pré-requisitos | Estado, data e resultado |
|---|---|---|---|
| Instalar dependências | `bundle install` na raiz | Ruby, Bundler | não executado |
| Servir o site localmente | `bundle exec jekyll serve` na raiz | Dependências instaladas | não executado |
| Gerar o site (como no CI) | `JEKYLL_ENV=production bundle exec jekyll b -d _site` na raiz | Dependências instaladas | não executado |
| Checar o HTML gerado (como no CI) | `bundle exec htmlproofer _site --disable-external --ignore-urls ...` na raiz | `_site` gerado | não executado |
| Checar o HTML com o script local | `ruby teste_html.rb` na raiz | Gem html-proofer e `_site` gerado | não executado |

O CI roda o build e o htmlproofer em `ubuntu-latest` e publica `_site` no GitHub Pages.

## Contratos e restrições

- A URL pública está em `_config.yml` (`url:`): `https://marlonrf.github.io/`.
- O CI usa `fetch-depth: 0`, porque o plugin de data de alteração precisa do histórico git completo.
- Não há contrato de dados externo: o site é conteúdo estático, sem API.

## Armadilhas verificadas

| Armadilha | Efeito observado | Como evitar | Evidência e data |
|---|---|---|---|
| O plugin `posts-lastmod-hook.rb` chama `git rev-list` e `git log` | não verificado | Manter o histórico git completo no build, como o CI faz com `fetch-depth: 0` | _plugins/posts-lastmod-hook.rb e pages-deploy.yml (sem data no arquivo) |
| O workflow tem `submodules: true` comentado, mas o tema depende de `assets/lib` | não verificado (a pasta `assets/lib` está vazia na árvore lida) | Antes de confiar no build do CI, conferir se o submódulo é baixado | .gitmodules e pages-deploy.yml (sem data no arquivo) |
| `Gemfile.lock` está listado no `.gitignore`, mas o arquivo existe na pasta | não verificado | Decidir se o lock entra no controle de versão e ajustar o `.gitignore` | .gitignore e listagem da pasta, 2026-12-23 |

## Exceções às diretrizes

| Regra padrão | Exceção e motivo | Origem da decisão |
|---|---|---|
| Nenhuma registrada | — | — |

## Destinos dos registros

Não há pasta de decisões, handoff nem planos neste projeto. Se for preciso registrar algo, o registro será criado sob demanda.
