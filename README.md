# Veritate-Corpus

Companion repository hosting byte-level training corpora for [Veritate](https://github.com/Carpathian-LLC/Veritate). Unlike `Veritate-Plugins` and `Veritate-Models`, the assets here are opaque uint8 byte streams that get downloaded once and read directly by the trainer via `numpy.memmap`.

## What's in this repo

| stem | format | size | what |
|---|---|---|---|
| `chat_starter` | byte-level, framed | 31 MB train, 0.6 MB val | Synthesized U/A conversations (facts, definitions, math, classic prose). Lets any size model learn the chat framing from `documentation/corpus/framing.md`. |
| `agent_json` | byte-level, JSON-line | 15 MB train, 0.3 MB val | Schema-strict agent turns (`thought` / `tool_call` / `observation` / `answer`). Trains a model to emit valid JSON that `veritate_mri/agent/loop.py` parses without retries. |

Each stem is two files:

- `<stem>_train.bin` — main training stream
- `<stem>_val.bin`   — held-out eval slice (same distribution)

## How to use these from Veritate

The dashboard's corpus library (settings tab → corpus downloads) lists every corpus in the catalog, including the entries that point here. Install a corpus and it lands at `plugins/corpus/<stem>_train.bin`. The training tab's corpus picker can then use it.

If you want the install URL by hand:

```
https://raw.githubusercontent.com/Carpathian-LLC/Veritate-Corpus/main/chat_starter_train.bin
https://raw.githubusercontent.com/Carpathian-LLC/Veritate-Corpus/main/chat_starter_val.bin
https://raw.githubusercontent.com/Carpathian-LLC/Veritate-Corpus/main/agent_json_train.bin
https://raw.githubusercontent.com/Carpathian-LLC/Veritate-Corpus/main/agent_json_val.bin
```

## How these were built

Both corpora are produced by deterministic generators in the Veritate repo:

- [`veritate_mri/tools/build_chat_corpus.py`](https://github.com/Carpathian-LLC/Veritate/blob/main/veritate_mri/tools/build_chat_corpus.py)
- [`veritate_mri/tools/build_agent_corpus.py`](https://github.com/Carpathian-LLC/Veritate/blob/main/veritate_mri/tools/build_agent_corpus.py)

A fixed PRNG seed means every rebuild produces byte-identical output. Re-running the generators is how this repo gets updated — the `.bin` files are not edited by hand.

## Framing convention

See [`documentation/corpus/framing.md`](https://github.com/Carpathian-LLC/Veritate/blob/main/documentation/corpus/framing.md) for the byte-level framing spec used by `chat_starter` and `agent_json`. Tooling that produces other chat or agent corpora must follow this contract so the same trainer plugin and the same dashboard read them.

## Checksums

Pinned in [`manifest.json`](manifest.json) alongside the on-disk sizes. The Veritate dashboard's catalog also pins these so the install step verifies the download.

## License

Released into the public domain (CC0). Source material for `chat_starter` passages is Project Gutenberg public-domain text. Synthesized Q/A pairs in `chat_starter` and all of `agent_json` are author-written templates.
