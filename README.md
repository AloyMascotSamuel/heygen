# HeyGen API and Computer Files evaluation

This folder is a local evidence pack for a technical evaluation of whether files created in HeyGen Computer can be listed and retrieved from an automation such as n8n. It is prepared as a reference for follow-up with the HeyGen product and developer teams.

## Main finding

The account owner verified API-key authentication, profile lookup, and API-key metadata retrieval. The Projects page showed no videos; Computer → Files showed 20 files. `GET /v3/videos` returned an empty `data` array. The corrected `GET /v3/assets` request returned 16 older assets (`has_more: false`): 8 colors, 4 images, 3 logos, and 1 video, uploaded between 2023-06-09 and 2023-06-12 UTC. A Computer file’s `source.output_id` returned “Video generation request not found” when passed to the documented `GET /v3/models/videos/{video_id}` operation.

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

The investigation tested read-only API requests and compared public API results with the HeyGen Projects and Computer interfaces. It also reviewed the documented compatibility of HeyGen’s hosted MCP sign-in with automation platforms.

No account data was changed. The text and sanitized JSON contain no API key, access token, cookie, signed URL, email address, account name, or wallet details. The asset-list JSON replaces asset, folder, space, and owner identifiers and all asset URLs. The public screenshots blur browser chrome and profile images, and obscure the API key ID, video output ID, file names, and thumbnails.

## Reproducing the n8n video-list check

The workflow export uses an `x-api-key` placeholder. In n8n, replace it with an API key stored securely in a credential, then execute the workflow manually. The workflow calls `GET https://api.heygen.com/v3/videos?limit=100` and flattens each returned `data` entry into one item. For the captured run, the API response had no video entries, so the Code node returned an empty array and n8n displayed “No output data returned.”

The workflow tests video history only. It does not query the Computer Files collection and should not be described as a general file retrieval workflow.

## Evidence and sharing

See [evidence-checklist.md](evidence-checklist.md) for the source inventory and evidence attribution. The repository is public; HeyGen has not been contacted.
