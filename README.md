# Spider-Man: Um Novo Dia

Landing page promocional interativa feita em HTML, CSS e JavaScript puro, guiada por rolagem com GSAP. O projeto reproduz a experiência de apresentação de um lançamento cinematográfico com sequência de frames em `<canvas>`, revelação do trailer por máscara e galeria animada de elenco.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![GSAP](https://img.shields.io/badge/GSAP_3.13-88CE02?style=flat-square&logo=greensock&logoColor=black)

**Demo ao vivo:** https://spider-man-um-novo-dia.vercel.app/

## Preview

<!-- Substitua a imagem abaixo por um GIF ou captura da página em execução quando quiser -->
![Preview de Spider-Man: Um Novo Dia](assets/og-image.jpg)

## Funcionalidades

- **Hero em 2 atos (pinnada no scroll):**
  - **Ato 1:** sequência de frames desenhada em `<canvas>` com interpolação por crossfade entre quadros vizinhos, sincronizada com a troca de três parágrafos de sinopse letra a letra em ordem aleatória (`SplitText`). No desktop, a cor do texto e a inversão do selo circular mudam conforme o fundo escurece.
  - **Ato 2:** abertura progressiva de uma máscara preta que parte do centro (desktop) ou da divisória entre título e sinopse (retrato), empurrando os textos para fora da área do vídeo enquanto revela o trailer sem distorção.
- **Player de vídeo customizado:** alterna entre modo prévia (mudo, em loop e com overlay) e modo reprodução (reinicia em `0:00`, com áudio e barra de controles). Inclui play/pause, barra de progresso arrastável e acessível por teclado (`ArrowLeft`/`ArrowRight` avançam ou recuam 5s e `Espaço` pausa/retoma), contador de tempo, mute/unmute e tela cheia.
- **Seção Elenco:** apresentação pinnada dos seis integrantes do elenco (Tom Holland, Zendaya, Sadie Sink, Jacob Batalon, Jon Bernthal e Mark Ruffalo). A cada transição, a foto é revelada de cima para baixo, nome e personagem fazem crossfade vertical e a barra lateral com o ícone da aranha acompanha o item ativo.
- **Navegação sincronizada:** os links `TRAILER` e `VER ELENCO` usam `ScrollSmoother` para navegar diretamente até o final da timeline do Hero (onde o trailer está aberto) ou até a seção `#elenco`, com fallback nativo no modo estático.

## Destaques Técnicos e Performance

- **Escala proporcional baseada em Figma (`1920 × 1080`):** no desktop, as medidas seguem a variável `--u: calc(100cqw / 1920)`, mantendo a proporção do layout original em diferentes larguras de monitor. Em telas estreitas, textos e alvos de toque migram para `rem` (mínimo de 44px de altura nos botões de navegação).
- **Três modos coordenados entre CSS e JS:**
  - **Desktop (`> 700px`):** coreografia horizontal com recorte SVG normalizado (`clipPathUnits="objectBoundingBox"`).
  - **Retrato (`<= 700px`):** mantém as timelines pinnadas adaptadas ao eixo vertical (`100svh` com `ScrollTrigger.config({ ignoreMobileResize: true })` e reordenação do elenco via `display: contents`). Ao girar o aparelho, o layout e as timelines são remontados sem recarregar a página, limpando estilos inline gerados pelo GSAP.
  - **Estático (`prefers-reduced-motion: reduce`):** desativa `ScrollSmoother`, pins e scrubs, exibindo as sinopses em sequência, o trailer pronto em fluxo normal e o elenco em grade.
- **Carregamento sob demanda do trailer:** o elemento `<video>` usa `preload="metadata"` sem `autoplay`. O arquivo `assets/trailer.mp4` (~17,5 MB) só começa a ser carregado quando o scroll se aproxima da abertura do Ato 2 e é desarmado ao sair da seção, evitando consumo desnecessário de dados móveis.
- **Sequência de frames otimizada por dispositivo:** o `<canvas>` seleciona automaticamente entre 59 frames Full HD (`assets/frames/`) para telas maiores e um conjunto reduzido de 30 frames (`assets/frames-mobile/`) quando `Math.min(screen.width, screen.height) <= 700`, preservando fluidez via crossfade entre quadros e usando `<link rel="preload">` condicional com `media` no `<head>`.

## Stack Utilizada

- **HTML5:** estrutura semântica, `<canvas>` 2D, `<video>`, SVG inline (`<clipPath>`) e metadados Open Graph / Twitter Card.
- **CSS3:** Custom Properties, Container Query Units (`cqw`), `svh`/`dvh`, `display: contents`, `backdrop-filter`, `mix-blend-mode` e media queries de largura e movimento reduzido.
- **JavaScript Vanilla (ES6+):** controle de estado dos modos, renderização do canvas, timelines e player de vídeo sem frameworks ou bundlers.
- **GSAP 3.13.0 (via CDN jsDelivr):** `gsap`, `ScrollTrigger`, `ScrollSmoother` e `SplitText`.
- **Tipografia:** `Poppins` (Google Fonts) e `Good Times` (`assets/good-times.otf`).

## Estrutura do Projeto

```text
.
├── assets/
│   ├── elenco/                # Fotos do elenco (img1.webp a img6.webp)
│   ├── frames/                # Sequência desktop (59 frames JPEG)
│   ├── frames-mobile/         # Sequência leve para mobile (30 frames JPEG)
│   ├── aranha-indicador.svg
│   ├── bg.webp
│   ├── good-times.otf
│   ├── logotipo-aranha.svg
│   ├── logotipo-marvel.svg
│   ├── mao-homem-aranha.svg
│   ├── og-image.jpg
│   ├── texto-circular.svg
│   ├── titulo-spider-man.svg
│   └── trailer.mp4
├── index.html
├── main.js
├── style.css
├── .gitignore
└── README.md
```

## Como Rodar Localmente

O projeto não usa `npm`, bundler nem etapa de compilação. Para rodar localmente, clone o repositório e sirva a pasta raiz com qualquer servidor HTTP estático (evite abrir `index.html` diretamente via `file://`, pois navegadores aplicam restrições de segurança a fontes locais, mídia e manipulação de `<canvas>`).

```bash
git clone https://github.com/lemesguilherme/spider-man-um-novo-dia.git
cd spider-man-um-novo-dia
```

Escolha uma das opções abaixo para iniciar o servidor local:

- **VS Code Live Server:** abra a pasta no VS Code e clique em **Go Live** no `index.html`.
- **Node.js (sem instalar dependências):**
  ```bash
  npx serve .
  ```
- **Python 3:**
  ```bash
  python -m http.server 8000
  ```

Depois, acesse o endereço exibido no terminal (por exemplo, `http://localhost:8000`).

## Deploy

Por ser um site 100% estático sem etapa de build, a raiz do repositório é publicada diretamente na Vercel. Caso o projeto passe a usar um domínio próprio, basta atualizar as quatro URLs absolutas de `canonical`, Open Graph e Twitter Card no `<head>` do `index.html`.

## Aviso Legal

Este é um projeto conceitual desenvolvido exclusivamente para fins de estudo e portfólio, sem fins comerciais. Spider-Man, Marvel e todos os personagens, marcas e materiais visuais relacionados pertencem aos seus respectivos detentores de direitos autorais (Marvel Entertainment / Sony Pictures).
