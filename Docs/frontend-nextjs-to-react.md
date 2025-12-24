# Next.js theme → React (this repo)

This repository already contains a React frontend at `React/` (Create React App + `react-router-dom@5` + `@material-ui/*@4`).

## What you should provide

Any one of the following is enough:

- A **zip** of the Next.js theme project
- A **GitHub repo link**
- A folder containing at least:
  - `pages/` or `app/` (depending on Next.js version)
  - `components/`
  - `public/`
  - `styles/` (or whatever the theme uses)
  - `package.json`

If the theme depends on licensed assets (fonts/images/icons), include them or tell me what must be replaced.

## Where it will go in this repo

- **React app root**: `React/`
- **Pages / screens**: `React/src/views/<ThemeName>/...`
- **Reusable components**: `React/src/components/<ThemeName>/...` (or merge into existing `components/` if appropriate)
- **Static assets**:
  - images: `React/src/assets/img/...` (or `React/public/...` if the theme expects public-path URLs)
  - css: `React/src/assets/css/...`

## What changes are typically needed (Next.js → React Router)

- **Routing**
  - `pages/*` (or `app/*`) routes become `<Route path="...">` entries.
  - `next/link` becomes `react-router-dom` `Link` / `NavLink`.
  - `next/router` becomes `useHistory`, `useLocation`, `useParams` (React Router v5).

- **Data fetching**
  - `getStaticProps` / `getServerSideProps` is removed.
  - Fetching moves into components (e.g. `useEffect`) or your existing services layer (see `React/src/services/`).

- **Images**
  - `next/image` becomes normal `<img />` (or a small wrapper component).
  - Any `/public/...` usage is mapped to CRA’s `public/` semantics.

- **Environment variables**
  - CRA requires env vars to start with `REACT_APP_...`.

- **API routes**
  - `pages/api/*` cannot run in CRA. Those must move to the backend (ASP.NET / IdentityServer) or be replaced with external APIs.

## How I’ll integrate it with this project

- Keep existing auth integration unless you want to replace it:
  - OAuth logic: `React/src/services/oauth.js`
  - Route protection: `React/src/utils/protectedRoute.js`
- Add/replace routes in `React/src/routes.js` (sidebar + route config used by the dashboard layout).
- Wire theme pages into the existing layouts (`React/src/layouts/*`) or add a new layout if the theme requires it.

## How to run locally

### React frontend

From repo root:

```bash
cd React
npm install
npm start
```

### Full stack (React + IdentityServer)

From repo root:

```bash
docker-compose up --build
```

## After you send the theme

Once I have the theme, I will:

1. Copy over components/pages/assets into the structure above
2. Replace Next.js-only features (router, `Image`, data methods)
3. Ensure `npm start` works in `React/`
4. Update this doc if any theme-specific steps are needed

