# Video platform backend

The REST API for a video-sharing platform in the style of YouTube, built with Express and MongoDB. Users upload videos, comment, like, subscribe to channels, make playlists and post short tweets.

## Features

- Sign-up and log-in with access and refresh tokens (JWT, stored in cookies) and bcrypt password hashing
- Avatar, cover image, video and thumbnail uploads with Multer and Cloudinary
- Videos: upload, update, delete, publish and unpublish, with paginated listing (`mongoose-aggregate-paginate-v2`)
- Comments, likes, subscriptions, playlists and tweets
- Channel dashboard with stats
- Consistent `ApiResponse` and `ApiError` responses and an `asyncHandler` wrapper

## API

All routes are under `/api/v1`:

`/users` · `/videos` · `/comments` · `/likes` · `/subscriptions` · `/playlist` · `/tweets` · `/dashboard` · `/healthcheck`

## Run locally

```bash
npm install
npm run dev
```

Create a `.env` file with:

```bash
PORT=8000
MONGO_URI=
CORS_ORIGIN=
ACCESS_TOKEN_SECRET=
REFRESH_TOKEN_SECRET=
CLOUDINARY_CLOUD_NAME=
CLOUDINARY_API_KEY=
CLOUDINARY_API_SECRET=
```

Node.js · Express · MongoDB / Mongoose · JWT · bcrypt · Multer · Cloudinary
