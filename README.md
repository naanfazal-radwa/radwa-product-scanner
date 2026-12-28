# RADWA SKU Scanner Web Admin

React/Vite source package built from supplied website source. Existing product CRUD, Excel import and login retained. New User Control component is included but requires the backend routes described in BACKEND_PATCH.md before it can work.

## Deploy preview
1. Back up current GitHub repository and Vercel deployment.
2. Copy project to a new branch/repository; npm install; npm run build.
3. Vercel Vite build: npm run build, output dist.
4. Set VITE_SUPABASE_URL and VITE_SUPABASE_ANON_KEY (public key only).
5. Do not expose User Control to production until backend patch is installed and admin authorization tested.

Soft delete preserves history. Existing Android app unchanged.
