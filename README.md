# MAZORA RUN — Indie Pixel Art Maze

Jogue agora: **[https://allyxzs.github.io/mazora-run/](https://allyxzs.github.io/mazora-run/)**

![Demo da gameplay de Mazora Run](assets/demo.gif)

Labirinto pixel art com 20 fases em 5 biomas, validadas por auditoria BFS, com a protagonista Mazora em sprites originais.

## Gameplay

| Menu | Fase | Vitória | Loja |
| --- | --- | --- | --- |
| ![Menu inicial com o retrato da Mazora](assets/print-menu.png) | ![Mazora no labirinto da fase 1](assets/print-gameplay.png) | ![Tela de vitória com a expressão feliz da Mazora](assets/print-vitoria.png) | ![Loja de personagens com o mini-sprite da Mazora Clássica](assets/print-loja.png) |

## Funcionalidades

- **20 Fases em 5 Biomas:** Ruínas Antigas, Cavernas de Cristais, Templo Esquecido, Fortaleza Sombria e Labirinto Tecnológico.
- **Auditoria BFS Integrada (`MazeAuditorBFS`):** Todas as 20 fases são validadas sobre o grafo real `(x, y, hasKey)`, incluindo rota visual (`H`) e Bot Auto-Play (`B`).
- **Controles:** Setas / `WASD` no PC, gestos de deslizar (Swipe contínuo) no celular e D-Pad opcional nas Configurações.
- **Zero Dependências:** Funciona diretamente no navegador e no GitHub Pages sem build.

## Protagonista com Sprites Originais

A Mazora agora é desenhada com os sprites originais da personagem, embutidos no próprio `index.html` (atlas único em base64 — o jogo continua sendo um único arquivo, sem dependências):

- **4 direções:** frente, perfil direito, costas e perfil esquerdo — ela vira para o lado que anda.
- **Animação de corrida:** 4 frames de corrida + frame de dash com linhas de velocidade no início de cada movimento.
- **Expressões:** retrato da Mazora no menu inicial, expressão feliz na tela de vitória e expressão surpresa na tela de derrota.
- **Loja:** a skin **Mazora Clássica** exibe o sprite original; as outras skins continuam com o desenho procedural colorido de antes.

Paleta da personagem: `#332137` (cabelo) • `#99293f` (laço e mecha) • `#815667` (manto) • `#eaa886` (pele) • `#edd8c3` (detalhes claros).
