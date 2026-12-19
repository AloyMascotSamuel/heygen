# Questions for the HeyGen product and developer teams

1. Is there a documented public REST API endpoint for listing files shown in **HeyGen Computer → Files**?
2. If so, can it list all Computer file types, including generated videos, uploaded videos, images, audio, scripts/code, and other files?
3. Which metadata fields are supported, such as file ID, name, MIME type, file type, size, creation/update timestamps, project association, status, and source/output identifiers?
4. Is there a supported operation to retrieve one Computer file, or to obtain a temporary download URL or binary content?
5. For files created by connected agents, which identifier and API operation should developers use to retrieve the corresponding file?
6. Is `GET /v3/assets` a supported public endpoint? If so, what is its status, supported query/filter set, pagination behavior, and intended relationship to Computer Files?
7. Given that hosted MCP OAuth sign-in is not available to n8n, is there a recommended API-key-based integration pattern for listing and retrieving Computer files from n8n or similar automation platforms?

## Suggested framing

We confirmed API-key authentication and several read operations, but have not yet identified a documented public REST operation that exposes the Computer Files collection. Could you clarify whether this collection is intentionally separate from the public video and asset resources, and whether a supported listing and retrieval API is available or planned?

