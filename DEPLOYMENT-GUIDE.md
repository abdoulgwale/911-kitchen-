# Getting 911 Kitchen a real URL

This covers taking the prototype from "code in a chat" to something with an
actual address you can visit and log into. I can't deploy it for you from
here (this sandbox has no internet access), but every step below is exact
enough to follow directly.

There are two pieces to deploy: the **backend** (the auth/admin API) and the
**frontend** (the ordering app you saw as an artifact). They go to different
places and talk to each other over HTTPS.

## Part 1 \u2014 Put the backend online (Render)

1. Create a free account at render.com.
2. Push the `911-kitchen-backend` folder to a new GitHub repository.
3. In Render: **New \u2192 Web Service \u2192** connect that repo.
4. Settings:
   - Build command: `npm install`
   - Start command: `npm start`
5. Add environment variables (Render dashboard \u2192 Environment): the same
   ones from `.env.example` \u2014 `JWT_SECRET`, `ADMIN_NAME`, `ADMIN_EMAIL`,
   `ADMIN_PASSWORD`, `CORS_ORIGINS` (you'll update `CORS_ORIGINS` once you
   have the frontend URL in step 10).
6. Deploy. Render gives you a URL like `https://kitchen911-api.onrender.com`.
7. Open the Render **Shell** tab for your service and run `npm run seed`
   once, to create your admin account in the live database.
8. Confirm it's alive: visit `https://<your-render-url>/api/health` \u2014 you
   should see `{"ok":true}`.

Note: SQLite on Render's free tier resets on redeploy since the disk isn't
persistent. Fine for testing; for anything real, add a paid persistent disk
or switch `db.js` to a hosted Postgres (Render and Railway both offer a free
Postgres instance \u2014 ask me and I'll adapt `db.js` to it).

## Part 2 \u2014 Turn the artifact into a real frontend project

The `.jsx` file you have is a component, not a full deployable project. Wrap
it in a minimal Vite app:

```bash
npm create vite@latest 911-kitchen-frontend -- --template react
cd 911-kitchen-frontend
npm install lucide-react
```

Copy `911-kitchen-app.jsx` in as `src/App.jsx`, then two changes:

1. Replace the `window.storage` calls (which only exist inside Claude's
   artifact sandbox) with real `fetch` calls to your API, e.g.:

   ```js
   const API = import.meta.env.VITE_API_URL;

   async function login(email, password) {
     const res = await fetch(`${API}/api/auth/login`, {
       method: "POST",
       headers: { "Content-Type": "application/json" },
       body: JSON.stringify({ email, password }),
     });
     if (!res.ok) throw new Error((await res.json()).error);
     const { token, user } = await res.json();
     localStorage.setItem("token", token);
     return user;
   }
   ```

   Do the same for signup, `/api/auth/me` on load (to restore a session), and
   logout (just `localStorage.removeItem("token")`).

2. Add `VITE_API_URL=https://kitchen911-api.onrender.com` to a `.env` file
   in the frontend project.

## Part 3 \u2014 Put the frontend online (Vercel)

1. Push `911-kitchen-frontend` to its own GitHub repo.
2. At vercel.com: **New Project \u2192** import that repo. Vercel auto-detects
   Vite.
3. Add environment variable `VITE_API_URL` = your Render URL from Part 1.
4. Deploy. You'll get a URL like `https://911-kitchen.vercel.app` \u2014 that's
   your live app.
5. Go back to Render and set `CORS_ORIGINS` to that exact Vercel URL, then
   redeploy the backend so it accepts requests from your frontend.

## Part 4 \u2014 Custom domain (optional)

Both Vercel and Render let you attach a domain you own under
**Settings \u2192 Domains**, with free automatic HTTPS. Point your domain's DNS
at the value they give you and it's live at your own URL instead of
`.vercel.app` / `.onrender.com`.

## Admin password, for real this time

There is no password baked into any of this \u2014 by design. The only admin
account is whatever `ADMIN_EMAIL` / `ADMIN_PASSWORD` you put in Render's
environment variables before running `npm run seed`. Anthropic and I have no
way to see or recover it; if you forget it, update `ADMIN_PASSWORD` in
Render and re-run `npm run seed` to reset it.
