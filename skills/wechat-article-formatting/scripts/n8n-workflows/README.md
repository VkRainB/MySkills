# n8n Workflows

[image-upload.json](image-upload.json) and [create-draft.json](create-draft.json) are inactive webhook examples. Neither calls WeChat. Do not activate them as-is or return the incoming request, which can include credentials and article content.

Before use, configure authentication, connect the appropriate service, and change `onReceived` to **Using 'Respond to Webhook' Node**. Return only the operation result after the service finishes. See the [workflow setup and response contract](../../references/features-n8n-setup.md).

## Expected Payloads

Image upload (POST JSON):

```json
{
  "image": "<base64>",
  "filename": "cover.png",
  "type": "permanent"
}
```

Create draft (POST JSON):

```json
{
  "title": "Article title",
  "content": "<html>",
  "author": "",
  "digest": "",
  "thumb_media_id": "",
  "content_source_url": ""
}
```
