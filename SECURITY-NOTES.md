# Security notes
- Frontend e kono secret nei; `VITE_FIREBASE_*` public web config.
- Firebase service account ar Cloudinary secret shudhu Worker secret (`wrangler secret put`) e thake.
- Admin API sudhu Firebase ID token with `admin: true` claim accept kore.
- Draft content public API theke server-side strip hoy.
- `.env`, `serviceAccountKey.json`, `.dev.vars` kokhono commit korbe na.
