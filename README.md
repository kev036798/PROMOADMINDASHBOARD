# PROMO Admin Dashboard

A starter admin dashboard built with Node.js and Express. It has a server-checked admin code, session-based login, logout, rate-limited login attempts, and a simple task manager.

## Deploy on Render

1. Create or sign in to a GitHub account: https://github.com/
2. Create a new repository, for example `promo-admin-dashboard`.
3. Upload the contents of this folder to the repository (the files `package.json`, `server.js`, `public/`, and this README must be at the repository root).
4. Open https://render.com/ and sign in.
5. Choose **New + → Web Service**, connect GitHub, and select your repository.
6. Use these settings:
   - Runtime: Node
   - Build command: `npm install`
   - Start command: `npm start`
   - Instance type: Free (if available)
7. In the service's **Environment** page, add:
   - Key: `ADMIN_CODE` / Value: `PROMO036`
   - Key: `SESSION_SECRET` / Value: a long, random secret string (do not use PROMO036 here)
8. Save and deploy. Render will provide your public `https://...onrender.com` address.

## Important notes

- Do not put the admin code in the URL or in frontend files.
- Change `PROMO036` to a stronger, unique password before using this for sensitive information.
- The included task list is stored in server memory and can reset when the service restarts or sleeps. It is a demonstration, not permanent database storage.
- Express's default in-memory session store is suitable only for a starter/demo. For a production dashboard, configure a persistent session store and database, use a strong unique admin password, and add backups.
- Free Render web services can sleep after inactivity and may take a little time to wake up.
