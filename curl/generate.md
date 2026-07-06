# Kling Avatar 2.0 cURL Examples

Use these requests to submit a Kling Avatar 2.0 task and poll for the result.

## Generate

```bash
export POYO_API_KEY="YOUR_POYO_API_KEY_HERE"
export POYO_BASE_URL="https://api.poyo.ai"

curl --fail-with-body --request POST \
  --url "$POYO_BASE_URL/api/generate/submit" \
  --header "Authorization: Bearer $POYO_API_KEY" \
  --header "Content-Type: application/json" \
  --data '{
  "model": "kling-avatar-2.0/standard",
  "input": {
    "prompt": "Natural product presenter avatar, calm delivery, subtle head movement, realistic mouth sync, no text, no logo, no watermark.",
    "image_url": "https://example.com/avatar-reference.png",
    "audio_url": "https://example.com/narration.mp3",
    "duration": 8,
    "aspect_ratio": "16:9"
  }
}'
```

Store the returned `data.task_id`, then poll:

```bash
curl --fail-with-body --request GET \
  --url "$POYO_BASE_URL/api/generate/status/task-unified-example" \
  --header "Authorization: Bearer $POYO_API_KEY"
```

## Pro Quality Path

```json
{
  "model": "kling-avatar-2.0/pro",
  "input": {
    "prompt": "Friendly tutorial presenter with natural expression and clear mouth sync, no text, no logo, no watermark.",
    "image_url": "https://example.com/avatar-reference.png",
    "audio_url": "https://example.com/narration.mp3",
    "duration": 8,
    "aspect_ratio": "16:9"
  }
}
```

## Expected Submit Response

```json
{
  "code": 200,
  "data": {
    "task_id": "task-unified-example",
    "status": "not_started",
    "created_time": "2026-07-06T08:00:00"
  }
}
```

## Expected Status Response

```json
{
  "code": 200,
  "data": {
    "task_id": "task-unified-example",
    "status": "finished",
    "progress": 100,
    "files": [
      {
        "file_url": "https://storage.poyo.ai/generated/output-file",
        "file_type": "media"
      }
    ],
    "error_message": null
  }
}
```
