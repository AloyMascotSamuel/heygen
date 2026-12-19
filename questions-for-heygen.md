# Questions for the HeyGen product and developer teams

1. Is there a documented public REST API endpoint for listing files shown in **HeyGen Computer → Files**?
2. If so, can it list all Computer file types, including generated videos, uploaded videos, images, audio, scripts/code, and other files?
3. Which metadata fields are supported, such as file ID, name, MIME type, file type, size, creation/update timestamps, project association, status, and source/output identifiers?
4. Is there a supported operation to retrieve one Computer file, or to obtain a temporary download URL or binary content?
5. For files created by connected agents, which identifier and API operation should developers use to retrieve the corresponding file?
6. Our `GET /v3/assets?username=…&limit=100` request returned 16 records, but the current API reference we reviewed documents individual asset retrieval rather than this collection-list route. Is this route supported for public use, and what are its filters, pagination rules, and relationship to Computer Files?
7. Given that hosted MCP OAuth sign-in is not available to n8n, is there a recommended API-key-based integration pattern for listing and retrieving Computer files from n8n or similar automation platforms?

## Suggested framing

We verified API-key authentication, video listing, and a 16-record response from the tested asset-list request. The current API reference documents individual model-video and asset retrieval, but does not document an operation to list HeyGen Computer → Files. Please identify the supported operation and resource IDs for listing Computer files and retrieving one file or its download URL.

