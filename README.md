# GMS — Goal & Marking System

MR ENGINEERS production-planning and DME performance tracker. The Vite frontend and Node API run under the same origin, with shared data in SQLite.

## Local setup

Install **Node.js 24+**, open this folder in a terminal and run:

```sh
npm ci
npm run build
```

Set these environment variables for the first startup. Choose your own email and a unique strong password of at least 12 characters.

| Variable | Setup |
| --- | --- |
| `GMS_ADMIN_EMAIL` | First administrator's email ID, from any domain |
| `GMS_ADMIN_PASSWORD` | Temporary administrator password |
| `GMS_SECURE_COOKIE` | Set to `0` for local HTTP testing only |
| `PORT` | Optional, defaults to `3000` |

Run `npm start` from this folder. Open `http://127.0.0.1:3000`. Sign in with the bootstrap email and temporary password, then set a new password. The bootstrap credentials are used only when the database has no administrator. Remove the bootstrap password from the host environment after the first successful start.

## Workflow

1. **Employees** → **Create a login**. Enter a name, email ID and temporary password. Choose Employee or Admin. Share temporary credentials with the account owner privately. Each account must change its temporary password at first sign-in.
2. **Assign task**. Choose an employee, date, category, task name, received quantity, max points and allowed minutes. Each assignment belongs to one employee. **Master sheet** → open a task → **Edit assignment** to change its configuration.
3. Employees sign in and choose the period covering their assigned date. Open a task, enter done quantity and actual minutes, and save progress. Work start/end, completion date and remarks are optional. The standard shift is 10:00 AM–6:30 PM IST. Employees can see their own tasks, scores and audit deductions.
4. **Dashboard** shows each employee's submitted/assigned task count, net/max points, audit deduction and performance bar. Both dashboards support Daily, Weekly (Monday–Sunday), Monthly, Yearly, From date to today, and custom inclusive ranges. Choose a date to view its day, week, month, or year. The team dashboard also charts earned points against eligible maximum points on a shared scale. Click an employee name to open the same date range in a new tab with the employee's task entries and calculation steps.
5. **Mistake audit** records Mon–Wed or Thu–Sat deductions. **Master sheet** exports the selected range as Excel-compatible CSV.

## Scoring and reporting

Each submitted task earns `Max points × (Done ÷ Received)` before the time penalty. The proportional overrun penalty is capped at 50% of base points. Zero-received tasks are excluded from the scoring denominator. Assignments awaiting the first progress update are counted under assigned tasks and excluded from the score until updated. The dashboard calculates each employee's score as total earned points after time penalties and selected audit deductions, floored at zero, divided by the eligible max points. Task reports use the assigned task date. Deductions use the audit date. A dash indicates no eligible points in the selected period.

## Production with gmsdelhi.com

Deploy as a single long-running Node process on a host with persistent storage. GitHub can hold the source. GitHub Pages serves static files only. This SQLite configuration requires a persistent disk and is unsuitable for an ephemeral serverless filesystem.

- Build with `npm ci` and `npm run build`. Start with `npm start` using Node 24+.
- Set `GMS_DB` to a writable file path on the persistent volume. The default is `data/gms.sqlite`. Back up the database consistently using SQLite's backup facilities.
- Serve the app over HTTPS using the host's reverse proxy. Keep secure cookies enabled (the default) and set `GMS_ORIGIN=https://gmsdelhi.com` when serving that domain. Set `HOST=0.0.0.0` only when your hosting platform requires that binding.
- Connect the domain in the hosting provider and apply the corresponding DNS records. Use one running app instance for this setup.
- The previous browser-local data stays in the previous app. Export any historical records there before switching versions. The legacy Apps Script is included for reference. Automatic Google Sheets sync is not connected in this release.

The public source should contain neither the database nor deployment secrets.

### Container deployment

The Dockerfile serves both the frontend and API on port 3000. Mount a persistent volume at `/app/data`, writable by UID 1000. Set the bootstrap admin variables on the host and set `GMS_ORIGIN` to the public HTTPS URL. The Vercel static rewrite and GitHub Pages workflow were removed because this version needs a running API and persistent database.
