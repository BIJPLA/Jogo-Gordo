# 🎉 NÃO VALE! — Party Game

Jogo de palavras proibidas, original e gratuito, em HTML/CSS/JavaScript, sem servidor, sem contas e sem dependências de build.

## Funcionalidades
- 200 cartas originais, cada uma com 5 palavras proibidas (1.000 termos).
- 6 categorias temáticas + Misto.
- Cronômetro de 2 minutos, iniciar e pausar. Cada nova carta zera o cronômetro e o deixa pausado.
- Acertou, Passar e Proibida com placar e troca automática de carta.
- Cartas embaralhadas, sem repetição até esgotar o baralho selecionado.
- Sons sintetizados com Web Audio API (sem arquivos externos), confetes, animações e layout responsivo.
- Funciona sem internet após carregar os arquivos (a fonte Google tem fallback local).

## Publicar no GitHub Pages
1. Crie um repositório no GitHub, por exemplo `nao-vale`.
2. Envie os arquivos desta pasta **para a raiz do repositório** (não envie o ZIP fechado).
3. Em **Settings > Pages > Build and deployment**, escolha **Deploy from a branch**, branch `main`, pasta `/ (root)` e salve.
4. O jogo ficará em `https://SEU-USUARIO.github.io/nao-vale/` quando o GitHub finalizar a publicação.

## Arquivos
- `index.html`: interface
- `style.css`: visual e responsividade
- `app.js`: mecânica, cronômetro e efeitos
- `cards.js`: cartas embutidas para abrir diretamente via `file://`
- `cards.json`: banco editável de cartas (fonte para manutenção)

**Observação:** `cards.js` e `cards.json` contêm o mesmo conjunto. Para alterar cartas, atualize os dois ou gere novamente o JS com `window.GAME_CARDS = ...;`.

## Como jogar online
Publique a página e envie o link. Esta versão funciona como um baralho digital compartilhável: cada pessoa pode abrir a página, mas **não há salas multiplayer nem sincronização automática entre dispositivos**. Para jogar remotamente, use uma chamada de voz e um jogador como narrador.

Projeto independente inspirado na mecânica de jogos de palavras proibidas; não afiliado aos criadores de jogos comerciais.
