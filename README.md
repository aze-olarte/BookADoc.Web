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

## Live Demo
 
- **App:** https://bookadoc-medibook.netlify.app/
- **API:** https://bookadoc-6drv.onrender.com
The demo runs on free tiers, so the first visit after a period of inactivity can take a minute or more while the API and database wake up. If you see the login page or an error at first, wait a moment and reload.
 
## Deployment
 
The frontend is hosted on Netlify. The production `apiUrl` is the relative path `/api`, and a `public/_redirects` file tells Netlify to forward `/api/*` to the API on Render:
 
```
/api/*  https://bookadoc-6drv.onrender.com/api/:splat  200
/*      /index.html                                    200
```
 
- The first rule makes the browser talk only to the Netlify domain, so the HttpOnly refresh cookie stays same-site and no CORS setup is needed in production.
- The second rule serves the Angular app for every other URL, so reloading a client-side route doesn't return a 404.
- Build settings: build command `npm run build`, publish directory is the `dist/.../browser` folder. Pushes to the repo redeploy automatically.
- For local development, `apiUrl` stays pointed at `http://localhost:5083/api` through the development environment file.


## How Auth Works Here

- The **access token is kept in memory** (not localStorage), and the user's details live in a signal in `AuthService`.
- The **refresh token is an HttpOnly cookie** set by the API. JavaScript can't read it, so requests that need it use `withCredentials: true`.
- `authInterceptor` adds the bearer token. On a 401 it calls `/auth/refresh` once (concurrent 401s share the same call) and retries the request. If the refresh fails, the session is cleared and the user goes to login.
- `errorInterceptor` shows error toasts. It is registered before `authInterceptor`, so it only sees the final outcome.
- An **app initializer** calls `/auth/refresh` on startup so the session survives a page reload.

## Appointment Statuses

Pending, Confirmed, Completed, Cancelled. Patients can cancel until an appointment is completed. Doctors and admins move appointments from Pending to Confirmed, then to Completed or Cancelled. See the API README for the full rules.
