# artplugin-keepalive

Scheduled GitHub Actions workflow that sends a lightweight REST API request
to the ArtPlugin Supabase project every ~5 days to help prevent the free
project from being paused due to inactivity.

- Endpoint: `GET /rest/v1/site_settings?select=id&limit=1`
- Auth: Supabase publishable/anon key only (stored as the repository secret
  `SUPABASE_ANON_KEY`). The service_role key is never used here.
- Schedule: cron `17 3 */5 * *` (plus manual `workflow_dispatch` runs).

Note: a successful ping shows the API responding at that moment; it is not a
guarantee against inactivity pausing.
