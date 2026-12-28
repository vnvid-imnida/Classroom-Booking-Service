# Frontend

Web interface for the classroom booking service. React and TypeScript on Vite. The interface is in Russian.

## Stack

- React 19, TypeScript, Vite
- React Router 6
- MUI v5
- TanStack Query v5 and axios
- FullCalendar v6

## Structure

```
src/
  api/            axios client and endpoints
  auth/           AuthContext
  components/     Layout, ProtectedRoute
  pages/          LoginPage, SchedulePage, SearchPage, AccountPage
  theme/          MUI theme, Russian locale
  types/          model types
  App.tsx         router
  main.tsx        providers: Query, MUI, Auth
```

## Run locally

```bash
cd services/frontend
cp .env.example .env
npm install
npm run dev
```

The development server is http://localhost:5173. Requests to `/api/*` are proxied in `vite.config.ts`. Set `VITE_API_BASE_URL` in `.env` if the API is not on the default address.

## Build

```bash
npm run build
npm run preview
```

## Docker

```bash
docker build -t spbpu-frontend .
docker run --rm -p 8080:80 spbpu-frontend
```

Port 8080 is also used by Kafka UI in `docker-compose.yaml`. Do not start both on that port at the same time.

The website talks to the real backend. The mock data in `src/api/mock.ts` is not used.
