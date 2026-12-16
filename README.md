# Escolha o jogo

Site estático com quatro jogos em HTML5, CSS e JavaScript (Canvas 2D), pronto para hospedar no GitHub Pages.

## Estrutura

- `index.html` — página principal com o menu e os quatro jogos embutidos (arquivo único, funciona offline)
- `assets/jogo-orcs.html` — Defenda o Castelo! (arqueiros contra orcs)
- `assets/jogo-polvora.html` — Defesa do Castelo — Pólvora e Fogo (mosqueteiros)
- `assets/jogo-ebano.html` — Corrida do Esquadrão (estilo Ébano)
- `assets/jogo-corrida.html` — Corrida nas Alturas (carrinho em pista suspensa)

O CSS e o JavaScript de cada jogo estão dentro do próprio arquivo HTML, e as imagens dos sprites/cenários estão embutidas nos arquivos. Não precisa de servidor, banco de dados nem instalação. O `index.html` não busca nenhum arquivo externo: é só copiar e abrir no navegador, mesmo sem internet.

## Publicar no GitHub Pages

1. Crie um repositório no GitHub.
2. Envie o `index.html`, a pasta `assets` e este `README.md` para a raiz do repositório.
3. No repositório, abra **Settings > Pages**.
4. Em **Build and deployment**, escolha **Deploy from a branch**, a branch `main` e a pasta `/ (root)`.
5. Salve e aguarde o GitHub mostrar o endereço do site.

Também dá para testar localmente abrindo o `index.html` no navegador.
