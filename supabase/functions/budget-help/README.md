# budget-help (in-app help assistant)

One-time setup, in the Supabase project:

1. Add the AI key as a secret (never commit it):
   `supabase secrets set ANTHROPIC_API_KEY=...`
2. Deploy (JWT checking stays on, so only signed-in users can call it):
   `supabase functions deploy budget-help`
3. Copy the function URL (`https://<project>.supabase.co/functions/v1/budget-help`) into `HELP_URL` in `index.html`.

The function only accepts requests from https://breh101.github.io. Add other origins to `ALLOWED_ORIGINS` if you need them.
