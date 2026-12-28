# watch it think

### I trained this model. Here it is thinking, in your browser.

**[Open it](https://broikos-nikos.github.io/watch-it-think/)** and type a sentence into it.

The model is mine: 5,086,061 parameters, trained from nothing on a corpus I
generate myself. No pretrained weights, nothing distilled from a bigger model,
no API behind it. It runs on your machine and nothing you type leaves the page.

![Typing a Greek sentence, the intent resolving to light.control at 95.6 percent, the words getting their slot tags, and the twenty four attention fields appearing underneath](docs/think.gif)

That is the real page, recorded by `npm run capture` from a real browser. The
sentence is Greek because the model is bilingual: `σβήσε τα φώτα στην κουζίνα`
is "turn off the kitchen lights".

You are watching it decide what you meant: the answer, the words it pulled the
details out of, and all 24 of the attention patterns it used to get there. Most
demonstrations of a model show you the answer. This one shows the working.

The training code, the data generator and its own benchmarks are at
**[github.com/Broikos-Nikos/bslm](https://github.com/Broikos-Nikos/bslm)**.

---

## Run it

```bash
npm install
npm run dev      # then open the address it prints
```

That is the whole thing. The model is committed to this repository, so there is
nothing to download, no key to get and no service to sign up for.

---

## What it is

A router: the part of an assistant that reads what you said and decides what you
wanted. 6 layers, 4 attention heads, a 4,000 token vocabulary, 64 token context.
It ships as 5.28 MB of int8, against a float model 3.86 times that size.

The three things the page draws:

- **The intent.** 44 candidates with their probabilities, so you see what it
  nearly chose as well as what it chose.
- **The slot tags.** Which words carry the room, the time, the person.
- **The attention.** 24 fields, one per layer and head. A bright row is a token
  that made up its mind; a flat row is one that did not. They are not the same
  as each other, and finding the head that watches the verb is the activity.

---

## The numbers

Measured on 10,578 held out sentences, the adversarial split, which is built
from templates and synonyms held out of training and is deliberately the hardest
of the three sets in `bslm`. The model is choosing between 44 intents, so
guessing scores 2.27%.

| | int8, what ships | float32 |
|---|---|---|
| intent accuracy, against a 2.27% guess | **74.53%** | 74.58% |
| intent accuracy, allowed to decline | **72.63%**, declining 834 | |
| slot tag accuracy, against a 74.98% floor | 97.28% | 97.28% |
| intent and every tag correct | 69.86% | 69.97% |

Both accuracy figures or neither. 74.53% is what it scores when it must answer.
The assistant these weights ship in declines below 0.50 confidence rather than
guessing, and scored that way it gets 72.63% and says nothing on 834 of the
10,578.

**The tag figure needs a baseline and here it is:** predicting `O` for every
word scores 74.98%, because most words carry no slot. 97.28% is good, and it is
not as good as it looks next to the intent number.

That baseline is the one number on this page that no command here reproduces: it
was counted over the gold tags in the held out set, which lives in `bslm` rather
than here. It is pinned in [`docs/upstream.json`](docs/upstream.json) with the
file's sha256 and the method, and `npm run check:upstream` asserts that every
percentage in this README is either rebuilt from `meta.json` or pinned there.
The file itself is
[`data/test.jsonl`](https://github.com/Broikos-Nikos/bslm/blob/main/data/test.jsonl),
published on 28 December 2026, so the count can be repeated: 54,472 of the 72,652
gold word tags are `O`, which is 74.98 percent.

Latency, int8, native onnxruntime at one thread, 200 repeats a length:

| tokens | 6 | 14 | 32 | 64 |
|---|---|---|---|---|
| median | 0.58 ms | 0.97 ms | 1.92 ms | 3.70 ms |

Attention is quadratic in the token count, so there is no single number. In the
browser, on wasm, it is several times slower again, and the page measures its
own latency live rather than quoting these.

---

## Why you can believe them

Every figure above is written by the tool that measured it, into
`public/model/meta.json`, which the page reads and this README quotes. Nothing
here is typed by hand.

**The harness was checked against the reference implementation, row by row.**
Two harnesses can agree on a percentage while disagreeing on hundreds of rows in
compensating directions, so `tools/cross_check.py` compares the intent of every
sampled row against `bslm.infer.Parser`, with a fixed seed so anyone can run the
same 800 rows: **0 disagreements**.

**The attention is checked against an independent witness.** The whole reason
this repository re-declares the model architecture is that the original throws
attention away. That is a risk, so every layer and head is recomputed from the
raw weights in numpy and compared: **1.0e-06 across 96 fields**. Reversing the
layer order fails this one at 9.9e-01 and rolling the head axis at 9.6e-01,
while both pass every other gate at exactly zero. Those two are measured, by
`npm run witness:controls`, against the graph this page loads.

**The tokenizer is a port, and ports drift.** The model was trained on ids from
a Python tokenizer; a JavaScript one that is merely close feeds it text it has
never seen. 242 sentences, identical ids, including the whitespace code points
where Python and JavaScript quietly disagree.

52 gates run before anything reaches the page: twenty six in
`npm run build` before the bundle is written, and twenty six more in
`npm run verify`, twenty five of them against a real browser. Eight of them, and what each one
stops:

| gate | what it stops |
|---|---|
| `check:authorship` | a commit that is not the author's, or credits somebody who is not |
| `check:tools` | a tool in this repository that no longer starts |
| `check:tokenizer` | the port drifting from the Python it was trained on |
| `check:meta` | a number shipped without its method, sample size or tolerance |
| `check:input` | an input that can take the page away from the visitor |
| `check:layout` | anything a visitor can paste making the page scroll sideways |
| `check:boot` | the page overwriting a sentence typed while the model loads |
| `check:draw` | the attention colours drifting from the browser's own, or a field painting over budget |

Not one of them was written before the defect it exists for.

**Seventeen independent agents have audited this project**, one assigned
perspective each, none of them allowed to edit it: a recruiter with ten seconds,
a hiring engineer with three minutes, a deep reviewer, a hostile stranger, a
measurement auditor, a design eye, a performance and access pass, a supply chain
pass, and a maintainer six months from now, most of those perspectives run again
later against the code the earlier pass had produced.

Between them they found a paste with no spaces in it freezing the tab for 21.6
seconds while the page went on showing a confident answer to the previous
sentence, a boot sequence that overwrote whatever was typed during the 61 second
download and answered a different sentence instead, five published latency
figures of which not one could be reproduced from a clone, and thirteen of
fifteen commits crediting a language model as co-author.

[`docs/AUDITS.md`](docs/AUDITS.md) is the full list, including what is still
open. Commit messages cite the identifiers in it.

---

## The honest limits

- **The weights are not in this repository and not in `bslm` either.**
  `meta.json` records the checkpoint's size and sha256 and says `obtainable:
  false`. You can check that you have the same file; you cannot get it from here.
  The test set was in that position until 28 December 2026 and no longer is: it
  is committed in `bslm` as `data/test.jsonl`, and `docs/upstream.json` now says
  `obtainable: true` with the commit it went up in. The int8 graph the page runs on *is* committed, and it is now
  recorded the same way: `quantisation.sha256Int8`, which `check:meta`
  recomputes from the bytes on every build, so the accuracy numbers can be
  reproduced from this clone alone and you can tell that the 5,284,077 bytes
  your browser just ran are the 5,284,077 bytes they were measured on. The MIT
  licence
  covers everything that is in this repository, that graph included. The
  training checkpoint is simply not distributed.
- **A first visit is about 8.1 MB over the wire.** That is 19.9 MB of files,
  gzipped by the host: GitHub Pages compresses `application/wasm`, which was
  checked against a real response rather than assumed. Most of it is the
  runtime, not the model. 14.24 MB of onnxruntime becomes 3.7 MB, while the
  5.28 MB int8 graph only reaches 4.3 MB, because quantised weights are close to
  incompressible and that is the floor this page cannot get under. On a slow
  connection it is still a long wait, and the page says very little while it
  happens.
- **Two languages only**, Greek and English, and 44 intents from one generated
  corpus. It is a demonstration of a small model working, not a general router.
- **The adversarial split is a floor, not a headline.** It is deliberately the
  hardest of the three sets in `bslm`.
- **A 64 token context.** Longer sentences are truncated, and the page shows you
  exactly where.

Known open findings, including ones not yet fixed, are tracked in the workspace
that builds this. The commit messages cite their identifiers.

---

## How it is built

```
tools/export_onnx.py    re-declares the architecture so attention can leave the
                        graph, then gates the copy against the original four ways
tools/quantize.py       int8, measures what it cost, records the method with it
tools/cross_check.py    this harness against bslm.infer.Parser, row by row
src/lib/tokenizer.ts    the Python tokenizer, ported and held to it
src/lib/attention.ts    24 fields a frame, painted from a precomputed ramp
src/lib/router.ts       onnxruntime-web, wasm, one thread
```

The Python tools need the four packages pinned in `tools/requirements.txt`, and
the checkpoint. Set `PYTHON` to the interpreter that has them, which is what
`check:tools` runs them with. You do not need any of it to run the page.

`npm run capture` needs one program npm does not install: **ffmpeg**, which
turns the recorded webm into the GIF at the top of this file. Install it
(`winget install Gyan.FFmpeg`, `brew install ffmpeg`, `apt install ffmpeg`) or
set `FFMPEG` to its full path. `check:tools` probes it and prints its version,
and `docs/capture.json` records which build made the recording that is
committed here. Nothing else in this repository needs it, and the page does
not.

Before committing:

```bash
npm run build     # typecheck, twenty six file gates, then the bundle. About 16 seconds.
```

Before pushing:

```bash
npx playwright install chromium   # once
npm run verify    # twenty six gates, twenty five sharing one browser server. Three minutes.
```

Before publishing:

```bash
npm run release   # both of the above, with RELEASE=1
```

### The six switches

Six environment variables change what the gates do. They were documented only
inside the files that read them, which is WM2-F10: a switch armed by a string
that exists nowhere else is a switch nobody finds.

| variable | what it does |
|---|---|
| `RELEASE=1` | `check:authorship` holds the branch to the same standard as the authorship, instead of reporting and moving on. `npm run release` sets it. |
| `PYTHON` | the interpreter `check:tools` runs the exporter and the quantiser with. Defaults to `python`. |
| `WIT_LIVE` | a URL. `check:weight` measures the real gzipped transfer from it instead of predicting one. |
| `WIT_SENTENCE` | the sentence `npm run capture` films. Defaults to the Greek one in the recording. |
| `WIT_COST_CONTROL=1` | `check:cost` runs its own negative control, the quadratic tokenizer, and fails if the thresholds let it through. |
| `FFMPEG` | the ffmpeg `npm run capture` calls. Defaults to whatever PATH answers, which is what WS-F6 was about: the binary was named bare and the reader's PATH chose it. |

`WIT_URL` and `CAPTURE_FAIL_AT` are not in that table on purpose: nobody sets
them by hand. `npm run verify` sets the first to hand one preview server to
every browser gate, and the workspace's `check-capture-exit.mjs` sets the second
to drive this project's capture through its own failure path.

The split is deliberate. The two used to be one command taking 87 seconds, of
which 75 were ten separate `vite preview` servers, and a check suite that slow
is one people stop running. `npm run build` is now cheap enough to run on every
commit; `npm run verify` is the one that drives a real browser and belongs
before a push.

---

## Licence and credits

Built by **Nikos Broikos**. [broikos.gr](https://broikos.gr)

Code MIT, in [`LICENSE`](LICENSE). The model weights are not distributed here
and are not covered by it.

The page ships other people's code, and the licences that cover it require their
notices to travel with it. They do:
[`public/THIRD-PARTY-NOTICES.md`](public/THIRD-PARTY-NOTICES.md), served
alongside the page, names every one of the sixteen packages that reach the
browser and both fonts. `npm run check:licences` derives that list from the
lockfile, so a new dependency that ships without a notice fails the build.
