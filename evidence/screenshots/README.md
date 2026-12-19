# Screenshot evidence

These eight files are redacted copies of the screenshots supplied for this evaluation. They retain the original image dimensions. `03-video-list-empty-code-output-duplicate.png` is a second capture of the same Code-node result shown in screenshot 01, so it is kept for completeness but is not separate evidence.

| File | Evidence | Related test |
|---|---|---|
| `01-video-list-empty-code-output.png` | Empty `/v3/videos` data array and n8n Code node showing no output | T1 |
| `02-workflow-overview.png` | Manual Trigger → Get All HeyGen Videos → Flatten Video Results; scope note | T1 |
| `03-video-list-empty-code-output-duplicate.png` | Duplicate capture of the Code-node empty result | T1 |
| `04-projects-empty-state.png` | Projects → My Projects empty state | T6 |
| `05-computer-files-list.png` | Computer → Files shows 20 files and file metadata columns | T6 |
| `06-api-key-self-response.png` | API key status, scope, and expiry fields | T2 |
| `07-video-lookup-not-found.png` | Video lookup error and inherited `limit=100` query parameter | T4 |
| `08-asset-list-missing-field.png` | Initial `/v3/assets` request and “Field required” error | T5a |

## Sharing status

The public copies blur the browser tabs and address bars, hide the browser and HeyGen profile images, and obscure the API key ID, video output ID, and Computer file names and thumbnails. The workflow results, endpoint/error text, 20-file count, and file metadata columns remain visible. The unmodified supplied screenshots are kept locally in the ignored `evidence/source-screenshots/` folder. Earlier public commits still contain the unredacted images; removing those versions would require rewriting repository history.
