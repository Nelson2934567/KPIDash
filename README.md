# GXO Warehouse KPI Board

## Deploy
1. Extract this ZIP. Upload its contents (not the ZIP or containing folder) to a company-approved private GitHub repository.
2. In Vercel, Add New > Project, import that repository. Use the Other framework preset and the repository root. The included vercel.json sets public as the output directory; no build is required. Deploy.
3. In Firebase Authentication, enable Email/Password, add manager and TV users, and add your deployed hostname to Authorized domains if necessary.
4. Replace the placeholder UIDs in firebase/GXO_Firebase_Rules.example.json and publish the rules in Realtime Database. Do not grant public access.
5. Visit /admin, sign in as the manager and publish approved figures. Visit / on a separate browser profile or TV and sign in as the TV user.

## Pages
- `/` TV dashboard, refresh every 30 seconds.
- `/admin` manager control centre.
- `/?demo=1` TV demonstration with illustrative data.
- `/admin?demo=1` manager demonstration; edits do not publish to Firebase.

Only public/ is deployed, so the setup materials and rule template are not served by Vercel. Firebase web configuration is already embedded in both pages. No account passwords or service-account keys should be committed.

PROJECT: kpi-dash-eacab
DATABASE: https://kpi-dash-eacab-default-rtdb.firebaseio.com
STATUS: Live mode configured; authentication and security rules still required.
REGION: United States (us-central1). Confirm company approval for US hosting
before using real workplace data.

GXO WAREHOUSE KPI SYSTEM | SETUP
================================

Files
- public/admin.html: manager control centre
- public/index.html: TV display, refreshes every 30 seconds
- GXO_Firebase_Example.json: illustrative starting data, NOT actual site results
- GXO_Firebase_Rules.example.json: read-only TV and manager write access example

1. Use a company-approved Firebase project with Realtime Database (not Firestore).
2. Web app and database URL are already configured in both HTML files.
3. Enable Email/Password in Authentication. Create a separate manager and TV
   viewer account. Copy both user UIDs from the Authentication Users tab.
4. Edit the example rules file, replacing both placeholder UIDs. In the database
   Rules tab, install these rules on a dedicated database, or merge the
   warehouseKpi rules carefully with existing rules. Do not overwrite other
   applications' rules. Review existing parent permissions, which can override
   child restrictions. Add additional authorised manager/viewer UIDs if required.
5. Import the example JSON at the database root only if the database is empty
   and intended for this board. Alternatively, initialise an empty warehouseKpi
   path using the manager panel with real approved figures. Do not import the
   examples over a live database; importing at the root may replace existing data.
6. Both HTML files already point to your Firebase database and warehouseKpi path.
   Keep the TV board authMode set to 'email' and refreshMs set to 30000.
   Never put a service-account key, database secret or password in the HTML.
7. Host both HTML files in the same folder on an approved HTTPS host. Add the
   hostname to Firebase Authentication authorised domains where applicable.
   Open the Admin page and sign in as the manager. Open the TV page and sign in
   as the viewer (use separate browser profiles when testing both accounts on
   the same computer, because Firebase Auth sessions can be shared by origin).
8. Replace all example data with approved live figures before displaying them.
   Change a KPI, then Publish to TV board. With connectivity, the TV will show
   the update on its next 30-second refresh. Check viewer writes are denied.

Weekly workflow: use Roll forward to next week to archive the current figures,
enter the new figures and edit the reporting period, then publish. The TV shows
three previous weeks and the current week. History remains editable in Admin.
Use distinct week labels, including a year where needed to avoid duplicates.

Demo mode: leave databaseURL blank. Admin saves only within its current page
session, so the standalone TV page will not reflect demo edits. Export JSON
before closing if you want to retain a draft. In live mode, changes publish only
when Firebase confirms the write. The admin uses conditional REST writes (ETag)
to prevent overwriting another manager's changes. If an ETag is not accessible
or a conflict occurs, publishing is blocked rather than overwriting blindly.

Testing: browser UI and simulated authenticated REST responses passed local
checks. Real Firebase authentication, rules, cross-origin ETag availability,
and hosting still require testing in your own project before production use.

NEW: Visit /?demo=1 for the complete reference board.
Open public/admin.html?demo=1 for example-only manager mode, or select the demo link on the sign-in page. The full draft preview matches the TV board. The live database remains empty until a manager publishes approved data (or imports the example for a test). Example figures are not actual site data.
