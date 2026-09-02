# Gerador de Currículo ATS

Aplicação 100% estática (HTML + CSS + JS puro) — sem backend, sem build necessário.

## Stack
- HTML5 + CSS + JavaScript vanilla
- Tailwind CSS (compilado como arquivo estático em `styles/tailwind.css` — não usa a CDN de desenvolvimento)
- `html2pdf.js` (exportação em PDF) — carregado localmente em `libs/`
- `docx` (exportação em Word) — carregado localmente em `libs/`

Nenhuma biblioteca é carregada de CDN externa em tempo de execução, exceto as fontes do Google
(`fonts.googleapis.com`), que são leves e altamente confiáveis.

## Deploy na Vercel

1. Suba esta pasta para um repositório no GitHub (ou arraste a pasta direto no dashboard da Vercel,
   em "Add New Project" → "Deploy" → upload manual).
2. Na Vercel, escolha o framework preset **"Other"** (site estático). Não é necessário build command
   nem install command — é só servir os arquivos como estão.
3. Output directory: raiz do projeto (`.`).

## Estrutura
```
index.html              → aplicação inteira
libs/html2pdf.bundle.min.js
libs/docx.min.js
styles/tailwind.css     → CSS do Tailwind já compilado
vercel.json             → habilita URLs limpas
```

## Caso precise adicionar novas classes Tailwind no futuro
O CSS em `styles/tailwind.css` é gerado a partir das classes usadas no `index.html`. Se você adicionar
classes novas do Tailwind no HTML, é preciso recompilar:

```bash
npm install -D tailwindcss@3
npx tailwindcss -i input.css -o styles/tailwind.css --content "./index.html" --minify
```//
(crie um `input.css` simples só com as 3 diretivas `@tailwind base; @tailwind components; @tailwind utilities;`)
