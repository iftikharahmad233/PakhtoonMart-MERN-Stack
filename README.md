# PakhtoonMart

## Deploy to Vercel

Import this repository into Vercel and leave **Root Directory** set to the repository root. The root `vercel.json` builds the Vite app from `client` and routes `/api/*` requests to the Express function in `api`.

Add the backend environment variables in **Vercel > Project Settings > Environment Variables**. Do not upload either local `.env` file:

- `MONGODB_URI` (or `MONGO_URI`)
- `FRONTEND_URL` (the deployed site URL, including `https://`)
- `SECRET_KEY_ACCESS_TOKEN`
- `SECRET_KEY_REFRESH_TOKEN`
- `CLOUDINARY_CLOUD_NAME`
- `CLOUDINARY_API_KEY`
- `CLOUDINARY_API_SECRET`
- `STRIPE_SECRET_KEY`
- `RESEND_API`

Set `RESEND_FROM_EMAIL` if required by your Resend setup, and `STRIPE_ENPOINT_WEBHOOK_SECRET_KEY` if using the Stripe webhook. Leave `VITE_API_URL` unset for this single-domain deployment so the client calls `/api` on the same Vercel project.

After adding the variables, redeploy so they are available to the build and function.
