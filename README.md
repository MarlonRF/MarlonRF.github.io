# MarlonRF.github.io

Página pessoal de Marlon Faria, publicada em <https://marlonrf.github.io>.

Feita com [Jekyll](https://jekyllrb.com) e o tema
[Chirpy](https://github.com/cotes2020/jekyll-theme-chirpy), e servida pelo
GitHub Pages.

## O que tem aqui

| Caminho | O que é |
|---|---|
| `_config.yml` | Configuração do site: título, idioma, redes, análise de acesso |
| `_data/` | Dados do tema: contatos (`contact.yml`) e opções de compartilhamento (`share.yml`) |
| `_posts/` | As publicações, em Markdown, uma por arquivo |
| `_tabs/` | As abas fixas do menu |
| `assets/` | Imagens e arquivos estáticos. `assets/lib` é um submódulo do tema |
| `_plugins/` | Extensão em Ruby que marca a data de última alteração de cada publicação a partir do histórico do Git |
| `Gemfile` | Dependências Ruby |
| `.github/workflows/pages-deploy.yml` | Constrói e publica o site a cada envio |
| `Instruções.md` | Anotações próprias sobre como mexer no site |

## Como rodar no seu computador

Precisa de Ruby e Bundler.

```bash
git clone --recurse-submodules https://github.com/MarlonRF/MarlonRF.github.io.git
cd MarlonRF.github.io
bundle install
bundle exec jekyll serve
```

O site fica em `http://127.0.0.1:4000`.

**O `--recurse-submodules` importa.** O tema vem em `assets/lib` como submódulo;
sem ele a pasta fica vazia e o site sai sem estilo.

## Como publicar

Não há passo manual: o fluxo em `.github/workflows/pages-deploy.yml` constrói e
publica sozinho a cada envio para o branch principal.

## Cuidado conhecido

A extensão `_plugins/posts-lastmod-hook.rb` lê o histórico do Git para datar as
publicações. Num clone raso (`--depth 1`) ela não encontra o histórico e as
datas saem erradas.

O contexto técnico está no [CONTEXTO](CONTEXTO.md) e as diretrizes de trabalho
no [AGENTS](AGENTS.md).
