# URL Shortener

Turn a long link into a short one. Pick your own slug or let the service generate one. Visiting the short link redirects to the original.

**Demo:** https://short.481314.xyz

## API

| Method | Path | Purpose |
| --- | --- | --- |
| `POST` | `/url` | Create a short link. Body: `{ "url": "https://...", "slug": "optional" }` |
| `GET` | `/:slug` | Redirect to the original URL |

Slugs may contain letters, digits, `-` and `_`. Each visitor can create 50 links per hour.

## Tech

- [Node.js](https://nodejs.org/) and [Express](https://expressjs.com/)
- [MongoDB](https://www.mongodb.com/) through [monk](https://www.npmjs.com/package/monk)
- [yup](https://github.com/jquense/yup) for validation, [nanoid](https://github.com/ai/nanoid) for generated slugs
- [helmet](https://helmetjs.github.io/) and [express-rate-limit](https://www.npmjs.com/package/express-rate-limit)

## Running locally

Requires Node 16 or newer and a MongoDB instance.

```sh
npm ci
MONGO_URL=mongodb://localhost:27017/url-shortener npm start    # http://localhost:3000
```

## Environment variables

| Variable | Purpose |
| --- | --- |
| `MONGO_URL` | MongoDB connection string |
| `PORT` | HTTP port (default `3000`) |
