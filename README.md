# PLAN-Z — Event Management & Ticketing Platform

PLAN-Z is a university team project for discovering events, managing ticket inventory, and booking tickets. It uses React and Vite on the frontend, Express and Node.js on the backend, and MongoDB for storage.

## Features

| Role | What you can do |
| --- | --- |
| Attendee | Browse and filter events, save favorites, book tickets, and see booking history and digital tickets. |
| Organizer | Create events, configure ticket types and inventory, and submit events for approval. |
| Administrator | Review events, manage users and roles, and handle complaints. |

The app also includes merchandise, cart, and simulated payment flows. Demo payments use fictional transactions.

## Repository structure

| Path | Purpose |
| --- | --- |
| [plan-z/client](plan-z/client) | React interface, routes, and API client |
| [plan-z/server](plan-z/server) | Express API, MongoDB models, authentication, and role checks |
| [plan-z/test_booking.js](plan-z/test_booking.js) | Local smoke script for event approval, booking, and mock payment |
| [DEPLOYMENT.md](DEPLOYMENT.md) | Hosting and environment setup |
| [Project update report](plan-z/UPDATE_REPORT.md) | Earlier development notes |

## Run locally

Use Node.js 24, npm, and a running local MongoDB instance or a MongoDB Atlas database. From the repository root, open Git Bash and run:

```bash
cd plan-z/server
cp .env.example .env
npm ci
```

Before starting the server, edit `plan-z/server/.env`. Set `MONGO_URI` to your database connection string and replace the example `JWT_SECRET` with a random secret. You can generate one with `node -e "console.log(require('node:crypto').randomBytes(32).toString('hex'))"`.

Start the API with `npm run dev` in `plan-z/server`. In a second terminal, from the repository root:

```bash
cd plan-z/client
cp .env.example .env
npm ci
npm run dev
```

Open [the local frontend](http://localhost:5173). The API defaults to [port 5000](http://localhost:5000/healthz). Its health endpoint returns HTTP 200 while connected to MongoDB.

## Try the booking flow

1. Register an organizer and an attendee through the app.
2. Create an event with the organizer account and approve it using an administrator account.
3. Sign in as the attendee, book a ticket, complete the mock payment, and check booking history.

Public registration supports attendee and organizer accounts. To provision the first administrator in your own development database, register an account and update its `role` to `admin` in the MongoDB `users` collection. Sign in again after changing the role. An existing administrator can manage roles from the dashboard.

The optional smoke script creates sample records. Run it against a disposable local database with the API running, after setting `PLANZ_TEST_ADMIN_EMAIL` and `PLANZ_TEST_ADMIN_PASSWORD` to the credentials of a local administrator. From the repository root, run `node plan-z/test_booking.js`.

## Deployment and team demo

For hosting this repository, follow [the deployment guide](DEPLOYMENT.md). The team’s separate portfolio repository documents an existing demo. [Teammate’s PLAN-Z portfolio](https://github.com/faraaz1027-cloud/PLAN-Z#live-portfolio-demonstration)

## Credits

PLAN-Z was built collaboratively as a university project. This repository retains the original team commit history. Selected deployment and configuration improvements were adapted from the [team portfolio version](https://github.com/faraaz1027-cloud/PLAN-Z).
