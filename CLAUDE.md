# lgnk.github.io: site lgnk.com.br

Site da LGNK em Astro, publicado no GitHub Pages em https://lgnk.com.br. É também a **fonte da marca**.

## Comandos (yarn)

- `yarn dev`, `yarn build`, `yarn typecheck`
- `yarn test` roda unitários, build e Playwright (`test:unit`, `test:build`, `test:e2e`)
- Push na `main` publica (`.github/workflows/deploy.yml`).

## O que fica onde

- `src/pages/`: home, `privacidade`, `marca/`, `404.astro`. Textos e dados em `src/data/` e `src/config.ts`.
- **Marca:** `src/styles/global.css` e `src/lib/mascot.ts`. Se mudar, `interno/lgnk-marketing/brand/` e
  `templates/base.css` de lá precisam acompanhar. `docs/marca.md` é local (ignorado no git).
- **Redirecionamento de sites que saíram daqui:** `public/<pasta>/` e a regex em `src/pages/404.astro`
  (hoje `jm-atacado|silver-schuffner`) mandam `lgnk.com.br/<pasta>/…` para o endereço novo, mantendo caminho,
  `?v=` e `#`. Site novo migrado para o Cloudflare: adicione a pasta nos dois lugares.
- **Prévias** (`<slug>-previa`) são repositórios públicos à parte, servidos em `lgnk.com.br/<slug>-previa/`.
  Não ponha dado de cliente aqui nem nelas.
- Cases da seção "trabalhos": só os que estão em `interno/lgnk-marketing/brand/cases-autorizados.md`.
