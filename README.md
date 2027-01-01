# Seedance 2.0 API

loopling sells the Seedance 2.0 API pay as you go, with no subscription: <!-- prices:start line model=seedance-2.0 -->$0.0541 a second at 480p, $0.1164 at 720p, $0.2881 at 1080p and $0.5980 at 4K<!-- prices:end -->, audio included. Seedance 2.0 Fast costs <!-- prices:start line model=seedance-2.0-fast -->$0.0375 a second at 480p and $0.0810 at 720p<!-- prices:end -->, and Seedance 2.0 Mini <!-- prices:start line model=seedance-2.0-mini -->$0.0270 a second at 480p and $0.0582 at 720p<!-- prices:end -->. Seedance 2.0 Fast is <!-- prices:start below model=seedance-2.0-fast -->33%<!-- prices:end --> below the official price, the other two <!-- prices:start below model=seedance-2.0 -->23%<!-- prices:end -->.

**Same model. Less per second.**
By REST API: text, frames or references in, an MP4 with sound out, up to 15 seconds a clip and up to 4K. One key, three calls.

[Get a key](https://loopling.ai/developers/keys) · [Model page](https://loopling.ai/developers/models/seedance-2.0) · [Every price](https://loopling.ai/developers/pricing) · [API docs](https://loopling.ai/developers/docs/create-video-generation)

Newer models on the same key: [Seedance 2.6](https://github.com/loopling-ai/seedance-2.6-api) and [Seedance 2.5](https://github.com/loopling-ai/seedance-2.5-api), up to 30 seconds a clip.

<a href="https://loopling.ai/developers/models/seedance-2.0"><img src="assets/seedance-2.0-linen.webp" width="640" alt="A woman in a red dress hangs white linen on a balcony against a low sun. Made with Seedance 2.0. Footage: ByteDance"></a>

Footage: ByteDance, who makes the model. The still is theirs and is not covered by this repository's MIT license.

## Seedance 2.0 API pricing per second

<!-- prices:start table models=seedance-2.0,seedance-2.0-fast,seedance-2.0-mini -->
| Model | `model` | 480p | 720p | 1080p | 4K | Length |
| --- | --- | ---: | ---: | ---: | ---: | --- |
| Seedance 2.0 | `seedance-2.0` | $0.0541 | $0.1164 | $0.2881 | $0.5980 | 4–15 s |
| Seedance 2.0 Fast | `seedance-2.0-fast` | $0.0375 | $0.0810 | – | – | 4–15 s |
| Seedance 2.0 Mini | `seedance-2.0-mini` | $0.0270 | $0.0582 | – | – | 4–15 s |

US dollars per second of video, audio included. From [`/v1/models`](https://loopling.ai/v1/models), read on January 1, 2027.
<!-- prices:end -->

Text to video and image to video cost the same. A failed clip costs nothing.

The live list, no key needed:

```bash
curl https://loopling.ai/v1/models
```

## Seedance 2.0 cost per video

<!-- prices:start ladder model=seedance-2.0 seconds=4,5,8,10,15 -->
| Clip | 480p | 720p | 1080p | 4K |
| --- | ---: | ---: | ---: | ---: |
| 4 s | $0.22 | $0.47 | $1.16 | $2.40 |
| 5 s | $0.28 | $0.59 | $1.45 | $2.99 |
| 8 s | $0.44 | $0.94 | $2.31 | $4.79 |
| 10 s | $0.55 | $1.17 | $2.89 | $5.98 |
| 15 s | $0.82 | $1.75 | $4.33 | $8.97 |

Seedance 2.0, audio included. From [`/v1/models`](https://loopling.ai/v1/models), read on January 1, 2027.
<!-- prices:end -->

A 10-second clip on Seedance 2.0 Fast: <!-- prices:start clip model=seedance-2.0-fast seconds=10 -->$0.38 at 480p and $0.81 at 720p<!-- prices:end -->. On Seedance 2.0 Mini: <!-- prices:start clip model=seedance-2.0-mini seconds=10 -->$0.27 at 480p and $0.59 at 720p<!-- prices:end -->. More lengths, and clips with a reference video: [docs/pricing.md](docs/pricing.md).

By the minute, and what a reference video, an edit or an extend adds: [Seedance 2.0 API pricing](https://loopling.ai/developers/guides/seedance-2.0-api-pricing).

## Seedance 2.0 official API pricing, and ours

The Seedance 2.0 API costs <!-- prices:start line model=seedance-2.0 -->$0.0541 a second at 480p, $0.1164 at 720p, $0.2881 at 1080p and $0.5980 at 4K<!-- prices:end --> on loopling, against the official $0.0703, $0.1512, $0.3742 and $0.7776. The model's maker sells it by the token: one second of a 16:9 clip takes width × height × 24 ÷ 1,024 tokens, and at 480p these models render 864 × 496. In dollars per second, sound included:

| Model | Size | Official, per million tokens | Official, per second | loopling, per second |
| --- | --- | ---: | ---: | ---: |
| Seedance 2.0 | 480p | $7.00 | $0.0703 | <!-- prices:start rate model=seedance-2.0 resolution=480p -->$0.0541<!-- prices:end --> |
| Seedance 2.0 | 720p | $7.00 | $0.1512 | <!-- prices:start rate model=seedance-2.0 resolution=720p -->$0.1164<!-- prices:end --> |
| Seedance 2.0 | 1080p | $7.70 | $0.3742 | <!-- prices:start rate model=seedance-2.0 resolution=1080p -->$0.2881<!-- prices:end --> |
| Seedance 2.0 | 4K | $4.00 | $0.7776 | <!-- prices:start rate model=seedance-2.0 resolution=4k -->$0.5980<!-- prices:end --> |
| Seedance 2.0 Fast | 480p | $5.60 | $0.0562 | <!-- prices:start rate model=seedance-2.0-fast resolution=480p -->$0.0375<!-- prices:end --> |
| Seedance 2.0 Fast | 720p | $5.60 | $0.1210 | <!-- prices:start rate model=seedance-2.0-fast resolution=720p -->$0.0810<!-- prices:end --> |
| Seedance 2.0 Mini | 480p | $3.50 | $0.0352 | <!-- prices:start rate model=seedance-2.0-mini resolution=480p -->$0.0270<!-- prices:end --> |
| Seedance 2.0 Mini | 720p | $3.50 | $0.0756 | <!-- prices:start rate model=seedance-2.0-mini resolution=720p -->$0.0582<!-- prices:end --> |

Official prices for a clip with no reference video. On loopling there are no tokens to count: you pay per second.

## Seedance 2.0, 2.0 Fast or 2.0 Mini

<!-- prices:start limits models=seedance-2.0,seedance-2.0-fast,seedance-2.0-mini -->
| Model | `model` | Resolutions | Length | Frames | References | Does | Sound |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Seedance 2.0 | `seedance-2.0` | 480p, 720p, 1080p, 4K | 4–15 s | yes | 9 images, 3 videos, 3 audio | new clip, extend, edit | on or off |
| Seedance 2.0 Fast | `seedance-2.0-fast` | 480p, 720p | 4–15 s | yes | 9 images, 3 videos, 3 audio | new clip, extend, edit | on or off |
| Seedance 2.0 Mini | `seedance-2.0-mini` | 480p, 720p | 4–15 s | yes | 9 images, 3 videos, 3 audio | new clip, extend, edit | on or off |
<!-- prices:end -->

- **1080p or 4K:** `seedance-2.0`. The other two stop at 720p.
- **The lowest price per second:** `seedance-2.0-mini`, <!-- prices:start rate model=seedance-2.0-mini resolution=720p -->$0.0582<!-- prices:end --> at 720p.
- **In between:** `seedance-2.0-fast`, <!-- prices:start rate model=seedance-2.0-fast resolution=720p -->$0.0810<!-- prices:end --> at 720p, against <!-- prices:start rate model=seedance-2.0 resolution=720p -->$0.1164<!-- prices:end --> on Seedance 2.0.

All three take the same request: only `model` changes. Frames or references, not both in one request. Aspect ratios: `21:9`, `16:9`, `4:3`, `1:1`, `3:4`, `9:16` and `adaptive`. The prompt holds up to <!-- prices:start chars model=seedance-2.0 -->4,000<!-- prices:end --> characters.

## What it does not take

Each of these answers `400` before anything is charged, with a sentence that says what to send instead.

- No clip longer than 15 seconds. For up to 30, send `seedance-2.5` or `seedance-2.6`.
- No 1080p or 4K on Fast and Mini (`unsupported_resolution`).
- No frames and references in one request (`conflicting_references`).
- No sound as the only reference: send an image or a video beside it (`reference_limit`).
- No more than 15 seconds of reference video in all.
- No `adaptive` ratio at 4K without a first frame, nor on 2.0 and 2.0 Fast from reference videos alone: name a ratio.
- No `draft`. Drafts are Seedance 2.5's.
- No watermark: `"watermark": true` is refused.

Every model's limits: [Models & pricing](https://loopling.ai/developers/docs/models).

## Quickstart

### Seedance 2.0 in Claude Code, Codex and Cursor

Add our MCP server, sign in with your browser, and ask for a clip in the chat, from words or from your own picture. You need no API key, only one top-up, from $10.

Claude Code: run this in a terminal, then type `/mcp` in Claude Code, pick loopling and sign in.

```bash
claude mcp add --transport http --scope user loopling https://loopling.ai/mcp
```

Codex: run this in a terminal, then sign in on the page it opens.

```bash
codex mcp add loopling --url https://loopling.ai/mcp
```

Cursor, Gemini CLI, Claude's chat, and how to set what each may spend: [video generation MCP server](https://github.com/loopling-ai/video-generation-mcp).

### Seedance 2.0 from your own code

You need a loopling account with one completed top-up, from $10, then a key from [API keys](https://loopling.ai/developers/keys). Set it as `LOOPLING_API_KEY`. As pasted, each of these makes 5 seconds at 720p, for <!-- prices:start cost model=seedance-2.0 resolution=720p seconds=5 -->$0.59<!-- prices:end -->.

### curl

It submits, prints the id, reads the status every 5 seconds, then saves the MP4. After a 429, a 5xx or a lost connection it reads again. It needs `curl` and `jq`. Stopped it early? The clip is still made: [read it by its id](https://loopling.ai/developers/docs/get-video-generation).

```bash
R=$(curl -sS https://loopling.ai/v1/video/generations \
  -H "Authorization: Bearer $LOOPLING_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "seedance-2.0",
    "prompt": "At dawn on a misty lake, an old fisherman hauls a net into his wooden boat; the camera pushes in slowly from the bow. Lapping water and creaking oars.",
    "aspect_ratio": "16:9",
    "resolution": "720p",
    "duration": 5
  }')
ID=$(printf '%s' "$R" | jq -r '.id // empty')
echo "${ID:-$R}"

s=${ID:+queued}
while [ "$s" = queued ] || [ "$s" = running ]; do
  sleep 5
  R=$(curl -sS -w '%{http_code}' https://loopling.ai/v1/video/generations/$ID \
    -H "Authorization: Bearer $LOOPLING_API_KEY")
  case "$R" in *429|*5??) continue ;; esac
  s=$(printf '%s' "${R%???}" | jq -r '.error.message // .status')
  s=${s:-running}
done

[ "$s" = succeeded ] && curl -fL https://loopling.ai/v1/video/generations/$ID/content \
  -H "Authorization: Bearer $LOOPLING_API_KEY" \
  -o fisherman.mp4
[ -z "$ID" ] || [ "$s" = succeeded ] || echo "Generation $ID ended: $s"
```

### Python

```python
import os
import time

import requests

API = "https://loopling.ai/v1/video/generations"
HEADERS = {"Authorization": f"Bearer {os.environ['LOOPLING_API_KEY']}"}

# 1. Submit
res = requests.post(
    API,
    headers=HEADERS,
    json={
        "model": "seedance-2.0",
        "prompt": "At dawn on a misty lake, an old fisherman hauls a net into his wooden boat; the camera pushes in slowly from the bow. Lapping water and creaking oars.",
        "aspect_ratio": "16:9",
        "resolution": "720p",
        "duration": 5,
    },
)
if res.status_code != 202:
    raise SystemExit(res.text)  # the error says which field to fix
generation_id = res.json()["id"]
print("Submitted", generation_id)

# 2. Poll every 5 seconds
while True:
    poll = requests.get(f"{API}/{generation_id}", headers=HEADERS)
    if poll.status_code >= 429:  # on a 429 or a 5xx, read again
        time.sleep(5)
        continue
    poll.raise_for_status()
    gen = poll.json()
    if gen["status"] == "succeeded":
        break
    if gen["status"] in ("failed", "cancelled"):
        raise SystemExit(f"{gen['status']}: {(gen.get('error') or {}).get('message', '')}")
    time.sleep(5)

# 3. Download. The link is valid for 7 days.
with open("fisherman.mp4", "wb") as f:
    f.write(requests.get(gen["video"]["url"]).content)
print("Saved fisherman.mp4")
```

### Node

Node 18 or later. No package to install.

```javascript
import fs from 'node:fs'

const API = 'https://loopling.ai/v1/video/generations'
const key = process.env.LOOPLING_API_KEY
if (!key) throw new Error('Set LOOPLING_API_KEY first.')
const headers = { Authorization: `Bearer ${key}` }

// 1. Submit
const res = await fetch(API, {
  method: 'POST',
  headers: { ...headers, 'Content-Type': 'application/json' },
  body: JSON.stringify({
    model: 'seedance-2.0',
    prompt: 'At dawn on a misty lake, an old fisherman hauls a net into his wooden boat; the camera pushes in slowly from the bow. Lapping water and creaking oars.',
    aspect_ratio: '16:9',
    resolution: '720p',
    duration: 5,
  }),
})
const generation = await res.json()
if (!res.ok) throw new Error(generation.error?.message ?? `HTTP ${res.status}`)
console.log('Submitted', generation.id)

// 2. Poll every 5 seconds
let gen
for (;;) {
  const poll = await fetch(`${API}/${generation.id}`, { headers })
  if (poll.status >= 429) { // on a 429 or a 5xx, read again
    await new Promise((r) => setTimeout(r, 5000))
    continue
  }
  gen = await poll.json()
  if (!poll.ok) throw new Error(gen.error?.message ?? `HTTP ${poll.status}`)
  if (gen.status === 'succeeded') break
  if (gen.status === 'failed' || gen.status === 'cancelled') throw new Error(gen.error?.message ?? gen.status)
  await new Promise((r) => setTimeout(r, 5000))
}

// 3. Download. The link is valid for 7 days.
const file = await fetch(gen.video.url)
await fs.promises.writeFile('fisherman.mp4', Buffer.from(await file.arrayBuffer()))
```

### Image to video in Python

Send a public image URL as `first_frame_url`. The clip opens on it. Add `last_frame_url` to close on another.

```python
import os

import requests

res = requests.post(
    "https://loopling.ai/v1/video/generations",
    headers={"Authorization": f"Bearer {os.environ['LOOPLING_API_KEY']}"},
    json={
        "model": "seedance-2.0-fast",
        "prompt": "The wooden boat glides forward over still water as the mist lifts and the sun climbs. Water laps at the hull.",
        "first_frame_url": "https://raw.githubusercontent.com/loopling-ai/seedance-2.5-api/main/assets/seedance-2.0-fisherman.webp",
        "resolution": "720p",
        "duration": 5,
    },
)
if res.status_code != 202:
    raise SystemExit(res.text)  # the error says which field to fix
print(res.json()["id"])  # poll it as in the quickstart
```

As pasted, 5 seconds at 720p on Seedance 2.0 Fast: <!-- prices:start cost model=seedance-2.0-fast resolution=720p seconds=5 -->$0.41<!-- prices:end -->. The frame is a still we host; put your own link in its place. Leave `aspect_ratio` out and the first frame sets the shape.

### Reference images in Python

Up to 9 images, 3 videos and 3 sounds, 12 in all. Say in the prompt what each one is.

```python
import os

import requests

res = requests.post(
    "https://loopling.ai/v1/video/generations",
    headers={"Authorization": f"Bearer {os.environ['LOOPLING_API_KEY']}"},
    json={
        "model": "seedance-2.0",
        "prompt": "The hot-air balloon in image 1 drifts along the sea cliff in image 2 at golden hour; its burner flares and gulls call below",
        "reference_image_urls": [
            "https://raw.githubusercontent.com/loopling-ai/comfyui-loopling-video/main/docs/references/balloon.webp",
            "https://raw.githubusercontent.com/loopling-ai/comfyui-loopling-video/main/docs/references/sea-cliff.webp",
        ],
        "aspect_ratio": "16:9",
        "resolution": "720p",
        "duration": 5,
    },
)
if res.status_code != 202:
    raise SystemExit(res.text)  # the error says which field to fix
print(res.json()["id"])  # poll it as in the quickstart
```

Images and sounds add nothing to the price. A reference video does: [with a reference video](docs/pricing.md#with-a-reference-video-an-extend-or-an-edit).

## Guides

For every Seedance model, in [seedance-api](https://github.com/loopling-ai/seedance-api): [text to video](https://github.com/loopling-ai/seedance-api/blob/main/docs/text-to-video.md), [image to video](https://github.com/loopling-ai/seedance-api/blob/main/docs/image-to-video.md), [reference to video](https://github.com/loopling-ai/seedance-api/blob/main/docs/reference-to-video.md), [extend and edit](https://github.com/loopling-ai/seedance-api/blob/main/docs/extend-and-edit.md), [sound and dialogue](https://github.com/loopling-ai/seedance-api/blob/main/docs/sound-and-dialogue.md), [errors and retries](https://github.com/loopling-ai/seedance-api/blob/main/docs/errors-and-retries.md), [moving from another API](https://github.com/loopling-ai/seedance-api/blob/main/docs/migrate.md). Going to 2.5: [what changes](https://github.com/loopling-ai/seedance-2.5-api/blob/main/docs/from-seedance-2.0.md).

The code above as files: [`quickstart.sh`](examples/quickstart.sh), [`quickstart.py`](examples/quickstart.py), [`quickstart.mjs`](examples/quickstart.mjs), [`image_to_video.py`](examples/image_to_video.py) and [`references_to_video.py`](examples/references_to_video.py).

## Questions

### What is Seedance 2.0?

Seedance 2.0 is ByteDance's video model, one generation before 2.5. It turns text, a first frame, a first and a last frame, or up to 12 references into a clip of 4–15 seconds at up to 4K, with sound on or off. Seedance 2.0 Fast and 2.0 Mini do the same at 480p and 720p, for less. On the loopling API the model ids are `seedance-2.0`, `seedance-2.0-fast` and `seedance-2.0-mini`.

### How much does the Seedance 2.0 API cost per second?

Seedance 2.0 costs <!-- prices:start line model=seedance-2.0 -->$0.0541 a second at 480p, $0.1164 at 720p, $0.2881 at 1080p and $0.5980 at 4K<!-- prices:end -->. Each clip is billed per delivered second, rounded up to the cent once, with audio included.

### How much does the Seedance 2.0 Fast API cost?

Seedance 2.0 Fast costs <!-- prices:start line model=seedance-2.0-fast -->$0.0375 a second at 480p and $0.0810 at 720p<!-- prices:end -->. A 5-second clip costs <!-- prices:start clip model=seedance-2.0-fast seconds=5 -->$0.19 at 480p and $0.41 at 720p<!-- prices:end -->.

### How much does the Seedance 2.0 Mini API cost?

Seedance 2.0 Mini costs <!-- prices:start line model=seedance-2.0-mini -->$0.0270 a second at 480p and $0.0582 at 720p<!-- prices:end -->. A 5-second clip costs <!-- prices:start clip model=seedance-2.0-mini seconds=5 -->$0.14 at 480p and $0.30 at 720p<!-- prices:end -->.

### How much below the official price is Seedance 2.0 on loopling?

<!-- prices:start below model=seedance-2.0 -->23%<!-- prices:end --> on Seedance 2.0 and 2.0 Mini, and <!-- prices:start below model=seedance-2.0-fast -->33%<!-- prices:end --> on Seedance 2.0 Fast: [both prices side by side](#seedance-20-official-api-pricing-and-ours).

### What does a minute of Seedance 2.0 cost?

It costs <!-- prices:start cost model=seedance-2.0 resolution=720p seconds=15 clips=4 -->$7.00<!-- prices:end --> at 720p and <!-- prices:start cost model=seedance-2.0 resolution=1080p seconds=15 clips=4 -->$17.32<!-- prices:end --> at 1080p, as four clips of 15 seconds. At 720p on Fast: <!-- prices:start cost model=seedance-2.0-fast resolution=720p seconds=15 clips=4 -->$4.88<!-- prices:end -->. On Mini: <!-- prices:start cost model=seedance-2.0-mini resolution=720p seconds=15 clips=4 -->$3.52<!-- prices:end -->.

### What does $10 buy?

About <!-- prices:start buys model=seedance-2.0 usd=10 -->184 seconds at 480p, 85 at 720p, 34 at 1080p or 16 at 4K<!-- prices:end --> on Seedance 2.0. On Fast: <!-- prices:start buys model=seedance-2.0-fast usd=10 -->266 seconds at 480p or 123 at 720p<!-- prices:end -->. On Mini: <!-- prices:start buys model=seedance-2.0-mini usd=10 -->370 seconds at 480p or 171 at 720p<!-- prices:end -->. $10 is the smallest top-up.

### How do I get a Seedance 2.0 API key?

Sign in at [loopling.ai](https://loopling.ai/developers/keys) with Google or an emailed link, make one top-up, from $10, and create a key: no waitlist and no contract. Seedance 2.0 then costs <!-- prices:start line model=seedance-2.0 -->$0.0541 a second at 480p, $0.1164 at 720p, $0.2881 at 1080p and $0.5980 at 4K<!-- prices:end -->, pay as you go. Send `"model": "seedance-2.0"` to `POST /v1/video/generations`. Step by step: [Seedance 2.0 API access](https://loopling.ai/developers/guides/seedance-2.0-api-access).

### Is the Seedance 2.0 API free?

No. You pay per second of video, from $10 of credit that never expires. A clip that fails costs nothing.

### Can I run Seedance 2.0 locally?

No. ByteDance has published no weights for it on its Hugging Face pages, so there is no model to download. This repository holds code that calls it by API.

### Seedance 2.0 or 2.5 on the API: what differs?

At 720p a second costs <!-- prices:start rate model=seedance-2.0 resolution=720p -->$0.1164<!-- prices:end --> on Seedance 2.0 and <!-- prices:start rate model=seedance-2.5 resolution=720p -->$0.1745<!-- prices:end --> on Seedance 2.5; at 1080p <!-- prices:start rate model=seedance-2.0 resolution=1080p -->$0.2881<!-- prices:end --> and <!-- prices:start rate model=seedance-2.5 resolution=1080p -->$0.4150<!-- prices:end -->. Seedance 2.0 makes clips of 4–15 seconds from up to 12 references; Seedance 2.5 makes 4–30 seconds from up to 50, and can render a 480p draft first.

### Can I call Seedance 2.0 from Python or ComfyUI?

Yes. From Python, send `POST /v1/video/generations` with `"model": "seedance-2.0"` and poll the id it returns: the [Python quickstart](#python) above is the whole script. In ComfyUI, the loopling Video nodes ([comfyui-loopling-video](https://github.com/loopling-ai/comfyui-loopling-video)) list all three in their model dropdown and run on the same API key.

### Can I use code written for the official Seedance 2.0 API?

Yes. Change the address and the key. The model's name and the rest of the request stay.

```bash
curl https://loopling.ai/api/v3/contents/generations/tasks \
  -H "Authorization: Bearer $LOOPLING_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "seedance-2-0-260128",
    "content": [
      {"type": "text", "text": "A paper lantern drifting over a night harbour, slow dolly in"}
    ],
    "resolution": "720p",
    "ratio": "16:9",
    "duration": 8
  }'
```

Read the task at the same path with its `id` at the end, until `status` is `succeeded`. The clip is at `content.video_url`. As pasted: 8 seconds at 720p, <!-- prices:start cost model=seedance-2.0 resolution=720p seconds=8 -->$0.94<!-- prices:end -->. What it reads and what it refuses: [Seedance format](https://loopling.ai/developers/docs/seedance-format).

### Can I use my OpenAI, OpenRouter, Replicate or fal code with Seedance 2.0?

Yes. With the OpenAI SDK, change three lines: the address, the key and the model.

```python
import os

from openai import OpenAI

client = OpenAI(base_url="https://loopling.ai/v1", api_key=os.environ["LOOPLING_API_KEY"])
video = client.videos.create_and_poll(
    model="seedance-2.0",
    prompt="A paper lantern drifting over a night harbour, slow dolly in",
    seconds="8",
    size="1280x720",
)
client.videos.download_content(video.id).write_to_file("lantern.mp4")
```

As pasted: 8 seconds at 720p, <!-- prices:start cost model=seedance-2.0 resolution=720p seconds=8 -->$0.94<!-- prices:end -->. Code for [OpenRouter](https://github.com/loopling-ai/openai-compatible-video-api/blob/main/docs/openrouter-video-generation-alternative.md), [Replicate](https://github.com/loopling-ai/openai-compatible-video-api/blob/main/docs/replicate-alternative-for-video-generation.md) or [fal](https://github.com/loopling-ai/openai-compatible-video-api/blob/main/docs/fal-ai-alternative-for-video-generation.md) changes two, the address and the key, and the model keeps its name.

## What you don't pay for

- A failed generation. It reads `failed` with `ink_charged: 0`.
- A deposit or a processing fee.
- Credit that expires. Yours doesn't.

Clips carry no watermark and are kept until you delete them.

## Same key, other models

<!-- prices:start siblings self=seedance-2.0* -->
| Model | `model` | From, per second | Length | Code |
| --- | --- | ---: | --- | --- |
| Wan 3.0 | `wan-3.0` | $0.0770 at 720p | 4–15 s | [Model page](https://loopling.ai/developers/models/wan-3.0) |
| MAGI-2.5 | `magi-2.5` | $0.0770 at 1080p | 4–30 s | [Model page](https://loopling.ai/developers/models/magi-2.5) |
| PixVerse V7 | `pixverse-v7` | $0.0270 at 480p | 4–60 s | [pixverse-v7-api](https://github.com/loopling-ai/pixverse-v7-api) |
| Gemini Omni 1.2 Flash | `omni-1.2-flash` | $0.0535 at 720p | 3–15 s | [Model page](https://loopling.ai/developers/models/omni-1.2-flash) |
| Seedance 2.6 | `seedance-2.6` | $0.1690 at 720p | 4–30 s | [seedance-2.6-api](https://github.com/loopling-ai/seedance-2.6-api) |
| Seedance 2.6 Flash | `seedance-2.6-flash` | $0.0384 at 480p | 4–30 s | [seedance-2.6-api](https://github.com/loopling-ai/seedance-2.6-api) |
| Muse Video 2 | `muse-video-2` | $0.0616 at 720p | 4–30 s | [muse-video-2-api](https://github.com/loopling-ai/muse-video-2-api) |
| Kling 4.5 | `kling-4.5` | $0.0295 at 480p | 3–45 s | [kling-4.5-api](https://github.com/loopling-ai/kling-4.5-api) |
| Kling 4.0 | `kling-4.0` | $0.0905 at 720p | 4–30 s | [kling-4.0-api](https://github.com/loopling-ai/kling-4.0-api) |
| HappyWan | `happywan` | $0.0385 at 480p | 2–45 s | [happywan-api](https://github.com/loopling-ai/happywan-api) |
| MAGI-2 | `magi-2` | $0.0616 at 1080p | 4–30 s | [magi-2-api](https://github.com/loopling-ai/magi-2-api) |
| Seedance 2.5 Flash | `seedance-2.5-flash` | $0.0517 at 480p | 4–30 s | [seedance-2.5-api](https://github.com/loopling-ai/seedance-2.5-api) |
| Seedance 2.5 | `seedance-2.5` | $0.0775 at 480p | 4–30 s | [seedance-2.5-api](https://github.com/loopling-ai/seedance-2.5-api) |

All of them as ComfyUI nodes: [comfyui-loopling-video](https://github.com/loopling-ai/comfyui-loopling-video). The finished film from your script or a brief, on the same key: [loopling 1.1](https://github.com/loopling-ai/ai-film-generator-api). From [`/v1/models`](https://loopling.ai/v1/models), read on January 1, 2027.
<!-- prices:end -->

Images on the same key: Google's Nano Banana 3, from a prompt or up to 14 images of yours, at 1K, 2K or 4K: [nano-banana-3-api](https://github.com/loopling-ai/nano-banana-3-api).

---

loopling is an independent API provider, not affiliated with the models' makers.
