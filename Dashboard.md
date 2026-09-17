# Dashboard

Local UI at [http://127.0.0.1:8741/](http://127.0.0.1:8741/). Open it from the menu extra (**Sonoscribe** → Dashboard). Bound to this Mac only.

## Pages

| Page | Contents |
| --- | --- |
| overview | WPM, counts, graphs, recent activity |
| commands | Library of spoken commands |
| routines | Sequences of commands |
| voice | Named [[Voice-variables]] |

**settings** (masthead): personalization, Whisper model, account, sync.

## Models

**settings → model**

| Id | Role |
| --- | --- |
| `large-v3-turbo` | Default |
| `small` | Smaller / faster |
| `base` | Smallest |

Custom models are a folder with `config.json` and weights (`*.safetensors` or `*.npz`). First download of a Hub model goes to `~/.cache/huggingface/hub`.

## Private mode

**settings → account**. No stats are written. Stats are not synced.
