# Joshua Ballas

I'm a software engineer, and right now I'm building LeagueOutpost, software for running adult rec sports leagues. I designed and built it myself, from the database and API to the screens people use, and I run it through my own company. It's in private beta, so the code is private.

Organizers use it to take registrations and payments, build teams and schedules, and assign officials. Players register, pay and follow their team's schedule, and officials score games from a phone or tablet. Scoring covers more than ten sports, from soccer and hockey to bowling and cornhole.

## How it's built

The web apps use React 19, TypeScript, MUI and Vite. There's a public site, separate portals for organizers, players and officials, and an internal admin console. Behind them is an ASP.NET Core API on .NET 10 with PostgreSQL. Stripe handles payments and refunds, and Clerk handles sign-in. A Cloudflare Worker serves the apps and forwards API traffic, and the API runs in a Docker container.

A few rules I hold the codebase to:

- Business rules live in one module with its own unit tests, and the API checks every permission itself, whatever the screen shows.
- All text on screen goes through a translation layer.
- More than 5,000 automated tests run on every pull request.
