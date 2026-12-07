
## Como Publicar no GitHub Pages

1. Extraia os arquivos na raiz do repositório `mazora-run` (`index.html`, `README.md`, `.gitignore`, `LICENSE`).
2. Faça commit e push na branch `main`:

   ```bash
   git add .
   git commit -m "Fix viewport canvas sizing v1.1"
   git push origin main
   ```

3. Acesse [https://allyxzs.github.io/mazora-run/](https://allyxzs.github.io/mazora-run/) (pressione `Ctrl + Shift + R` para limpar o cache).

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
