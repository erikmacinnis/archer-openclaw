---
name: "telegram-image-sharing"
description: "Share local images to Telegram reliably via media/document attachments."
---

# Telegram Image Sharing

Use this skill when Erik asks to share, send, attach, deliver, or post a generated/local image in the active Telegram chat.

## Core Rule

For Telegram delivery, send the image as a file/media/document attachment with a short caption. Do not rely on the plain `image` field when the goal is to deliver a generated local file; it can fail silently in this environment.

## Workflow

1. Confirm the local image path exists.
2. Prefer PNG/JPEG/WebP originals; do not recompress unless the file is too large or Erik asks.
3. Use `message(action="send")` to the current conversation.
4. Attach the local file using the structured attachment/media/document route available in the current message tool schema.
5. Include a short caption naming the image or slide.
6. After sending, report success only after the tool returns `ok: true` or a provider file id/reference.

## Recommended Message Shape

When the current `message` tool supports structured attachments, use a shape equivalent to:

```json
{
  "action": "send",
  "message": "Sophia slide 2 is ready.",
  "attachments": [
    {
      "type": "document",
      "path": "/absolute/path/to/image.png",
      "filename": "image.png",
      "mimeType": "image/png"
    }
  ]
}
```

If the runtime exposes `media` or `document` fields instead of `attachments`, use the equivalent file/document upload field with the same absolute local path and MIME type.

## Internal Image Generation Events

When an OpenClaw image generation completion event includes generated media paths, forward every generated image path to Telegram with `message(action="send")` and the structured attachment route. Keep internal routing details private. A normal caption is enough.

## Verification

A successful Telegram image send usually returns `ok: true` plus a Telegram file reference or message id. If the send appears to succeed but no attachment reaches chat, retry as a document/file upload rather than a plain inline image.

## Safety

Only send to the active Telegram review thread unless Erik explicitly asks to send somewhere else. Do not post or schedule externally without explicit approval.
