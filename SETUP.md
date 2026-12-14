# Renovation Tracker – setup with Supabase + GitHub Pages (≈20 min, free)

## 1. Supabase: create the backend
1. https://supabase.com → **New project** (choose an EU region, e.g. Frankfurt). Save the database password.
2. **SQL Editor → New query** → paste the entire contents of `supabase/schema.sql` → **Run**.
   This creates the tables, the security rules (RLS), the private `receipts` bucket and live updates.
3. **Authentication → Sign In / Providers → Email**: keep it enabled. For the easiest family onboarding, turn **"Confirm email" OFF**
   (otherwise everyone must click a confirmation mail before signing in).
4. **Project Settings → API**: copy the **Project URL** and the **anon / publishable key**.
5. Open `config.js` and paste both values.

## 2. GitHub: host the app
1. Create a new **public** repository (e.g. `renovation-tracker`); free GitHub Pages needs a public repo.
   The anon key is meant to be public – the data is protected by the RLS rules, not by hiding the key.
2. Upload / push all files in this folder (`index.html`, `config.js`, `sw.js`, `manifest.webmanifest`, icons, `supabase/`).
3. Repo → **Settings → Pages** → Source: **Deploy from a branch** → `main` / `(root)` → Save.
4. After a minute your app is live at `https://<your-username>.github.io/renovation-tracker/`.
5. Back in Supabase: **Authentication → URL Configuration** → set **Site URL** to that address
   (needed for the "forgot password" email link).

## 3. Install on your phone
- **iPhone (Safari):** open the URL → Share → **Add to Home Screen**.
- **Android (Chrome):** open the URL → ⋮ → **Install app / Add to Home screen**.

## 4. Use it
1. **Create account** → enter your name + project name + budget. You are the **owner**.
2. Tap 👪 → **Share link** → send it to family (WhatsApp etc.).
3. They open the link, create an account, choose a name and can add expenses + receipt photos.
4. Anything paid by someone other than you shows as **To pay back**. Tap **Paid back ✓** (or **Mark all paid back** per person).

## How the rules are enforced (in the database, not just the app)
- Only project members can read or write a project's expenses and receipt photos.
- Only the owner can set/unset "paid back". Members can edit/delete their own expenses until they are paid back.
- Expenses paid by the owner never need paying back.
- Receipt photos live in a private bucket and are shown via short-lived signed links.

## Notes
- **Offline:** the app opens offline and shows the last synced data. New expenses added offline are stored on the phone and synced automatically. Editing, deleting and "paid back" need a connection.
- **Free-tier caveat:** Supabase pauses free projects after a period of inactivity; open the Supabase dashboard and click Restore if that happens.
- **Updating the app:** push changes to GitHub; bump `V` in `sw.js` (e.g. `reno-v2`) so phones fetch the new version.
- **Backup:** Settings → Export to CSV.
