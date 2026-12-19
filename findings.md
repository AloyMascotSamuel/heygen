# Technical findings

**Evaluation date:** 19 December 2026  
**Purpose:** Document whether files visible in HeyGen Computer → Files can be listed and retrieved by a public HeyGen REST API from an automation workflow such as n8n.

## Executive summary

The practical goal was to let an automation inspect metadata for files created in HeyGen Computer and optionally retrieve an individual file or download URL. The account owner verified API-key authentication, `GET /v3/api_keys/self`, and `GET /v3/users/me`. `GET /v3/videos` returned `data: []` and `has_more: false`. In the web app, Projects → My Projects showed an empty state while Computer → Files showed 20 files. The Projects page and Computer Files table are separate UI views; the API calls below did not return the Computer Files table’s records.

A screenshot of an initial `GET /v3/assets?limit=100` call shows a “Field required” error. The user has now supplied the successful response after adding `username`; it contains 16 older assets with `has_more: false`. The sanitized repository copy verifies 8 colors, 4 images, 3 logos, and 1 video, with upload timestamps from 2023-06-09 to 2023-06-12 UTC. Those older brand assets do not match the recent Computer Files shown in the screenshot.

A Computer file’s `source.output_id` was tested against `GET /v3/models/videos/{video_id}`. The API returned 404 with “Video generation request not found.” The first captured request still had a `limit=100` query parameter from the previous node configuration. The account owner repeated the lookup without that parameter and received the same result; the clean rerun response is not included.

The current public reference documents video listing, model-video retrieval, and retrieval of an individual asset. It does not document a collection-list operation for Computer → Files. The tested `/v3/assets` request returned 16 assets, but the reference does not document that collection request or its pagination contract. The open product question is which supported operation lists and retrieves Computer Files.

## Surfaces observed

### Projects → My Projects

The supplied screenshot `Screenshot 2026-12-19 100356.png` shows the HeyGen Projects page, with the My Projects tab selected and the empty-state text “You have not created any videos yet.” This is a UI observation about that page at capture time.

![Projects page showing the My Projects empty state](evidence/screenshots/04-projects-empty-state.png)

### Computer → Files

The supplied screenshot `Screenshot 2026-12-19 100451.png` shows the Computer Files tab and a count of 20 files. The visible columns include name, model, type, creator, last modified, and size. Visible examples include `build_reference_video.py`, `AI_Employee_Explainer_Reference_Style.mp4`, `AI Employee Mascot Animation`, two `.webp` images, `premium_review.jpg`, and `build_premium.py`. The screenshots show separate Projects and Computer views; they do not establish that either view is the same collection as public API resources.

![HeyGen Computer Files table showing 20 files](evidence/screenshots/05-computer-files-list.png)

### HeyGen integration connected to ChatGPT

The account owner called the connected HeyGen integration’s `list_project_files` operation with `scope="all"` and `limit=100`; it returned 20 records with file metadata. This verifies the connected integration’s ability to list those files. The raw tool response is not in this repository, and the result does not establish that n8n can call the same operation or that it is a public REST endpoint.

### Public REST API

The tests used the API key in an `x-api-key` header. The endpoint set included current API-key metadata, current-user profile, video listing, an individual video lookup, and an asset-list attempt. Current official documentation confirms the public video list, current API-key, current-user, and MCP compatibility details (see [endpoint provenance](endpoint-provenance.md)).

## Test record

### 1. List videos

```http
GET https://api.heygen.com/v3/videos?limit=100
x-api-key: <stored securely in n8n>
```

The response shown in the workflow screenshot was:

```json
{
  "data": [],
  "has_more": false
}
```

The official list-videos documentation describes a paginated list of videos the caller can read. It also says to continue paging while `has_more` is true. In this run, `has_more` was false, so the returned page had no records. The endpoint returning no videos does not establish that the account had no files in Computer or that other API collections were empty.

The workflow’s Code node maps each `data` record to an n8n item. With an empty `data` array it returns `[]`; n8n’s default behavior then shows “No output data returned.” The screenshots show the HTTP node and Code node succeeded, with no output items from the Code node. This is expected for the present implementation.

![n8n Code node showing the empty response and no output data](evidence/screenshots/01-video-list-empty-code-output.png)

The workflow canvas and its scope note are visible here:

![n8n workflow overview](evidence/screenshots/02-workflow-overview.png)

### 2. Inspect API-key metadata

```http
GET https://api.heygen.com/v3/api_keys/self
x-api-key: <stored securely in n8n>
```

