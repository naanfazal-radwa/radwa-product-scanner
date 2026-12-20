# Radwa Product Scanner Admin Dashboard

React/Vite dashboard for the existing Supabase `products` and `app_admins` tables. Includes email/password sign-in, administrator CRUD, Excel/CSV import, template download and search. This is the **admin dashboard only**, not the Zebra TC15 APK or offline synchronization.

## Deploy to Vercel
1. Extract this ZIP, then upload the folder to a **new private GitHub repository**.
2. In Vercel, choose **Add New > Project**, import that repository.
3. Framework preset: **Vite**. Build command: `npm run build`. Output directory: `dist`.
4. Under Environment Variables add:
   - `VITE_SUPABASE_URL` = `https://apoflzijvmyxchzcetlk.supabase.co`
   - `VITE_SUPABASE_ANON_KEY` = the legacy anon key from Supabase > Project Settings > API (NOT the service_role key).
5. Deploy, open the URL and sign in as `y.yosuf@saudiradwa.com` using the password created in Supabase Authentication.
6. Test adding a product and confirm it appears in Supabase Table Editor > products.

**Security:** The dashboard relies on your existing Supabase RLS policies and `app_admins` membership. Never use a service-role key in Vite or Vercel client environment variables. Authenticated scanner accounts currently have SELECT access, but only registered admins should have INSERT/UPDATE/DELETE access.

**Excel:** Import headers: `barcode, product_name, product_name_ar, description, description_ar, category`. Format barcodes as **Text** in Excel. Imports use barcode upsert; blank optional fields will replace existing values.

**Limitations:** No device APK or offline cache included. Connection and deployment are not verified in your environment.
Radwa Product Scanner - Initial Deployment
Deployment trigger - corrected src folder
