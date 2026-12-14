# Frontend deploy — Cloudflare Pages (2 project, 1 repo)

Age API Worker deploy koro (API repo-r README) ar tar URL ta rakho, jemon `https://rokeya-portfolio-api.<subdomain>.workers.dev`.

## 1. Web (public site)
Cloudflare Dashboard → Workers & Pages → Create → Pages → Connect to Git → ei repo.
- Project name: `rokeya-portfolio` (jai dao)
- Framework preset: Vite (ba None)
- **Root directory: `web`**
- Build command: `npm run build`
- Build output directory: `dist`
- Environment variable: `VITE_API_URL` = Worker URL (trailing `/` chhara)

## 2. Admin
Abar Create → Pages → same repo.
- Project name: `rokeya-admin`
- **Root directory: `admin`**
- Build command: `npm run build`, output: `dist`
- Environment variables:
  - `VITE_FIREBASE_API_KEY`, `VITE_FIREBASE_AUTH_DOMAIN`, `VITE_FIREBASE_PROJECT_ID`, `VITE_FIREBASE_STORAGE_BUCKET`, `VITE_FIREBASE_MESSAGING_SENDER_ID`, `VITE_FIREBASE_APP_ID`
  - `VITE_API_URL` = Worker URL
  - `VITE_PUBLIC_SITE_URL` = web Pages URL (jemon `https://rokeya-portfolio.pages.dev`)
  - `VITE_DEMO_MODE` **dio na**

## 3. Shesh dhap
1. API repo-r `wrangler.toml` e `CLIENT_ORIGINS` e duita Pages URL dao → `npx wrangler deploy`.
2. Firebase Console → Authentication → Settings → Authorized domains e admin Pages domain add koro.
3. Admin e login → Publish.

SPA routing er jonno duita app-ei `public/_redirects` ache. Env var change korle Pages e **Retry deployment** dite hobe (build time e bake hoy).