The supplied screenshot `Screenshot 2026-12-19 101608.png` shows a successful response with `key_name` set to `n8n-key`, `status` set to `active`, `scope_mode` set to `full`, a `*:*` scope, and null expiry fields. It also shows an account-specific key ID; that ID is intentionally omitted here. The screenshot retains a `limit=100` query parameter from the prior request. The current official documentation says this endpoint returns non-secret key metadata and scopes.

![API key self response with the key identifier intentionally not reproduced in text](evidence/screenshots/06-api-key-self-response.png)

### 3. Retrieve the current-user profile

```http
GET https://api.heygen.com/v3/users/me
x-api-key: <stored securely in n8n>
```

The account owner verified that this request succeeded and returned the account username and profile fields. The response also contains personal and billing information, so the raw payload is not included in the public repository. HeyGen documents this endpoint as returning profile and billing information.

### 4. Retrieve one Computer video by its output ID

```http
GET https://api.heygen.com/v3/models/videos/<REDACTED_COMPUTER_FILE_OUTPUT_ID>?limit=100
x-api-key: <stored securely in n8n>
```

HeyGen documents `GET /v3/models/videos/{video_id}` as the status and result lookup for videos created by `POST /v3/models/videos` ([Get HeyGen Video](https://www.heygen.com/docs/reference/get-heygen-video), [Create HeyGen Video](https://www.heygen.com/docs/reference/create-heygen-video)). The account owner supplied a Computer file’s `source.output_id` to this operation; the API returned 404 with “Video generation request not found.” The first captured request also carried an unrelated `limit=100` parameter. The account owner repeated the lookup without that parameter and received the same result. This proves that this Computer output ID was not accepted as a model-video ID; it does not establish how to retrieve the Computer file itself.

![Video lookup returned not found](evidence/screenshots/07-video-lookup-not-found.png)

### 5. List assets

The supplied screenshot `Screenshot 2026-12-19 102420.png` shows this initial request:

```http
GET https://api.heygen.com/v3/assets?limit=100
x-api-key: <stored securely in n8n>
```

The visible error says “Bad request - please check your parameters” / “Field required.” The screenshot does not show the required field name. The supplied `heygen_assets_16_response.json` confirms that the corrected request returned 16 assets with `has_more: false`: 8 `color`, 4 `image`, 3 `logo`, and 1 `video`. Their timestamps span 2023-06-09T07:40:27Z through 2023-06-12T04:04:33Z. The records include brand backgrounds, logos, color assets, and a logo animation. The sanitized copy at [evidence/api-responses/heygen_assets_16_response.sanitized.json](evidence/api-responses/heygen_assets_16_response.sanitized.json) preserves the response structure while replacing IDs, owner values, and URLs.

The current public reference documents individual asset retrieval at `GET /v3/assets/{asset_id}` ([Get Asset](https://www.heygen.com/docs/reference/get-asset)); it does not list a collection endpoint for `GET /v3/assets`. The account owner’s corrected `GET /v3/assets?username=…&limit=100` request returned the supplied 16-record response. The response verifies that this request worked; the public support status, filters, and pagination contract for the collection route remain undocumented in the reference reviewed.

![Initial asset-list request failed with a required-field error](evidence/screenshots/08-asset-list-missing-field.png)

### 6. HeyGen hosted MCP and automation

HeyGen’s current Help Center documentation says automation platforms such as n8n, Make, and Zapier cannot use the hosted MCP sign-in and recommends the HeyGen API with an API key for those cases. This concerns the hosted MCP OAuth sign-in flow. It does not prevent n8n from making supported REST API calls; the API-key requests above worked.

## Main discovery and product impact

The Computer Files view, Projects empty state, `/v3/videos` result, and 16-record `/v3/assets` response do not map to one discoverable programmatic collection in the evidence reviewed. An automation needs a documented operation to list Computer files, read their metadata, and retrieve file bytes or a temporary download URL. This investigation did not establish whether those operations exist, which identifier they require, or whether Computer Files is a separate resource.

## Recommended clarification from HeyGen

Please confirm whether a documented public REST API operation is available or planned to list the files shown in HeyGen Computer → Files, return their metadata, and retrieve a selected file or temporary download URL. Please also clarify which resource and identifier should be used for files produced by connected agents, and how `/v3/assets` is intended to relate to Computer Files.

## Limitations

- The raw current-user and ChatGPT-connected integration responses are not published. The account owner verified those results; this report identifies them as owner-confirmed rather than attaching the underlying payloads.
- The clean Computer-ID lookup rerun is owner-confirmed; the attached screenshot documents the earlier request with `limit=100`.
- UI screenshots document captured states. API support and resource mapping are based on the official reference links in [endpoint provenance](endpoint-provenance.md).
- No account data was changed, and no private media assets are included in this pack.
