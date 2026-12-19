# Evidence register

This register identifies the artifacts behind each finding and separates attached evidence, account-owner-confirmed tests, and official documentation.

## Attached evidence

- `GET /v3/videos?limit=100` returned `data: []` and `has_more: false`. Screenshots 01 and 03 show the empty response and n8n Code-node output; screenshot 02 shows the workflow.
- Projects → My Projects showed “You have not created any videos yet.” Screenshot 04 records this state.
- Computer → Files showed 20 files and the visible metadata columns. Screenshot 05 records this state.
- `GET /v3/api_keys/self` returned an active, full-scope key with `*:*` and no expiry. Screenshot 06 shows the response; the account-specific key ID is not reproduced in the text.
- The first `GET /v3/models/videos/{video_id}` lookup returned “Video generation request not found.” Screenshot 07 shows that attempt with the unrelated `limit=100` parameter still present.
- The first `GET /v3/assets?limit=100` request returned “Field required.” Screenshot 08 shows the request without `username`.
- The corrected asset-list response contains 16 records and `has_more: false`. The public repository contains a sanitized copy at [evidence/api-responses/heygen_assets_16_response.sanitized.json](evidence/api-responses/heygen_assets_16_response.sanitized.json). It preserves names, types, timestamps, and response structure while redacting IDs, owner values, and URLs.

## Account-owner-confirmed tests

- The account owner verified that `GET /v3/users/me` succeeded and returned the account profile and username. The raw payload is not published because it contains personal and billing fields.
- `GET /v3/models/videos/{video_id}` was repeated without `limit=100` and returned the same not-found result for the Computer file’s `source.output_id`. The clean rerun response is not attached; screenshot 07 documents the first request.
- The account owner verified that the connected HeyGen integration’s `list_project_files(scope="all", limit=100)` returned 20 records. The raw integration output is not included. This confirms the connected integration’s behavior, not a public REST endpoint or n8n access.

## Official documentation checked on 19 December 2026

- [List Videos](https://www.heygen.com/docs/reference/list-videos) documents `GET /v3/videos` and its cursor pagination.
- [Get HeyGen Video](https://www.heygen.com/docs/reference/get-heygen-video) and [Create HeyGen Video](https://www.heygen.com/docs/reference/create-heygen-video) document model-video retrieval and creation at `/v3/models/videos/{video_id}` and `/v3/models/videos`.
- [Get Asset](https://www.heygen.com/docs/reference/get-asset) documents retrieval of one asset by ID. The reference reviewed does not document a `GET /v3/assets` collection-list operation.
- [Get Current API Key](https://developers.heygen.com/docs/reference/get-current-api-key) and [Get Current User](https://developers.heygen.com/docs/reference/get-current-user) document the two account-read endpoints tested.
- [HeyGen MCP Help Center](https://help.heygen.com/en/articles/18991499-what-is-heygen-mcp-and-how-to-use-it) says automation platforms such as n8n cannot use the hosted MCP sign-in and recommends the API with an API key.

The current reference reviewed does not document an operation for listing the HeyGen Computer → Files collection. The successful `/v3/assets` response establishes that the tested request returned records; it does not establish the route’s published support status or that it lists Computer files.

## Publication status

The repository is public. Its current screenshots are redacted: browser chrome, profile images, key and output IDs, and Computer file names and thumbnails are obscured. Earlier public commits still contain the unredacted images; removing those versions would require rewriting repository history. The text and sanitized JSON contain no API key, access token, cookie, signed URL, email address, account name, or wallet details. HeyGen has not been contacted.
