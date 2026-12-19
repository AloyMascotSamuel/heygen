# Evidence checklist and source inventory

This file separates direct evidence from statements reported by the context brief and from claims checked against current official documentation.

## Directly supported by supplied screenshots

- [x] Projects → My Projects showed “You have not created any videos yet” in `Screenshot 2026-12-19 100356.png`.
- [x] Computer → Files showed 20 files and visible names/types/sizes in `Screenshot 2026-12-19 100451.png`.
- [x] The video-list response displayed `data: []` and `has_more: false` in `codex-clipboard-0d2d22a8-e27f-4528-90ec-cb8b29cb4372.png` and `Screenshot 2026-12-19 093805.png`; these show the same Code-node view.
- [x] The n8n workflow graph shows Manual Trigger → Get All HeyGen Videos → Flatten Video Results in `Screenshot 2026-12-19 093624.png`.
- [x] The API-key metadata response screenshot shows an active key with full scope, `*:*`, and null expiry; the account-specific key ID is omitted from this pack (`Screenshot 2026-12-19 101608.png`).
- [x] The Computer output-ID video lookup shows “Video generation request not found” in `Screenshot 2026-12-19 102030.png`.
- [x] An initial asset-list request to `/v3/assets` with `limit=100` and no visible `username` shows “Field required” in `Screenshot 2026-12-19 102420.png`.

## Reported by context brief, but source payload not attached

- [ ] `GET /v3/users/me` succeeded; response contained username and account/profile fields.
- [ ] A corrected `/v3/assets` request with `username` returned 16 older assets with June 2023 timestamps.
- [ ] The ChatGPT-connected HeyGen integration returned 20 `list_project_files` records.
- [ ] The hosted MCP compatibility statement was previously reviewed by the user. This is now independently checked against the official Help Center page linked in [endpoint-provenance.md](endpoint-provenance.md).

The Downloads folder was inspected for files matching HeyGen, API response, asset response, and project-file terms. No raw API response JSON matching these tests was found. Do not describe the missing payloads as inspected or attach synthetic JSON samples as if they were original responses.

## Current official documentation checks

- [x] `/v3/videos` list operation and pagination: [List Videos](https://www.heygen.com/docs/reference/list-videos).
- [x] API-key metadata endpoint: [Get Current API Key](https://developers.heygen.com/docs/reference/get-current-api-key).
- [x] Current-user endpoint: [Get Current User](https://developers.heygen.com/docs/reference/get-current-user).
- [x] Hosted MCP automation limitation: [HeyGen MCP Help Center](https://help.heygen.com/en/articles/18991499-what-is-heygen-mcp-and-how-to-use-it).
- [x] No official list operation for Computer Files or `GET /v3/assets` was located in this documentation review. This remains an open question rather than a definitive nonexistence claim.

## Source screenshots supplied

| Supplied filename | What it shows | Handling |
|---|---|---|
| `codex-clipboard-0d2d22a8-e27f-4528-90ec-cb8b29cb4372.png` | Code node input contains empty video array; output panel says no output data returned | Copied as `01-video-list-empty-code-output.png` |
| `Screenshot 2026-12-19 093624.png` | Workflow canvas and intended scope note | Copied as `02-workflow-overview.png` |
| `Screenshot 2026-12-19 093805.png` | Same Code node empty-output view as clipboard screenshot | Copied as `03-video-list-empty-code-output-duplicate.png`; duplicate noted |
| `Screenshot 2026-12-19 100356.png` | Projects → My Projects empty state | Copied as `04-projects-empty-state.png` |
| `Screenshot 2026-12-19 100451.png` | Computer → Files table with 20 files | Copied as `05-computer-files-list.png` |
| `Screenshot 2026-12-19 101608.png` | API-key self response, including account-specific key ID | Copied as `06-api-key-self-response.png`; key ID not reproduced in text |
| `Screenshot 2026-12-19 102030.png` | Video lookup error and inherited `limit=100` query parameter | Copied as `07-video-lookup-not-found.png`; output ID not reproduced in text |
| `Screenshot 2026-12-19 102420.png` | Initial asset-list request error | Copied as `08-asset-list-missing-field.png` |

Local copies of all supplied screenshots are included under [evidence/screenshots](evidence/screenshots/README.md), with descriptive filenames. They retain browser/account context and are not yet ready for external sharing. The source files at the original user-supplied paths were left unchanged.

## Before sending externally

- [ ] Re-run the video lookup without `limit=100` and attach the sanitized response.
- [ ] Attach sanitized raw responses for `/v3/users/me`, corrected `/v3/assets`, and `list_project_files`, if available.
- [ ] If screenshots are to be shared, make clearly redacted copies that remove browser/account identifiers and any IDs or signed URLs that are not needed.
- [ ] Confirm the 16-asset count, timestamps, and record names from the successful response JSON.
- [x] Keep the current conclusions limited to the evidence described above; do not claim that HeyGen has no Computer Files API.
- [x] No API key, token, cookie, signed URL, account email, account name, or wallet details are included in this pack.
- [x] No GitHub repository was created, no content was published, and HeyGen was not contacted.
