# artplugin-keepalive

Scheduled GitHub Actions workflow that sends a lightweight REST API request
to the ArtPlugin Supabase project every ~5 days to help prevent the free
project from being paused due to inactivity.

- Endpoint: `GET /rest/v1/site_settings?select=id&limit=1`
- Auth: Supabase publishable/anon key only (stored as the repository secret
  `SUPABASE_ANON_KEY`). The service_role key is never used here.
- Schedule: daily cron `17 3 * * *` with a 5-day date gate inside the job
  (epoch-day % 5) so the ping runs once every 5 days on a true rolling
  interval; manual `workflow_dispatch` runs always ping immediately.

Note: a successful ping shows the API responding at that moment; it is not a
guarantee against inactivity pausing.
