Replace the existing server.js with the supplied server.js, commit to main, and let Render redeploy.
Keep UPSTREAM_API_TOKEN as a Render environment variable; do not commit it.
After deploy, check https://crm-erp-merge.onrender.com/ and verify stats.
Expected with the currently observed fixture: crm_fetched=17, erp_fetched=11, records_dropped=5, duplicates_merged=6, unique_clients=9.
The upstream test API was not reachable from the author's validation environment, so re-check the live endpoint after deploy.
