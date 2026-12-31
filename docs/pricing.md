# Seedance 2.0 API pricing

loopling sells the Seedance 2.0 API pay as you go, with no subscription. Seedance 2.0: <!-- prices:start line model=seedance-2.0 -->$0.0541 a second at 480p, $0.1164 at 720p, $0.2881 at 1080p and $0.5987 at 4K<!-- prices:end -->. Seedance 2.0 Fast: <!-- prices:start line model=seedance-2.0-fast -->$0.0375 a second at 480p and $0.0810 at 720p<!-- prices:end -->. Seedance 2.0 Mini: <!-- prices:start line model=seedance-2.0-mini -->$0.0270 a second at 480p and $0.0582 at 720p<!-- prices:end -->. Sound included.

## A clip

<!-- prices:start ladder model=seedance-2.0 seconds=4,5,6,8,10,12,15 -->
| Clip | 480p | 720p | 1080p | 4K |
| --- | ---: | ---: | ---: | ---: |
| 4 s | $0.22 | $0.47 | $1.16 | $2.40 |
| 5 s | $0.28 | $0.59 | $1.45 | $3.00 |
| 6 s | $0.33 | $0.70 | $1.73 | $3.60 |
| 8 s | $0.44 | $0.94 | $2.31 | $4.79 |
| 10 s | $0.55 | $1.17 | $2.89 | $5.99 |
| 12 s | $0.65 | $1.40 | $3.46 | $7.19 |
| 15 s | $0.82 | $1.75 | $4.33 | $8.99 |

Seedance 2.0, audio included. From [`/v1/models`](https://loopling.ai/v1/models), read on December 27, 2026.
<!-- prices:end -->

<!-- prices:start ladder model=seedance-2.0-fast seconds=4,5,6,8,10,12,15 -->
| Clip | 480p | 720p |
| --- | ---: | ---: |
| 4 s | $0.15 | $0.33 |
| 5 s | $0.19 | $0.41 |
| 6 s | $0.23 | $0.49 |
| 8 s | $0.30 | $0.65 |
| 10 s | $0.38 | $0.81 |
| 12 s | $0.45 | $0.98 |
| 15 s | $0.57 | $1.22 |

Seedance 2.0 Fast, audio included. From [`/v1/models`](https://loopling.ai/v1/models), read on December 27, 2026.
<!-- prices:end -->

<!-- prices:start ladder model=seedance-2.0-mini seconds=4,5,6,8,10,12,15 -->
| Clip | 480p | 720p |
| --- | ---: | ---: |
| 4 s | $0.11 | $0.24 |
| 5 s | $0.14 | $0.30 |
| 6 s | $0.17 | $0.35 |
| 8 s | $0.22 | $0.47 |
| 10 s | $0.27 | $0.59 |
| 12 s | $0.33 | $0.70 |
| 15 s | $0.41 | $0.88 |

Seedance 2.0 Mini, audio included. From [`/v1/models`](https://loopling.ai/v1/models), read on December 27, 2026.
<!-- prices:end -->

Text, frames, reference images and sounds all cost this. A failed clip costs nothing.

## Beside the official price

<!-- prices:start official models=seedance-2.0,seedance-2.0-fast,seedance-2.0-mini -->
| Model | Resolution | Official price | loopling | Below official |
| --- | --- | ---: | ---: | ---: |
| Seedance 2.0 | 480p | $0.0703 | $0.0541 | 23% |
| Seedance 2.0 | 720p | $0.1512 | $0.1164 | 23% |
| Seedance 2.0 | 1080p | $0.3742 | $0.2881 | 23% |
| Seedance 2.0 | 4K | $0.7776 | $0.5987 | 23% |
| Seedance 2.0 Fast | 480p | $0.0562 | $0.0375 | 33% |
| Seedance 2.0 Fast | 720p | $0.1210 | $0.0810 | 33% |
| Seedance 2.0 Mini | 480p | $0.0352 | $0.0270 | 23% |
| Seedance 2.0 Mini | 720p | $0.0756 | $0.0582 | 23% |

US dollars per second of video, audio included. Ours from [`/v1/models`](https://loopling.ai/v1/models), read on December 27, 2026; the official prices from the makers' own pages, read December 27, 2026.
<!-- prices:end -->

## With a reference video, an extend or an edit

A video you send is billed too, and every second of that clip bills at a lower rate:

<!-- prices:start table models=seedance-2.0,seedance-2.0-fast,seedance-2.0-mini rate=with_video -->
| Model | `model` | 480p | 720p | 1080p | 4K | Length |
| --- | --- | ---: | ---: | ---: | ---: | --- |
| Seedance 2.0 | `seedance-2.0` | $0.0332 | $0.0715 | $0.1758 | $0.3592 | 4–15 s |
| Seedance 2.0 Fast | `seedance-2.0-fast` | $0.0255 | $0.0548 | – | – | 4–15 s |
| Seedance 2.0 Mini | `seedance-2.0-mini` | $0.0162 | $0.0349 | – | – | 4–15 s |

US dollars per billed second with a reference video, audio included. From [`/v1/models`](https://loopling.ai/v1/models), read on December 27, 2026.
<!-- prices:end -->

| At 720p on Seedance 2.0 | Seconds billed | Price |
| --- | --- | ---: |
| 5 s with a 10 s reference video | 5 + 10 | <!-- prices:start cost model=seedance-2.0 resolution=720p seconds=15 rate=with_video -->$1.08<!-- prices:end --> |
| 10 s with a 3 s reference video | 10 + 7 | <!-- prices:start cost model=seedance-2.0 resolution=720p seconds=17 rate=with_video -->$1.22<!-- prices:end --> |
| Extend by 5 s | 5 + 4 | <!-- prices:start cost model=seedance-2.0 resolution=720p seconds=9 rate=with_video -->$0.65<!-- prices:end --> |
| Edit a 6 s clip | 6 + 6 | <!-- prices:start cost model=seedance-2.0 resolution=720p seconds=12 rate=with_video -->$0.86<!-- prices:end --> |

A reference video counts for at least two thirds of the clip, rounded up to a whole second. An extend sends the source's last 2 seconds alone, counted the same way. An edit bills the source's seconds and the result's.

## What a budget buys

<!-- prices:start money models=seedance-2.0,seedance-2.0-fast,seedance-2.0-mini usd=100 -->
| Model | 480p | 720p | 1080p | 4K |
| --- | ---: | ---: | ---: | ---: |
| Seedance 2.0 | 1,848 s | 859 s | 347 s | 167 s |
| Seedance 2.0 Fast | 2,666 s | 1,234 s | – | – |
| Seedance 2.0 Mini | 3,703 s | 1,718 s | – | – |

Whole seconds of video $100 buys. From [`/v1/models`](https://loopling.ai/v1/models), read on December 27, 2026.
<!-- prices:end -->

## Read the price in code

```python
import math

import requests

model = requests.get("https://loopling.ai/v1/models/seedance-2.0").json()
for resolution, rate in model["pricing"]["usd_payg_per_second"].items():
    clip = math.ceil(round(rate * 15 * 100, 6)) / 100  # rounded up to the cent, once a clip
    print(resolution, f"${rate} a second", f"${clip:.2f} for 15 seconds")
```

No key needed. When a clip is charged, and how the rounding goes: [Pricing, for every model](https://github.com/loopling-ai/seedance-api/blob/main/docs/pricing.md#when-you-are-charged).
