# Clube do Blefe — jogo da família

**Desenha. Chuta. Acerta.**

Jogo presencial para 3 a 10 pessoas, usando um único aparelho que passa de mão em mão.

## Direção visual

A interface foi reconstruída a partir da linguagem visual do projeto **Riscou!**: composição editorial, barra superior clara com contorno, tipografia arredondada, texturas discretas, cartões coloridos e sombras deslocadas. A paleta foi adaptada ao cartaz dos mascotes, com café, creme, mostarda, coral e verde-sálvia.

O layout se adapta a computador, tablet e celular. Os três mascotes originais em SVG permanecem no código e podem ser escolhidos no cadastro.

## Arquivos

- `index.html`: telas, mascotes, regras, perguntas e mecânicas do jogo.
- `clube-do-blefe-design.css`: sistema visual responsivo carregado automaticamente pelo HTML.
- `INTEGRAR-DESIGN-CLUBE-DO-BLEFE.txt`: nota sobre a integração do CSS.

## Publicação

O GitHub Pages publica a branch `main` pela raiz do projeto:

https://nickebel.github.io/clube/

Mantenha `index.html` e `clube-do-blefe-design.css` na raiz do repositório.

## Funcionalidades

- Cadastro de 3 a 10 jogadores e seleção de mascote.
- Sorteio de um Espião por rodada.
- Perguntas secretas diferentes para detetives e Espião.
- Respostas individuais, debate e votação secreta.
- Revelação do Espião e pontuação acumulada.
- Banco de perguntas padrão e perguntas personalizadas.
- Efeitos sonoros e confetes na revelação.

A partida fica na memória da página e reinicia ao recarregar o navegador.
