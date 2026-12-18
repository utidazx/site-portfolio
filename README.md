# Site Portfolio

Site de portfólio pessoal feito com [Astro](https://astro.build), React e Tailwind CSS. O domínio configurado em `astro.config.mjs` é <https://utida.site>, usado também pela geração do sitemap.

## Tecnologias

- [Astro](https://astro.build) 6, com as integrações `@astrojs/react` e `@astrojs/sitemap`
- [React](https://react.dev) 19 (por exemplo, o cursor personalizado em `src/components/global/CustomCursor.tsx`)
- [Tailwind CSS](https://tailwindcss.com) 4, via `@tailwindcss/vite`
- [GSAP](https://gsap.com) e [Framer Motion](https://www.framer.com/motion/) para animações

## Requisitos

- Node.js **22.12.0 ou superior** (veja `.nvmrc` e `.node-version`)
- npm

Com o [nvm](https://github.com/nvm-sh/nvm), basta rodar `nvm use` na raiz do projeto.

## Como rodar

```bash
# instalar as dependências
npm install

# servidor de desenvolvimento (normalmente em http://localhost:4321)
npm run dev

# gerar o build de produção na pasta dist/
npm run build

# servir localmente o build gerado
npm run preview
```

`npm start` é um atalho para `npm run dev`.

## Estrutura do projeto

```text
.
├── public/                 # arquivos estáticos (favicons, manifest, uploads/)
├── scripts/
│   └── generate-favicons.mjs
└── src/
    ├── components/
    │   ├── assets/         # logo
    │   ├── fundations/     # base do design system (head/SEO, botões, texto, ícones, wrapper)
    │   ├── global/         # navegação, rodapé, loader, animações de scroll, cursor
    │   └── landing/        # seções da página inicial (Intro, Work, Projects, Education, CaseDetail)
    ├── data/
    │   ├── portfolio.ts            # trabalhos e projetos (cases) e seus detalhes
    │   └── content-overrides.json  # textos, links e imagens editáveis
    ├── layouts/            # BaseLayout
    ├── lib/                # getContent e animações de scroll
    ├── pages/
    │   ├── index.astro             # página inicial
    │   ├── trabalho/[slug].astro   # detalhe de um trabalho
    │   ├── projeto/[slug].astro    # detalhe de um projeto
    │   ├── system/                 # páginas do design system (botões, cores, links, tipografia)
    │   └── 404.astro
    └── styles/global.css
```

## Como editar o conteúdo

- **Textos, links e imagens:** ficam em `src/data/content-overrides.json`, em chaves como `intro.text`, `nav.role` ou `projects.projeto-2.title`. Os componentes leem esses valores com `getContent`, `getLinkHref` e `getImageSrc` (`src/lib/getContent.ts`) e usam o texto original do código quando a chave não existe.
- **Trabalhos e projetos:** são listados em `workItems` e `projectItems`, em `src/data/portfolio.ts`. Cada item tem `slug`, ano, título, descrição, categoria, links opcionais e a seção de detalhes (resumo, metadados e blocos Contexto, Processo e Resultado). O `slug` define a URL da página de detalhe (`/trabalho/<slug>` ou `/projeto/<slug>`).
- **Imagens enviadas:** ficam em `public/uploads/` e são referenciadas no `content-overrides.json` (por exemplo, `/uploads/projects.projeto-2.image.webp`).

## Favicons

O script `scripts/generate-favicons.mjs` recria `public/icon.svg`, os favicons PNG (16, 32 e 48 px), o `apple-touch-icon.png` e o `favicon.ico` a partir de um SVG definido no próprio arquivo. Ele usa a biblioteca `sharp`, que consta no `package-lock.json`. Para rodar:

```bash
node scripts/generate-favicons.mjs
```

## Páginas do design system

As rotas em `/system/*` documentam a base visual do site: `/system/overview` lista todas as páginas, e há páginas para botões, cores, links e tipografia.
