# Gold Family

Aplicação de orçamento familiar em HTML, preparada para publicação no GitHub Pages e instalação como PWA.

## Ficheiros

- `index.html` — aplicação Gold Family (versão atual aprovada, botão **Guardar**).
- `manifest.webmanifest` — configuração de instalação PWA.
- `sw.js` — cache dos ficheiros estáticos para abertura offline.
- `gold-family-icon.svg` e `icons/` — ícones da aplicação.

## Publicar no GitHub

1. Cria ou abre o repositório onde vais guardar o Gold Family.
2. Carrega **todos** os ficheiros e pastas deste projeto para a raiz do repositório.
3. No GitHub, abre **Settings → Pages**.
4. Em **Build and deployment**, seleciona **Deploy from a branch**.
5. Escolhe a branch `main` e a pasta `/ (root)`; guarda.
6. Aguarda a publicação e abre o endereço GitHub Pages apresentado pelo GitHub.

## Instalar no Android

1. Abre o endereço publicado no Chrome do telemóvel.
2. No menu do Chrome, escolhe **Instalar aplicação** ou **Adicionar ao ecrã principal**.
3. Abre a aplicação pelo ícone Gold Family.

## Atenção aos dados

O orçamento é guardado no armazenamento local do navegador/aplicação (`localStorage`). Os dados não são automaticamente sincronizados entre o ficheiro HTML, GitHub Pages e um APK/WebView. Ao mudar de origem ou reinstalar a aplicação, os dados antigos podem não aparecer. Antes de substituir uma versão instalada, mantém uma cópia/backup dos dados.

## Alterações futuras

Substitui `index.html` pela nova versão aprovada e mantém os restantes ficheiros. Se alterares o service worker, atualiza `CACHE_NAME` em `sw.js` (por exemplo, para `gold-family-static-v2`) para renovar a cache.

## Estado

A sintaxe dos blocos JavaScript foi verificada. O comportamento final de instalação, funcionamento offline e guardar imagem deve ser testado no endereço GitHub Pages e no Android em que será instalada.
