# HeyGen API and Computer Files evaluation

This folder is a local evidence pack for a technical evaluation of whether files created in HeyGen Computer can be listed and retrieved from an automation such as n8n. It is prepared as a reference for follow-up with the HeyGen product and developer teams.

## Main finding

The tests confirmed API-key authentication and profile lookup, and the supplied evidence shows that HeyGen Computer → Files contained 20 files while Projects → My Projects showed an empty state. The `/v3/videos` test returned an empty `data` array. The initial asset-list request failed without `username`; the supplied response after adding it contains 16 older assets (`has_more: false`): 8 colors, 4 images, 3 logos, and 1 video, uploaded between 2023-06-09 and 2023-06-12 UTC. A Computer file output ID used with the tested video retrieval route returned “Video generation request not found.”

We have not identified a documented public REST operation that lists and retrieves the HeyGen Computer Files collection. That is an unresolved API coverage question, not proof that no such operation exists.

## Contents

- [Detailed findings](findings.md)
- [Test matrix](test-matrix.md)
- [Questions for HeyGen](questions-for-heygen.md)
- [Endpoint provenance and official references](endpoint-provenance.md)
- [Evidence checklist and source inventory](evidence-checklist.md)
- [Sanitized n8n workflow export](workflow/heygen_retrieve_all_generations.workflow.json)
- [Supplied screenshot evidence](evidence/screenshots/README.md)
- [Sanitized asset-list response](evidence/api-responses/heygen_assets_16_response.sanitized.json)

## Scope

The investigation tested read-only API requests and compared public API results with the HeyGen Projects and Computer interfaces. It also reviewed the documented compatibility of HeyGen’s hosted MCP sign-in with automation platforms.

No account data was changed. No API key, access token, cookie, signed URL, or unredacted API response is included in the text/JSON evidence. The asset-list JSON is sanitized: asset, folder, space, and owner identifiers are redacted, and asset URLs are replaced. The screenshots were pushed as supplied and retain browser/account context and some identifiers; redact or replace them if the repository is public.

## Reproducing the n8n video-list check

The workflow export uses an `x-api-key` placeholder. In n8n, replace it with an API key stored securely in a credential, then execute the workflow manually. The workflow calls `GET https://api.heygen.com/v3/videos?limit=100` and flattens each returned `data` entry into one item. For the captured run, the API response had no video entries, so the Code node returned an empty array and n8n displayed “No output data returned.”

The workflow tests video history only. It does not query the Computer Files collection and should not be described as a general file retrieval workflow.

## Evidence and sharing

See [evidence-checklist.md](evidence-checklist.md) for the source inventory, confidence labels, and remaining evidence gaps. The repository was pushed to GitHub at the user's direction; HeyGen has not been contacted.
