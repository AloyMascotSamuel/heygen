# HeyGen API and Computer Files evaluation

This folder is an evidence pack for my evaluation of whether files created in HeyGen Computer can be listed and retrieved through an automation such as n8n. I prepared it as a reference for the HeyGen product and developer teams.

## Main finding

I verified API-key authentication, profile lookup, and API-key metadata retrieval. Projects → My Projects showed no videos; Computer → Files showed 20 files. My `GET /v3/videos` request returned an empty `data` array. The corrected `GET /v3/assets` request returned 16 older assets (`has_more: false`): 8 colors, 4 images, 3 logos, and 1 video, uploaded between 2023-06-09 and 2023-06-12 UTC. When I passed a Computer file’s `source.output_id` to the documented `GET /v3/models/videos/{video_id}` operation, it returned “Video generation request not found.”

The current HeyGen API reference documents video listing, individual video and model-video retrieval, and individual asset retrieval. It does not document a collection-list operation for HeyGen Computer → Files. The tested `/v3/assets` collection request returned 16 records, but its support and pagination contract are not documented in the reference reviewed. The product question is which supported API operation maps to Computer Files.

## Contents

- [Detailed findings](findings.md)
- [Test matrix](test-matrix.md)
- [Questions for HeyGen](questions-for-heygen.md)
- [Endpoint provenance and official references](endpoint-provenance.md)
- [Evidence register and source inventory](evidence-checklist.md)
- [Sanitized n8n workflow export](workflow/heygen_retrieve_all_generations.workflow.json)
- [Supplied screenshot evidence](evidence/screenshots/README.md)
- [Sanitized asset-list response](evidence/api-responses/heygen_assets_16_response.sanitized.json)

## Scope

I tested read-only API requests and compared their results with HeyGen Projects and Computer. I also reviewed HeyGen’s published guidance on hosted MCP sign-in with automation platforms.

No account data was changed. The text and sanitized JSON contain no API key, access token, cookie, signed URL, email address, account name, or wallet details. The asset-list JSON replaces asset, folder, space, and owner identifiers and all asset URLs. The public screenshots blur browser chrome and profile images, and obscure the API key ID, video output ID, file names, and thumbnails.

## Reproducing the n8n video-list check

The workflow export uses an `x-api-key` placeholder. In n8n, replace it with an API key stored securely in a credential, then execute the workflow manually. The workflow calls `GET https://api.heygen.com/v3/videos?limit=100` and flattens each returned `data` entry into one item. For the captured run, the API response had no video entries, so the Code node returned an empty array and n8n displayed “No output data returned.”

The workflow tests video history only. It does not query the Computer Files collection and should not be described as a general file retrieval workflow.

## Evidence and sharing

See [evidence-checklist.md](evidence-checklist.md) for the source inventory and evidence attribution. The repository is public; HeyGen has not been contacted.
