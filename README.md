# Lunkanban

A skeuomorphic corkboard Kanban board that runs as a lightweight web app (PWA). Pin your work, limit WIP, and keep flow visible — with a tactile desk/corkboard UI that works offline.

## Features

- **Corkboard Kanban** — Columns with drag-and-drop sticky notes, color-coded cards, and a warm desk aesthetic (daylight / desk-lamp lighting toggle).
- **Rich cards** — Title, description, priority, category, assignees, labels, due dates, checklists, links, comments, and per-card activity history.
- **WIP limits** — Set per-column work-in-progress limits with an explicit override confirmation when a limit is exceeded.
- **Swimlanes** — Switch views by Priority, Assignee, or Category.
- **Filters & search** — Filter by assignee, label, due state (overdue / due soon / upcoming / none), blocked-only, and free-text search.
- **Blocked cards** — Flag a card as blocked with a reason; blocked state is surfaced visually on the board.
- **Flow analytics** — Built-in analytics modal with a cumulative flow diagram (CFD) and average lead/cycle time summaries.
- **Local-first persistence** — Board state is saved in `localStorage` automatically (no backend required to use it).
- **Google sign-in + cloud sync** — Optional Firebase Authentication (Google) with per-user Firestore storage, so each Gmail account gets its own board that syncs across devices. Signed-out use stays fully local.
- **Import / Export** — Export the full board (columns, cards, snapshots) as JSON and import it back anywhere.
- **PWA / offline** — Installable with a web app manifest and service worker; core assets are cached for offline use.

## Tech stack

- Plain **HTML, CSS, and vanilla JavaScript** (no build step, no framework)
- **Firebase** (Auth + Cloud Firestore) for optional sign-in and per-user sync
- **Service worker** for offline app-shell caching

## Project structure

```
.
├── index.html        # App markup
├── styles.css        # Corkboard/desk styling
├── app.js            # App state, rendering, interactions, auth & sync
├── sw.js             # Service worker (offline caching)
├── manifest.json     # PWA manifest
├── firebase.json     # Firebase Hosting config
├── firestore.rules   # Firestore security rules (per-user access)
└── icons/            # App icons
```

## Running locally

Because this is a static app, you can serve the folder with any static file server. For example:

```bash
# Python
python -m http.server 8000

# or any other static server
npx serve .
```

Then open `http://localhost:8000`.

> Note: Service workers require a secure context (`https`) or `localhost`.

## Firebase setup (optional)

Google sign-in and cloud sync are optional. Without Firebase configured, the app still works fully in local mode.

To enable sign-in/sync for your own Firebase project:

1. Create a Firebase project and enable **Authentication → Sign-in method → Google**.
2. Create a **Cloud Firestore** database and deploy the rules from `firestore.rules`.
3. Add your web app's Firebase config to `index.html` (`window.LUNKANBAN_FIREBASE_CONFIG`).
4. Add your hosting domain to **Authentication → Settings → Authorized domains**.

The included `firestore.rules` restrict each user to their own document:

```
match /users/{userId} {
  allow read, write: if request.auth != null && request.auth.uid == userId;
}
```

## Data & privacy

- In local mode, data lives only in your browser's `localStorage`.
- When signed in, the board state is stored in your Firestore user document and also cached locally for offline/fast loading.
- Use **Export JSON** for portable backups.

## License

No license specified yet.
