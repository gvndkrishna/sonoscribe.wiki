# Building

Requires macOS 14+, Apple Silicon, Python 3.11+, and [uv](https://docs.astral.sh/uv/).

```bash
git clone https://github.com/gvndkrishna/sonoscribe.git
cd sonoscribe
uv sync --extra dev
uv run sonoscribe
```

```bash
uv run pytest
uv run pyinstaller sonoscribe.spec --noconfirm
open dist/Sonoscribe.app
```

A source run is a different TCC identity than `Sonoscribe.app`. Grant permissions to whichever you launched.
