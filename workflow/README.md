# n8n workflow

`heygen_retrieve_all_generations.workflow.json` is a sanitized copy of the supplied export. It calls `GET /v3/videos` with `limit=100`, follows `next_token` while `has_more` is true, and flattens returned videos into n8n items.

The header value is a placeholder. For actual use, store the API key in an n8n credential and reference that credential instead of pasting a key into the workflow export. This workflow is a video-history check; it does not list HeyGen Computer Files.

In the captured execution, the response had no video records. The Code node therefore returned an empty array, which n8n displays as “No output data returned.”
