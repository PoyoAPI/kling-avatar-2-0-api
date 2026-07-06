# Production Notes

Use these examples from a backend service, not from browser code.

## Required Pattern

1. Keep `POYO_API_KEY` on the server.
2. Submit the generation task.
3. Store `data.task_id` in your database.
4. Poll status while testing.
5. Use `callback_url` webhooks in production.
6. Treat `finished` and `failed` as terminal states.

## Model-Specific Notes

- Only use avatar images and audio you have rights to use.
- Validate audio length and format before submitting jobs.
- Use webhooks for longer avatar renders so your app does not block.

## Reliability

- Retry only when the failure reason is transient.
- Avoid duplicate user charges by storing idempotency state in your own system.
- Copy final files to your own storage when your product needs long-term access.
