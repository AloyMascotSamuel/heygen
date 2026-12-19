# Endpoint provenance and documentation review

**Documentation review date:** 19 December 2026. Links below point to HeyGen sources. Search results and documentation can change; recheck before external publication.

| Endpoint or integration | Official source found? | What the source supports | How this pack describes it |
|---|---|---|---|
| `GET /v3/videos` | Yes — [List Videos](https://www.heygen.com/docs/reference/list-videos) | Returns paginated videos the caller can read; uses `x-api-key`; supports `limit`, `token`, `folder_id`, and `title`; continue while `has_more` is true | Officially documented. Our response was empty for the captured request; this does not generalize to other collections |
| `GET /v3/api_keys/self` | Yes — [Get Current API Key](https://developers.heygen.com/docs/reference/get-current-api-key) | Returns non-secret metadata, expiration, and permission scopes for the key used | Officially documented; screenshot showed successful response |
| `GET /v3/users/me` | Yes — [Get Current User](https://developers.heygen.com/docs/reference/get-current-user) | Returns authenticated-user profile and billing information | Officially documented; success is reported in the context brief, but the response payload was not attached |
| `GET /v3/models/videos/{id}` | Not confirmed in current official reference during this review | The screenshot and context brief establish a request to this route and a “Video generation request not found” response for one ID; they do not prove broader endpoint behavior | Record as a tested route/identifier combination, with a leftover `limit=100` query parameter caveat |
| `GET /v3/assets` | No official listing reference found during this review | Current official references found describe asset upload operations such as `POST /v3/assets` and direct-upload endpoints. That does not establish a public list operation | The initial GET error is screenshot evidence; the supplied corrected response verifies 16 records. Endpoint support status, filters, and pagination contract remain unconfirmed |
| `GET /v3/assets/direct-uploads/...` | Related official upload documentation exists | Asset upload endpoints exist; this is not a listing API | Do not conflate upload support with listing Computer Files |
| HeyGen hosted MCP OAuth | Yes — [What Is HeyGen MCP and How to Use It](https://help.heygen.com/en/articles/18991499-what-is-heygen-mcp-and-how-to-use-it) | Says automation tools such as Make, n8n, and Zapier cannot use this sign-in and recommends the API with an API key | Official limitation of the hosted MCP sign-in flow; separate from REST API support |

## Documentation scope

This review confirms that HeyGen documents video listing, API-key metadata, current-user lookup, asset upload operations, and the hosted MCP sign-in limitation. The supplied response confirms the tested `GET /v3/assets` call returned 16 records, but we did not find an official public reference for that listing behavior or for listing the Computer Files collection. Absence from this review is not proof that an endpoint does not exist; HeyGen should confirm the supported operation and resource mapping.
