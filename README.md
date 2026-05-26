# FM Online League Hub — THE GAFFER

A cloud-ready MVP web app for a 4-player online Football Manager save. It can run with browser-local storage or shared Supabase cloud sync.

## Included Features

- Newspaper/tabloid UI based on the attached design reference.
- Simple 4-manager login selector.
- Admin vs manager mode.
- Trophy tracker with Excel/CSV import.
- Trophy leaderboard with configurable trophy points.
- Rulebook with searchable rules and admin CRUD.
- Football Manager player HTML import.
- Player role rating calculator.
- Role ranking page: click a role and see the best players.
- Player profile modal with best roles and key weighted attributes.
- Transfer request system with admin status/final-price/cash-percentage update.
- Editable role-weight database.
- JSON backup export/import.

## How to Run Locally

```bash
npm install
npm run dev
```

Then open the local URL shown by Vite, usually:

```text
http://localhost:5173
```

## Data Storage

This version supports two storage modes:

- Browser `localStorage` when no cloud environment variables are configured.
- Supabase cloud sync when `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` are configured.

For setup details, read `CLOUD_DEPLOY.md`.


## Cloud Deployment

Included deployment files:

- `.github/workflows/deploy-github-pages.yml` for GitHub Pages.
- `vercel.json` for Vercel.
- `netlify.toml` for Netlify.
- `Dockerfile` and `nginx.conf` for VPS/container deployment.
- `supabase/schema.sql` for optional shared cloud data.
- `.env.example` for environment variables.

Read `CLOUD_DEPLOY.md` before deploying.

## Trophy Excel / CSV Import Format

Recommended columns:

```text
Manager, Club, Trophy, Short, Season, Points, Note
```

Alternative column names are also accepted:

```text
Winner, Competition, Cup, Code, Year, Weight, Description
```

## FM Player HTML Import

1. In Football Manager, create/export a player search or custom squad view as HTML.
2. Make sure the exported table contains player name and attributes.
3. Upload the `.html` file from the Scouting page.

The parser supports common FM attribute abbreviations such as:

```text
Acc, Pac, Fin, Dri, Fir, Pas, Tec, OtB, Vis, Dec, Cmp, Ant, Sta, Str, Agi, Bal
```

It also supports hidden attributes if your export includes them:

```text
Consistency, Important Matches, Injury Proneness, Ambition, Professionalism, Pressure, Versatility
```

Missing hidden attributes are treated as neutral values during rating calculation.

## Role Rating Formula

Each role has a weighted attribute map.

- Positive weight: higher attribute is better.
- Negative weight: lower attribute is better. Example: Injury Proneness.
- Missing attributes are treated as neutral value `10`.
- CA and PA add small bonuses.
- Player gets a penalty if his listed position does not fit the role positions.

Final score is clamped from 0 to 100.

## Notes / Current Limitations

- Login is only a prototype selector, not real secure authentication.
- Supabase cloud sync is optional and uses simple shared-state storage.
- Google Drive integration is not yet implemented. For now, upload files directly in the browser.
- Role weights are strong starting assumptions and should be adjusted based on your FM version, tactic, and match engine experience.
- Player import depends on the exported FM HTML table headers. If your custom FM view uses different headers, update `src/utils.js` alias mapping.
