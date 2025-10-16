# Projeto Final — CSS Showcase

Pequeno projeto demonstrando técnicas modernas de CSS com HTML e JS mínimo.

Como usar

1. Abra `index.html` no seu navegador (duplo clique ou arraste para uma aba do navegador).
2. Experimente o botão de tema (canto superior direito) e o menu em telas pequenas.
3. Modifique `css/styles.css` e veja as mudanças ao recarregar.

O que está incluído

- `index.html` — estrutura da página.
- `css/styles.css` — estilos principais com variáveis, Grid/Flexbox, animações e dark mode.
- `js/script.js` — alternância do menu móvel, tema persistente e handler do formulário.

Rodando localmente (servidor estático)

Recomendo usar o script NPM incluso que usa `serve` via npx:

```powershell
cd 'C:\Users\Pichau\OneDrive\Desktop\projeto final css'
npm run start
```

Isso abrirá um servidor local em `http://localhost:5000` por padrão.

Dark mode

O projeto tem suporte básico a dark mode. Clique no botão de tema para alternar; a escolha é salva em localStorage. Se quiser adaptar estilos adicionalmente procure por `:root[data-theme="dark"]` em `css/styles.css`.

Conteúdo adicionado

- `favicon.svg` — ícone simples para a página
- `package.json` — script para iniciar um servidor local com `npx serve` (não instala pacotes automaticamente)

Próximos passos que posso implementar se desejar

- Melhorar animação do acordeão (transição por altura automática)
- Substituir a imagem de preview por imagens reais e otimizar assets
- Adicionar lint e workflow simples (husky, prettier)
- Empacotar como projeto pronto para deploy (GitHub Pages)

Próximos passos (sugestões)

- Adicionar mais componentes (carrossel, modais, tooltips)
- Testes de acessibilidade com Lighthouse/axe
- Documentar as escolhas de design no CSS (comentários)
