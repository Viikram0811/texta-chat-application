# QuickChat — Full Stack

A simple full-stack real-time chat application (React + Vite frontend, Node/Express backend, Socket.IO, MongoDB, Cloudinary).

**Features**
- Real-time messaging via Socket.IO
- User authentication (JWT)
- Profile images via Cloudinary
- Simple REST API for messages and users

**Tech stack**
- Frontend: React, Vite, Tailwind CSS
- Backend: Node.js, Express, MongoDB (Mongoose)
- Real-time: Socket.IO
- Image hosting: Cloudinary
- Auth: JSON Web Tokens (JWT)

**Repository layout**
- [client/](client/) — React Vite frontend
  - See [client/package.json](client/package.json) for scripts and dependencies
  - Frontend env: [client/.env](client/.env)
- [server/](server/) — Express backend
  - See [server/package.json](server/package.json) for scripts and dependencies
  - Server entry: [server/server.js](server/server.js)

Quickstart (development)
1. Install dependencies
   - Frontend:
     - `cd client`
     - `npm install`
   - Backend:
     - `cd server`
     - `npm install`
2. Configure environment variables (see below)
3. Start services
   - Backend (development): from `server/` run `npm run server` (uses `nodemon`) or `npm start` to run directly.
   - Frontend (development): from `client/` run `npm run dev` (Vite).

Environment variables

- Frontend
  - `VITE_BACKEND_URL` — backend base URL used by the client (example in [client/.env](client/.env)):
    - Example: `VITE_BACKEND_URL='http://localhost:8080'`

- Backend
  - `MONGODB_URI` — MongoDB connection URI (the code appends `/chat-app`): e.g. `mongodb+srv://user:pass@cluster0.mongodb.net`
  - `PORT` — server port (defaults to `8080` when not provided)
  - `CLIENT_URL` — allowed frontend origin for CORS (defaults to `http://localhost:5173`)
  - `CLOUDINARY_CLOUD_NAME` — Cloudinary cloud name
  - `CLOUDINARY_API_KEY` — Cloudinary API key
  - `CLOUDINARY_API_SECRET` — Cloudinary API secret
  - `JWT_SECRET` — secret used to sign JWTs

Notes:
- The backend expects `MONGODB_URI` to be set; it connects to `${MONGODB_URI}/chat-app`.
- The server uses `process.env.CLIENT_URL` for CORS origin; set this to your frontend origin in production.
- Socket.IO is included on the backend and `socket.io-client` is used on the frontend.

Scripts (from package.json)
- Frontend (`client/package.json`)
  - `npm run dev` — start Vite dev server
  - `npm run build` — build production assets
  - `npm run preview` — preview built assets
- Backend (`server/package.json`)
  - `npm run server` — start server with `nodemon` for development
  - `npm start` — run server (node server.js)

Deployment
- Vercel configuration files are present (`client/vercel.json` and `server/vercel.json`) for easy deployment; adjust environment variables in your hosting provider settings.

Troubleshooting
- If client can't reach backend, confirm `VITE_BACKEND_URL` matches the backend origin and the backend CORS `CLIENT_URL` includes the client origin.
- Ensure MongoDB is reachable and credentials are correct.
- For Cloudinary uploads, confirm Cloudinary credentials are set and valid.

Contributing
- Open issues or PRs for bugs or improvements.
- Follow the existing code style and run linting (`npm run lint` in `client/`) before PRs.

License
- Add your preferred license here (e.g., MIT).