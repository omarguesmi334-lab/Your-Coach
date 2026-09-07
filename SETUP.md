# Your Coach — Production Admin Setup

This version uses **Supabase Auth + PostgreSQL + Row Level Security (RLS)**. The website only contains the public/anon key; never put a `service_role` or secret key in the frontend.

## 1. Create a Supabase project
1. Create a project at Supabase.
2. In **Project Settings → API**, copy the **Project URL** and the **Publishable/anon key**.
3. Open `supabase-config.js` and replace:
   - `YOUR_SUPABASE_URL`
   - `YOUR_SUPABASE_ANON_KEY`

## 2. Create the database
1. Open **SQL Editor** in Supabase.
2. Paste everything from `schema.sql`.
3. Run it.

## 3. Create the admin account
1. Open **Authentication → Users**.
2. Create a user with your admin email and a strong password.
3. In SQL Editor run:

```sql
insert into public.admins(email) values ('YOUR_ADMIN_EMAIL') on conflict do nothing;
```

Replace `YOUR_ADMIN_EMAIL` with the exact email used in Supabase Auth.

## 4. Deploy
Upload the entire folder to Netlify. Keep these files together:
- `index.html`
- `admin.html`
- `supabase-config.js`
- `schema.sql`
- `manifest.json`
- `sw.js`
- `netlify.toml`

## 5. Test
- Open `/index.html`: public content loads from the database.
- Open `/admin.html`: sign in with the Supabase admin account.
- Change content and click Save.
- Open the public page from another browser/device: the changes should appear there.

## Security model
- Passwords are handled by Supabase Auth, not by this HTML project.
- RLS prevents non-admin authenticated users from changing CMS rows.
- The `admins` table is not publicly readable.
- Public visitors can only read `site_content`.
- Do not commit a service-role/secret key.

## Password reset
The Admin page includes **Forgot password?**. Configure your production site URL in Supabase Auth URL settings so the reset redirect is accepted.
