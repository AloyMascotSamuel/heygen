# Endpoint provenance and documentation review

**Documentation review date:** 19 December 2026. Links below point to HeyGen sources. Search results and documentation can change; recheck before external publication.

| Endpoint or integration | Official source found? | What the source supports | How this pack describes it |
|---|---|---|---|
| `GET /v3/videos` | Yes — [List Videos](https://www.heygen.com/docs/reference/list-videos) | Returns paginated videos the caller can read; uses `x-api-key`; supports `limit`, `token`, `folder_id`, and `title`; continue while `has_more` is true | Officially documented. Our response was empty for the captured request; this does not generalize to other collections |
| `GET /v3/api_keys/self` | Yes — [Get Current API Key](https://developers.heygen.com/docs/reference/get-current-api-key) | Returns non-secret metadata, expiration, and permission scopes for the key used | Officially documented; screenshot showed successful response |
| `GET /v3/users/me` | Yes — [Get Current User](https://developers.heygen.com/docs/reference/get-current-user) | Returns authenticated-user profile and billing information | Officially documented; the account owner verified success. The personal/billing response is not published |
| `GET /v3/models/videos/{video_id}` | Yes — [Get HeyGen Video](https://www.heygen.com/docs/reference/get-heygen-video); creation reference: [Create HeyGen Video](https://www.heygen.com/docs/reference/create-heygen-video) | Retrieves a HeyGen Video generation created through `POST /v3/models/videos`; returns generation status and completed video details | The route is documented. The tested Computer `source.output_id` was not accepted as this resource’s model-video ID; the clean rerun returned the same 404, as confirmed by the account owner |
| `GET /v3/assets` | No collection-list reference found during this review | The current reference documents [Get Asset](https://www.heygen.com/docs/reference/get-asset) for one asset by ID and asset-upload operations; it does not document a collection-list route | The corrected request returned 16 records. That verifies the response; the collection route’s published status, filters, and pagination contract are not documented in the reference reviewed |
| `GET /v3/assets/direct-uploads/...` | Related official upload documentation exists | Asset upload endpoints exist; this is not a listing API | Do not conflate upload support with listing Computer Files |
| HeyGen hosted MCP OAuth | Yes — [What Is HeyGen MCP and How to Use It](https://help.heygen.com/en/articles/18991499-what-is-heygen-mcp-and-how-to-use-it) | Says automation tools such as Make, n8n, and Zapier cannot use this sign-in and recommends the API with an API key | Official limitation of the hosted MCP sign-in flow; separate from REST API support |

## Documentation scope

The current API reference documents video listing, individual model-video retrieval, individual asset retrieval, API-key metadata, and current-user lookup. The account owner’s corrected `GET /v3/assets` request returned 16 records, but the reference reviewed does not document that collection-list route or an operation to list HeyGen Computer Files. Ask HeyGen to identify the supported Computer Files collection and retrieval operations.
