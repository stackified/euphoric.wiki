# Architecture

## What runs in production

```
Visitor's browser
  |
  |  static files from GitHub Pages (/euphoric/)
  v
React SPA (HashRouter)
  |-- content: frontend/src/data/*.json, frontend/src/assets/* (bundled at build time)
  |-- enquiry form --> EmailJS (from the browser) --> client's inbox
  '-- cookie preferences --> localStorage
```

The production site is fully static. There is no server-side code in the request path, and the
frontend makes no calls to the backend in `backend/`.

## Frontend (`frontend/`)

- **Entry:** `src/main.jsx` wraps `App.jsx` in the Redux `Provider` and a `HashRouter`. Hash routing
  (`/euphoric/#/gallery`) avoids the need for server-side rewrites on GitHub Pages.
- **Base path:** `vite.config.js` sets `base: "/euphoric/"`, a dev server on port 3000, an `@` alias
  for `src/`, and `assetsInclude` for image and video extensions.
- **App shell (`App.jsx`):** Navbar, Footer, CookieBanner, a toast `Alert` fed by `AlertContext`, and a
  `PageLoader` overlay shown on first load (at least 1.5 seconds, or until the window `load` event).
- **State (`src/store/`):** Redux Toolkit with three slices:
  - `events` - initialised from `src/data/events.json` (static, no reducers)
  - `reviews` - initialised from `src/data/reviews.json` (read only by the Feedbacks page, which is
    not currently routed)
  - `cookies` - consent preferences, persisted to `localStorage` (`cookiePreferences`)
- **Media:** `src/utils/imageImports.js` imports the gallery photos so Vite fingerprints them;
  `src/utils/videoImports.js` does the same for the videos, but only the Videos page and the
  FeaturedVideos component use it and neither is currently mounted, so the videos are not part of the
  production bundle.
- **Email:** `src/hooks/useEmailJS.js` wraps `emailjs.send` with loading and error state. It reads
  `VITE_EMAILJS_SERVICE_ID`, `VITE_EMAILJS_TEMPLATE_ID` and `VITE_EMAILJS_PUBLIC_KEY`.
- **Styling:** Tailwind with a dark palette and Bebas Neue / Inter from Google Fonts, animations with
  Framer Motion.

## Backend (`backend/`, optional)

An Express API written as ES modules:

```
src/server.js            helmet, CORS, body limits, routes, startup
src/config/database.js   mysql2 connection pool
src/models/initDatabase.js   CREATE TABLE IF NOT EXISTS for reviews, events, enquiries
src/routes/*.js          reviews, events, enquiry (with rate limits and validation)
src/controllers/*.js     SQL with prepared statements, cache reads and invalidation
src/utils/validation.js  express-validator rules
src/utils/cache.js       optional Redis client with graceful fallback
src/middleware/errorHandler.js   JSON 404 and error responses
```

On start the server checks the database, creates missing tables, tries to connect to Redis (and
continues without it on failure), then listens on `PORT` (default 5000). See [[Backend API|Backend-API]].

## Connecting the two

The README describes switching the frontend from JSON files to the API. That would mean:

1. Replacing the static initial state in `eventsSlice` and `reviewsSlice` with async thunks that call
   `GET /api/events` and `GET /api/reviews`.
2. Posting the enquiry form to `POST /api/enquiry` instead of (or as well as) EmailJS.
3. Deploying the backend and a MySQL database, and adding authentication to the event write routes.

None of this is wired up in the current code.
