# Deploy on Cloudflare Workers

This is the complete project. It has public pages, admin, login, and Supabase.
Cloudflare Workers runs the server part. Supabase is the database.

## Before deploy: set keys

In Cloudflare, open this Worker, then Settings, then Variables and Secrets.
Add these variables. The owner must add real values later:

- `NEXT_PUBLIC_SUPABASE_URL`
- `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY`
- `NEXT_PUBLIC_SITE_URL` (the final website URL)

Use only the public publishable/anon key. Never use the service_role key here.

Important: `NEXT_PUBLIC_` values are also needed at build time.
Add them as build variables too if Cloudflare asks separately.

## Import from GitHub in Cloudflare

1. Cloudflare Dashboard, Workers & Pages, Create, Import a repository.
2. Select this GitHub repository.
3. Use these settings:
   - Root directory: `/`
   - Build command: `npm run build`
   - Deploy command: `npx opennextjs-cloudflare build && npx wrangler deploy`
   - Node.js version: `22` or newer
4. Add the variables above.
5. Deploy.

Simple alternative deploy command: `npm run deploy`
This command builds OpenNext first, then deploys with Wrangler.

Do not use only `npx wrangler deploy` on a fresh import, because the
`.open-next` build folder must be created first.

## Local commands

- `npm run dev` - normal Next.js development
- `npm run build` - normal Next.js build check
- `npm run preview` - build and preview on Cloudflare locally
- `npm run deploy` - build and deploy to Cloudflare

## Notes

- Worker name in `wrangler.jsonc`: `nowshera-solar-solution`
- If Cloudflare gives a different Worker name, keep the name same in
  Cloudflare and in `wrangler.jsonc`, or update one of them.
- Admin and login need correct Supabase keys and Supabase auth/RLS setup.
