# Vira-Copo — Página de acesso e instalação

## Conteúdo
- `index.html`: página de acesso e instruções para Android/iPhone.
- `manifest.webmanifest`: nome, cores e ícones usados pelo navegador.
- `sw.js`: cache básico da página.
- `assets/`: ícones oficiais fornecidos pelo Vira-Copo, convertidos para PNG.

## Publicar com GitHub Pages
1. Crie um repositório público chamado `vira-copo-acesso`.
2. Envie todos os arquivos e pastas deste pacote para a raiz do repositório (não envie apenas o ZIP).
3. No GitHub, abra **Settings → Pages**.
4. Em **Build and deployment**, selecione **Deploy from a branch**.
5. Selecione a branch `main` e a pasta `/ (root)`; salve.
6. Aguarde a publicação e abra o endereço informado pelo GitHub Pages.

## Importante sobre a instalação
O atalho/PWA instalado aponta para a página do GitHub Pages. O botão **Abrir aplicativo** encaminha para o sistema atual no Google Apps Script:
https://script.google.com/macros/s/AKfycbwrXjMHDSdjqRAtSi3dV014fVHFRuFPDHZ4mlZCzbt-WISVaF0PwQVs-dlIJivwKXig/exec

Portanto, esta página fornece identidade visual e instruções, mas não transforma o endereço do Apps Script em um PWA independente. Teste o login Google em Android e iPhone antes de divulgar o endereço aos associados.
