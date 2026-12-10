# Yunzao models and parameters

Base URL: `https://yunzao.qzz.io`

All models use the same async flow: submit, poll, download. Image models use `/v1/images`. Video models use `/v1/videos`. `scripts/yunzao.py` handles this for you.

Status values: `queued`, `in_progress`, `completed`, `failed`.

## Image models

Confirmed parameters (documented for `banana-2.1`):

| Parameter | Required | Values |
|---|---|---|
| `prompt` | yes | text |
| `resolution` | yes | `1k`, `2k`, `4k` |
| `ratio` | yes | `1:1`, `3:4`, `4:5`, `1:8`, `16:9`, `3:2`, `21:9`, `8:1`, `9:16`, `2:3`, `1:4`, `4:3`, `5:4`, `4:1` |
| `images` | no | up to 14 reference image URLs |

Models:

| Model | Parameter status |
|---|---|
| `banana-2.1` | confirmed (above) |
| `banana-pro` | same format, not individually verified |
| `gemini-nano-banana-3` | same format, not individually verified |
| `gpt-image-2.6` | same format, not individually verified |
| `gpt-image-2.5` | same format, not individually verified |
| `image-2.5-flare` | same format, not individually verified |
| `image-2.5-sunburst` | same format, not individually verified |
| `image-2.6-flare` | same format, not individually verified |
| `image-2.6-sunburst` | same format, not individually verified |
| `seedream-5.5` | same format, not individually verified |
| `seedream-5.0-pro` | same format, not individually verified |

If a model rejects a value (for example a ratio or `4k`), report the server error to the user and try a value from the confirmed list. Do not guess other values.

## Video models

Confirmed parameters (documented for `seedance-2.0`):

| Parameter | Required | Values |
|---|---|---|
| `prompt` | yes | text |
| `modeType` | yes | `text2video`, `mixed2video`, `frames2video` (needs exactly 2 images) |
| `duration` | yes | integer, 4 to 15 seconds |
| `resolution` | no | `480p`, `720p`, `1080p` |
| `ratio` | no | `9:16`, `16:9`, `1:1`, `4:3`, `3:4` |
| `images` | no | up to 9 URLs |
| `videos` | no | up to 3 URLs |
| `audios` | no | up to 3 URLs |

Models:

| Model | Parameter status |
|---|---|
| `seedance-2.0` | confirmed (above) |
| `seedance-2.5` | same format, not individually verified |
| `seedance-2.0-mini` | same format, not individually verified |
| `seedance-2.5-flash` | same format, not individually verified |
| `wan3.0-video` | same format, not individually verified |
| `happywan` | same format, not individually verified |
| `gemini-omni-1.2-flash` | same format, not individually verified |
| `grok-imagine-video-1.5-preview` | same format, not individually verified |

Other video models may support fewer modes, shorter durations, or different resolutions. If the server rejects a request, report the error message exactly and adjust only with the user's agreement.

## Response fields

- Submit response: `task_id`, `status`, `progress`.
- Finished task: `metadata.url` is the result link (Yunzao link).
- Failed task: `metadata.code` and `metadata.message` hold the error.
