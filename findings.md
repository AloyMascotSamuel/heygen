# Technical findings

**Evaluation date:** 19 December 2026  
**Purpose:** Document whether files visible in HeyGen Computer → Files can be listed and retrieved by a public HeyGen REST API from an automation workflow such as n8n.

## Executive summary

The practical goal was to let an automation run, inspect the metadata for files created in HeyGen Computer, and optionally retrieve an individual file or download URL. During the investigation, the API-key route authenticated, the API-key metadata and current-user endpoints returned successfully, and the public video-list endpoint returned a valid empty result. The HeyGen Projects page showed no videos in My Projects, while Computer → Files showed 20 files. This indicates that those views should be treated as distinct unless HeyGen confirms otherwise.

A screenshot of an initial `GET /v3/assets?limit=100` call shows a “Field required” error. The user has now supplied the successful response after adding `username`; it contains 16 older assets with `has_more: false`. The sanitized repository copy verifies 8 colors, 4 images, 3 logos, and 1 video, with upload timestamps from 2023-06-09 to 2023-06-12 UTC. Those older brand assets do not match the recent Computer Files shown in the screenshot.

A Computer file’s `source.output_id` was tested against `GET /v3/models/videos/{id}`. The captured n8n screen shows a 404 and “Video generation request not found.” That captured request still had a `limit=100` query parameter from the previous node configuration. The user confirms the lookup was repeated without that parameter and returned the same not-found result; the clean rerun response is not included, so the screenshot documents only the first attempt.

The strongest supported conclusion is that the tests and current public documentation review have not identified a documented public REST operation for listing and retrieving the Computer Files collection. This remains an open product/API question, not a claim that such an endpoint does not exist.

## Surfaces observed

### Projects → My Projects

The supplied screenshot `Screenshot 2026-12-19 100356.png` shows the HeyGen Projects page, with the My Projects tab selected and the empty-state text “You have not created any videos yet.” This is a UI observation about that page at capture time.

![Projects page showing the My Projects empty state](evidence/screenshots/04-projects-empty-state.png)

### Computer → Files

The supplied screenshot `Screenshot 2026-12-19 100451.png` shows the Computer Files tab and a count of 20 files. The visible columns include name, model, type, creator, last modified, and size. Visible examples include `build_reference_video.py`, `AI_Employee_Explainer_Reference_Style.mp4`, `AI Employee Mascot Animation`, two `.webp` images, `premium_review.jpg`, and `build_premium.py`. The context brief associates the files with an AI Employee Explainer project; the screenshot itself does not establish that the Computer table is the same resource collection as Projects or `/v3/assets`.

![HeyGen Computer Files table showing 20 files](evidence/screenshots/05-computer-files-list.png)

### HeyGen integration connected to ChatGPT

The context brief reports that the connected HeyGen integration’s `list_project_files` operation, called with `scope="all"` and `limit=100`, returned 20 file records and metadata including item ID, name, type, MIME type, status, size, timestamps, project fields, source/output fields, and agent client. The raw tool output was not supplied for direct inspection. This is evidence reported in the brief, not evidence that n8n can call the same operation or that it is a public REST endpoint.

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

The context brief reports that the request succeeded and returned a username, email, name fields, and billing/wallet fields. No response screenshot or raw JSON for this call was supplied. The endpoint is documented by HeyGen as returning profile and billing information. Account identifiers and billing details are excluded from this pack.

### 4. Retrieve one Computer video by its output ID

```http
GET https://api.heygen.com/v3/models/videos/<REDACTED_COMPUTER_FILE_OUTPUT_ID>?limit=100
x-api-key: <stored securely in n8n>
```

The supplied screenshot `Screenshot 2026-12-19 102030.png` shows a 404-style error card reading “The resource you are requesting could not be found” and “Video generation request not found.” The context brief identifies the path ID as a `source.output_id` from the Computer file named “AI Employee Mascot Animation”; the ID is not repeated here. The screenshot also shows `limit=100` still configured. Remove that unrelated query parameter and rerun if a definitive endpoint/identifier compatibility result is needed.

The result says that the tested identifier was not recognized as a video generation request by this route. It does not show that the file is inaccessible through every route or that the ID cannot be used with another resource operation.

![Video lookup returned not found](evidence/screenshots/07-video-lookup-not-found.png)

### 5. List assets

The supplied screenshot `Screenshot 2026-12-19 102420.png` shows this initial request:

```http
GET https://api.heygen.com/v3/assets?limit=100
x-api-key: <stored securely in n8n>
```

The visible error says “Bad request - please check your parameters” / “Field required.” The screenshot does not show the required field name. The supplied `heygen_assets_16_response.json` confirms that the corrected request returned 16 assets with `has_more: false`: 8 `color`, 4 `image`, 3 `logo`, and 1 `video`. Their timestamps span 2023-06-09T07:40:27Z through 2023-06-12T04:04:33Z. The records include brand backgrounds, logos, color assets, and a logo animation. The sanitized copy at [evidence/api-responses/heygen_assets_16_response.sanitized.json](evidence/api-responses/heygen_assets_16_response.sanitized.json) preserves the response structure while replacing IDs, owner values, and URLs.

The current public API reference we reviewed documents asset upload operations, but we did not locate an official reference for `GET /v3/assets` or its `username` parameter. We verified that the corrected request returned the supplied 16-record response; the endpoint's official support status, filters, and pagination contract remain unconfirmed.

![Initial asset-list request failed with a required-field error](evidence/screenshots/08-asset-list-missing-field.png)

### 6. HeyGen hosted MCP and automation

HeyGen’s current Help Center documentation says automation platforms such as n8n, Make, and Zapier cannot use the hosted MCP sign-in and recommends the HeyGen API with an API key for those cases. This concerns the hosted MCP OAuth sign-in flow. It does not prevent n8n from making supported REST API calls; the API-key requests above worked.

## Main discovery and product impact

The visible Computer Files collection, the Projects empty state, the `/v3/videos` result, and the verified `/v3/assets` result do not currently line up as one discoverable programmatic collection. For an automation workflow to inspect and route agent-created work, developers need a documented way to list Computer files, retrieve their metadata, and obtain file bytes or a temporary download URL. The tests have not established whether those capabilities exist, whether another identifier is needed, or whether the Computer collection is intentionally separate.

## Recommended clarification from HeyGen

Please confirm whether a documented public REST API operation is available or planned to list the files shown in HeyGen Computer → Files, return their metadata, and retrieve a selected file or temporary download URL. Please also clarify which resource and identifier should be used for files produced by connected agents, and how `/v3/assets` is intended to relate to Computer Files.

## Limitations

- The current-user response and ChatGPT-connected `list_project_files` result were not supplied as raw payloads. The asset-list response is available in sanitized form in this pack.
- The screenshot of the Computer file lookup shows the original request with `limit=100`; a clean rerun with the same reported result is user-confirmed but its response is not attached.
- The supplied screenshots show visible UI state at capture time and do not independently prove a general API contract.
- No account data was changed, and no private media assets are included in this pack.
