# MAZORA RUN — Indie Pixel Art Maze

Jogue agora: **[https://allyxzs.github.io/mazora-run/](https://allyxzs.github.io/mazora-run/)**

![Demo da gameplay de Mazora Run](assets/demo.gif)

Labirinto pixel art com 30 fases em 7 biomas, validadas por auditoria BFS, com a protagonista Anny em sprites originais.

## Gameplay

| Menu | Fase | Vitória | Loja |
| --- | --- | --- | --- |
| ![Menu inicial com o retrato da Anny](assets/print-menu.png) | ![Anny no labirinto da fase 1](assets/print-gameplay.png) | ![Tela de vitória com a expressão feliz da Anny](assets/print-vitoria.png) | ![Loja de personagens com o mini-sprite da Anny Clássica](assets/print-loja.png) |

![Seleção de fases com o melhor tempo da fase 1](assets/print-fases.png)

*Seleção de fases — o melhor tempo de cada fase fica salvo no card.*

## Mundo 2 — Além do Abismo 🌿✨

Depois do Abismo de Mazora (fase 20), a Anny atravessa o pântano e sobe até o Jardim Celeste. São **10 fases novas (21–30) em 2 biomas novos**, com zigue-zagues mais longos, portas com chave, pisos que desmancham, espinhos, lasers, serras e pedras como paradas.

| Pântano Venenoso — fase 21 | Jardim Celeste — fase 30 |
| --- | --- |
| ![Anny no Pântano Venenoso, fase 21](assets/print-gameplay.png) | ![Anny no Jardim Celeste, fase 30, com a chave do portal](assets/print-celeste-f30.png) |

- **Pântano Venenoso (fases 21–25):** Margem do Pântano, Bolhas Venenosas (espinhos), Chave do Brejo (porta com chave), Trilha que Desmancha (pisos `F`) e Coração do Pântano (tudo junto).
- **Jardim Celeste (fases 26–30):** Escadaria das Estrelas (lasers), Espelhos da Aurora (pedras), Serra Celeste (serras), Guardião do Portal e o final **Portal da Aurora**.
- **Final:** ao vencer a fase 30, a tela mostra **✨ VOCÊ ZEROU O MAZORA RUN! ✨**.

![Tela de vitória ao zerar o jogo na fase 30](assets/print-vitoria-zerou.png)

*Quem já tinha zerado as 20 fases originais abre a fase 21 automaticamente — é só abrir a seleção de fases.*

## Funcionalidades

- **30 Fases em 7 Biomas:** Ruínas Antigas, Cavernas de Cristais, Templo Esquecido, Fortaleza Sombria, Labirinto Tecnológico, Pântano Venenoso e Jardim Celeste.
- **Auditoria BFS Integrada (`MazeAuditorBFS`):** Todas as 20 fases são validadas sobre o grafo real `(x, y, hasKey)`, incluindo rota visual (`H`) e Bot Auto-Play (`B`).
- **Melhor tempo por fase ⏱:** cronômetro ao vivo no HUD (pausa junto com o jogo), recorde salvo por fase e exibido na tela de vitória (🏆 Novo recorde!) e na seleção de fases. O Bot Auto-Play não grava recorde — só contam as vitórias jogadas por você.
- **Controles:** Setas / `WASD` no PC, gestos de deslizar (Swipe contínuo) no celular e D-Pad opcional nas Configurações.
- **Zero Dependências:** Funciona diretamente no navegador e no GitHub Pages sem build.

## Protagonista com Sprites Originais

A Anny agora é desenhada com os sprites originais da personagem, embutidos no próprio `index.html` (atlas único em base64 — o jogo continua sendo um único arquivo, sem dependências):

- **4 direções:** frente, perfil direito, costas e perfil esquerdo — ela vira para o lado que anda.
- **Animação de corrida:** 4 frames de corrida + frame de dash com linhas de velocidade no início de cada movimento.
- **Expressões:** retrato da Anny no menu inicial, expressão feliz na tela de vitória e expressão surpresa na tela de derrota.
- **Loja:** a skin **Anny Clássica** exibe o sprite original; as outras skins continuam com o desenho procedural colorido de antes.

Paleta da personagem (limpeza v2: fragmentos brancos removidos do contorno e da corrida, sem alterar a arte): `#332137` (cabelo) • `#99293f` (laço e mecha) • `#815667` (manto) • `#eaa886` (pele) • `#edd8c3` (detalhes claros).
