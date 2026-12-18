---
name: agy-media
description: Use agy (Gemini) to understand images, generate new images, or edit existing images, and to analyze audio or video files. Use when the user asks to describe, OCR, caption, generate, create, draw, edit, retouch or restyle a picture, or to summarize/transcribe audio or video.
---

# Media with agy

agy-mcp tools take only a text `prompt`; there is no attachment parameter. Media is passed **by absolute file path inside the prompt**, and agy reads and writes the files itself. No server change is required.

## Verified on agy 1.6.0 (Windows)

- **Understand an image:** "Look at the image C:\...\x.png and describe it" returns an accurate description.
- **Generate an image:** agy delegates to its `image-generator` subagent (`generate_image`) and saves the result to the requested path. The model's raw output may be JPEG; agy converts it when you ask for `.png`, so check the file really has the format you asked for.
- **Edit an image:** name the input and a *different* output path ("edit X.png ... save as Y.png, keep X.png"). The edit is done by `generate_image` with the input image.

Not verified: audio and video input. Try it, and if the result says the file cannot be read or the format is unsupported, report that rather than guessing.

## Procedure

1. Resolve every input to an absolute path that exists. A missing file makes agy answer that it does not exist, which looks like a normal result.
2. Set `cwd` (or add to `dirs`) to the directory containing the outputs so the agent may write there. With `isolated: true`, use absolute paths for everything.
3. Prompt shape: input path(s), the operation, the exact output path(s), and "Do not modify any other file. Tell me which tool you used and the final path."
4. Use `agy_run_sync` for one image; generation can take a minute or more, so use `agy_run` for batches. Never run several jobs that write the same output path.
5. Verify the result yourself: confirm the output exists, is non-empty and has the right format, and look at it before telling the user it is done.
6. Iterate with `conversation_id` ("make it warmer", "remove the text") to keep context.

## Limits to mention

- Image generation uses model quota; check `agy_usage` before batches.
- Inputs are read from disk by the agent, so only files it can reach work.
