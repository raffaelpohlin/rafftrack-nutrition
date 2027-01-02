# RaffTrack

Personal nutrition and training tracker, used mainly as a home-screen web app on the phone.

## How the app is built

- **One file.** All HTML, CSS and JavaScript is in `index.html`, in a single `<script type="module">`. No framework, no build step, no tests. `manifest.webmanifest` and the icons make it installable. There is no service worker, so the app needs a connection to start.
- **Libraries** load from CDNs: supabase-js, Iconify and, for barcode scanning, ZXing.
- **Backend** is Supabase: login, database tables and Edge Functions (`ai-*`) for the AI features, including the coach "Luca". The database schema and the Edge Functions are not in this repo.
- **Screens** are `render…()` functions that write into `#app`. `renderCurrentTab()` picks the screen, and module-level variables hold the state and caches.
- **On the phone** (`localStorage`): the running workout (`trStoreSession()` / `trRestoreSession()`), coach chats, last portions, last tab and display settings. Everything else is saved straight to Supabase.

## Code Review Rules

- **Workout and food data must never get lost, including when the app restarts or is offline.**
- **Calories are only calculated in the one shared function.** Day totals, TDEE and balance: `computeEnergy()`. Calories from macros: `kcalFromMacros()`, which `computeEnergy()` also uses. No 4/4/9/7 maths anywhere else.
- **Dates always use the local date helpers, never UTC.** Use `todayISO()`, `localISO()`, `parseISODate()`, `addDaysISO()` and `daysUntil()`. `toISOString()` is only for exact timestamps such as `updated_at`, never for a calendar day.
- **Failed loads and saves must show an error, never freeze or fail silently.** Supabase calls return `{ error }` instead of throwing, so check it every time. Never show a failed load as 0 or empty, and never show a success message after a failed save.
- **No secret keys in the code.** The Supabase publishable key is meant to be public. Secret or `service_role` keys and AI provider keys belong in the Edge Functions.
