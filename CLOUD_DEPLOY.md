# Cloud / GitHub Deployment Guide

This version can run in two modes:

1. **Local browser storage** — no backend. Good for personal testing, but every browser has separate data.
2. **Supabase cloud sync** — shared data for all 4 managers. Recommended if your friends will access the same app URL.

## Option A — GitHub Pages

1. Create a new GitHub repository.
2. Upload/push this project to the repository.
3. Go to **Settings → Pages**.
4. Set **Source** to **GitHub Actions**.
5. Push to the `main` branch.
6. The workflow `.github/workflows/deploy-github-pages.yml` will build and deploy the app.

For GitHub Pages, the workflow automatically sets:

```text
VITE_BASE_PATH=/<repository-name>/
```

## Option B — Vercel

1. Import the GitHub repository into Vercel.
2. Framework preset: **Vite**.
3. Build command: `npm run build`.
4. Output directory: `dist`.
5. Add Supabase environment variables if you want cloud sync.

## Option C — Netlify

1. Import the GitHub repository into Netlify.
2. Build command: `npm run build`.
3. Publish directory: `dist`.
4. The included `netlify.toml` already contains the SPA redirect rule.

## Option D — Docker / VPS

```bash
cp .env.example .env
npm install
npm run build
npm run preview
```

Or build the Docker image:

```bash
docker build -t fm-online-league-hub .
docker run -p 8080:80 fm-online-league-hub
```

Open:

```text
http://localhost:8080
```

## Supabase Cloud Sync Setup

Use this if you want all 4 managers to see the same trophies, rules, players, role weights, and transfer requests.

1. Create a Supabase project.
2. Open Supabase SQL Editor.
3. Run the SQL file:

```text
supabase/schema.sql
```

4. Copy your Supabase project URL and anon public key.
5. Add these environment variables to GitHub / Vercel / Netlify:

```text
VITE_SUPABASE_URL=https://your-project.supabase.co
VITE_SUPABASE_ANON_KEY=your-anon-public-key
VITE_SUPABASE_TABLE=fmhub_state
```

6. Redeploy the app.

When Supabase variables are present, the app footer/toolbar will show **Cloud sync: Supabase**.

## Security Note

This MVP uses manager selector login, not secure authentication. Supabase cloud sync uses simple anonymous read/write policies so your 4-player group can share state easily.

Recommended next production upgrade:

- Real email/password login.
- One database row per manager/team.
- Role-based access control.
- Audit log for admin changes.
