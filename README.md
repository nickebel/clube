# Clube do Blefe — jogo da família

Jogo presencial para 3 a 10 pessoas, usando um único aparelho que passa de mão em mão.

## Arquivos do projeto

- `index.html`: jogo completo, com cadastro, perguntas secretas, respostas, debate, votação, revelação e placar.
- `clube-do-blefe-design.css`: acabamento visual vintage carregado automaticamente pelo HTML.
- `.github/workflows/pages.yml`: publicação automática no GitHub Pages a cada atualização da branch `main`.
- `clube-do-blefe-design.zip`: pacote de arquivos de design.

## Ativar a publicação

1. Abra **Settings** deste repositório.
2. Entre em **Pages**.
3. Em **Build and deployment → Source**, selecione **GitHub Actions**.
4. Volte à aba **Actions** e acompanhe o fluxo **Publish Clube do Blefe**. A URL publicada será `https://nickebel.github.io/clube/`.

O HTML já carrega `clube-do-blefe-design.css`; mantenha os dois arquivos na raiz.

## O jogo

O jogo mantém os três mascotes em SVG, banco de perguntas, perguntas personalizadas, distribuição de papéis, coleta de respostas, votação secreta, cálculo de pontos, efeitos sonoros e confetes. A partida fica na memória da página e é reiniciada ao recarregar o navegador.
