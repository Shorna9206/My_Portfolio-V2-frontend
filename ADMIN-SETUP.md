# Admin setup

1. Firebase Console → Authentication → Sign-in method: Email/Password (ar/ba Google) enable koro. Ekta user banao.
2. Oi user ke admin banao — **API repo** theke:
   ```bash
   # API repo root e serviceAccountKey.json rakho (git e commit korbe na)
   npm install
   npm run set-admin -- tomar@email.com
   ```
3. Oi user ekbar sign out/in korle admin claim pabe.
4. Admin panel e: Save draft (private), Publish (live). Projects/Research e multiple image add kora jay.
5. Image upload er jonno Worker e `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET` secret dao.
