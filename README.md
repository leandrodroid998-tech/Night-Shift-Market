# NIGHT SHIFT MARKET

Jogo de terror em HTML5 (canvas) para celular e PC. Você é o caixa da madrugada do **Mercado 24H Boa-Hora**.
Atenda os clientes, siga o **manual** para descobrir quem não é humano e... resolva do jeito certo.

Sem dependências, sem build, sem arquivos de áudio (tudo é sintetizado via WebAudio).

## Como jogar
Abra `index.html` no navegador (funciona direto do disco) ou publique no **GitHub Pages**
(Settings → Pages → Deploy from a branch → `main` / root).

## Estrutura
```
index.html          página e ordem de carregamento dos scripts
css/                base.css (jogo/UI) · menu.css (menu inicial)
js/core/            util · audio · icons (gerado) · options
js/data/            items · rules (manual) · customers (clientes e noites)
js/render/          sprite · face · scene · street · customer · counter · monster · cams · shotgun · fx
js/menu/            scene (cena do menu) · ui (botões, opções)
js/game/            state · ui · rules · flow · final · update · render · main
assets/img/         logo.png · items/*.svg · ui/*.svg
tools/make_art.py   gera os SVGs e js/core/icons.js
```
Os scripts são clássicos (sem ES modules) e compartilham escopo global, então **a ordem em `index.html` importa**.

## Editar a arte
Edite `tools/make_art.py` e rode `python3 tools/make_art.py`: regenera `assets/img/*` e `js/core/icons.js`
(versão embutida, que permite abrir o jogo por `file://`).

## Dicas
Em celular lento, ative **Opções → Modo desempenho** (também liga sozinho se o jogo ficar pesado).
