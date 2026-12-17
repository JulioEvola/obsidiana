# Sala Obsidiana

Uma sala em 3D que também pode ser explorada em arte ASCII. A visita começa no modo Normal. O botão **Preparando a sala** mostra o avanço da leitura das texturas, da montagem do cenário e da primeira renderização. Ao chegar a 100%, ele vira o único controle visível, **Normal / ASCII**. A câmera, o zoom e o momento do ciclo são mantidos na troca.

## Publicar no GitHub Pages

1. Extraia o ZIP. Envie o conteúdo extraído para a raiz do repositório, com `index.html`, `sala.js`, `sala.css` e a pasta `media` lado a lado. Mantenha os nomes e as letras minúsculas.
2. No repositório, abra **Settings → Pages**. Em **Build and deployment**, escolha **Deploy from a branch**.
3. Escolha a branch para a qual enviou os arquivos, por exemplo `main`, selecione **/ (root)** e clique em **Save**.
4. Quando a publicação terminar, abra o endereço informado na página **Pages**.

Os caminhos são relativos e funcionam também em `https://usuario.github.io/repositorio/`. Todos os recursos necessários estão no pacote. A página dispensa compilação, serviços externos e chaves de acesso.

[Guia do GitHub Pages em português](https://docs.github.com/pt/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

## Explorar a sala

- **Olhar ao redor** — Arraste com o mouse ou com um dedo.
- **Andar** — Deslize com dois dedos no interior da sala ou use W, A, S e D. As setas esquerda e direita giram a câmera. Q e E ajustam a inclinação.
- **Aproximar** — Faça o gesto de pinça ou use a roda do mouse.
- **Mudar de vista** — Dê dois toques ou dois cliques na cena. As teclas 1 a 6 selecionam, em ordem, sala, mesa, incensário, maquete, planta e teto. R retorna à entrada.
- **Trocar de modo** — Use o botão no canto superior direito ou a tecla M.
- **Ouvir o ambiente** — Toque ou clique na cena para iniciar o áudio. Mantenha o dedo parado sobre a cena por cerca de um segundo ou use V para silenciar e reativar o som.
- **Pausar a atmosfera** — Com a cena em foco, use a barra de espaço. O som é controlado separadamente.
- **Guardar uma vista** — G salva uma imagem PNG. T salva a vista em texto ASCII. A pasta `amostras` reúne seis exemplos em texto para leitura com fonte monoespaçada e quebra de linha desativada.

## Luz e clima

Ao longo de dois minutos, a luz quente das velas dá lugar ao luar, o vento aumenta, a chuva chega do lado de fora e a sala volta aos poucos à luz inicial. O ciclo se repete nos dois modos. A corrente de ar afeta as chamas e o fio de fumaça do incensário. O som é gerado no navegador.

Para editar a duração e a iluminação no código, procure `climateKeys` em `sala.js`. Cada linha define o tempo em segundos, a luz fria, a chuva, o vento, a luz indireta e a intensidade da espiral. Para fechar o ciclo suavemente, repita os valores iniciais na última linha e mantenha os tempos em ordem crescente.

## Testar no computador

A versão avulsa em HTML inclui as texturas e pode ser aberta diretamente. Para testar os arquivos separados deste pacote, use um servidor local. Com Python 3 instalado, execute na pasta extraída

```sh
python -m http.server 8000 --bind 127.0.0.1
```

Abra [a sala local](http://127.0.0.1:8000/) e encerre o servidor com Ctrl+C. Em celulares, prefira abrir o endereço publicado no navegador. A visita interativa usa JavaScript e WebGL 2. Se o navegador não tiver WebGL 2, a página apresenta uma vista estática em ASCII.

## Créditos

Copyright © 2026 Julio Evola. Todos os direitos reservados.

Os contornos das letras das portas usam Cormorant Garamond Bold, do projeto Cormorant. A licença SIL Open Font License 1.1 dessa fonte está em [OFL.txt](OFL.txt).
