# Vercel deployment setup

The React app lives in the **`app`** folder. To fix the "main.jsx 404" and get the site to deploy correctly:

1. In Vercel: open your project → **Settings** → **General**.
2. Under **Root Directory**, click **Edit**, set it to **`app`**, and save.
3. Redeploy (Deployments → ⋮ on latest → **Redeploy**).

Vercel will then run `npm run build` from `app/`, output to `app/dist/`, and serve the built files so the site loads instead of requesting `/src/main.jsx`.
