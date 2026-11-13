# Deploy PLAN-Z

Deploy the Express API and Vite frontend as separate services. On Render, use a Node web service for the API and a static site for the frontend. Set the service root directories to the paths below.

| Service | Root directory | Build command | Start command or publish directory |
| --- | --- | --- | --- |
| API | `plan-z/server` | `npm ci` | `npm start` |
| Frontend | `plan-z/client` | `npm ci && npm run build` | `dist` |

Use Node.js 24 for both services. Configure a frontend rewrite from `/*` to `/index.html` so browser refreshes work on client routes.

## API environment

- `NODE_ENV=production`
- `MONGO_URI` set to the hosted MongoDB connection string through the service’s environment settings.
- `JWT_SECRET` set to a long random value.
- `CLIENT_ORIGIN` set to the frontend’s full HTTPS origin, without a path. Multiple allowed origins can be comma separated.
- Use `/healthz` as the API health check. The server uses the hosting provider’s `PORT` when supplied.

## Frontend environment

Set `VITE_API_URL` to the public API base URL, including `/api`, before building the frontend. Rebuild after changing it. Vite embeds this value in browser code, so keep credentials in the API environment.

## After deployment

Open the API’s `/healthz` endpoint and confirm it returns HTTP 200. Open the frontend and walk through registration, event approval, ticket booking, and the simulated payment using demo accounts.
