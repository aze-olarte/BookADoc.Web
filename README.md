# BookADoc Web

Angular frontend for BookADoc, a doctor appointment booking app. It talks to the [BookADoc API](https://github.com/aze-olarte/BookADoc).

> **About this project:** the backend is the main practice project (.NET APIs, auth, tokens, error handling). This frontend is a supplement for practicing Angular signals. Most of the tests and styling were generated with AI.

## Tech Stack

- Angular 21 (standalone components, signals), TypeScript 5.9, RxJS 7.8
- Angular Material and CDK
- FullCalendar 6 (core, interaction, timegrid) for availability and appointments
- date-fns 4
- Vitest with jsdom for tests, Prettier for formatting

## Getting Started

**Prerequisites:** a current Node LTS with npm 10.9.2, and the [BookADoc API](https://github.com/aze-olarte/BookADoc) running locally.

```bash
npm install
npm start
```

The app runs at `http://localhost:4200`. Make sure `apiUrl` in `src/environments/environment.ts` points to the API (`http://localhost:5083/api` by default). The API's CORS policy only allows `http://localhost:4200`.

| Script | Description |
|---|---|
| `npm start` | Dev server |
| `npm run build` | Production build |
| `npm run watch` | Development build in watch mode |
| `npm test` | Unit tests (Vitest) |
| `npm run format` | Format `src/**/*.{ts,html,scss}` with Prettier |

### Demo accounts

Use these against a seeded local API (password `P@ssw0rd`):

| Role | Email |
|---|---|
| Admin | admin@bookadoc.com |
| Doctor | doctor1@bookadoc.com |
| Patient | patient1@bookadoc.com |

## How Auth Works Here

- The **access token is kept in memory** (not localStorage), and the user's details live in a signal in `AuthService`.
- The **refresh token is an HttpOnly cookie** set by the API. JavaScript can't read it, so requests that need it use `withCredentials: true`.
- `authInterceptor` adds the bearer token. On a 401 it calls `/auth/refresh` once (concurrent 401s share the same call) and retries the request. If the refresh fails, the session is cleared and the user goes to login.
- `errorInterceptor` shows error toasts. It is registered before `authInterceptor`, so it only sees the final outcome.
- An **app initializer** calls `/auth/refresh` on startup so the session survives a page reload.

## Appointment Statuses

Pending, Confirmed, Completed, Cancelled. Patients can cancel until an appointment is completed. Doctors and admins move appointments from Pending to Confirmed, then to Completed or Cancelled. See the API README for the full rules.
