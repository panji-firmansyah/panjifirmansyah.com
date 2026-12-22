# panjifirmansyah.com

The personal website of Panji Firmansyah, at https://panjifirmansyah.com.

The home page is currently a blank white page that search engines are asked not to index. The site also serves a few standalone project pages.

## Stack

Vite, React 18, TypeScript and Tailwind CSS 4, with serverless functions on Vercel.

## Run it locally

```bash
npm install
npm run dev
```

Vite prints the local address. Other commands: `npm run build` (output in `dist/`) and `npm run preview`.

The Vite server does not run the functions in `api/`.

## Layout

- `index.html` the home page
- `src/` a React landing page, not loaded by `index.html` at present
- `public/` static files and pages, served as they are
- `api/` serverless functions
- `vercel.json` headers, rewrites and function settings

## Deploy

Vercel builds from GitHub. A push to `main` goes to production.
