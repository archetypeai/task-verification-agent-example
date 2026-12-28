# Task Verification Agent — End-to-End Example

Run Archetype AI's **Task Verification Agent (TVA)** on recordings of a procedure,
with the procedure itself (an SOP) as a second input, and get back a per-step
**PASSED / FAILED / MISSING** verdict with timestamps and a reason. Then score the
verdicts against ground truth. The example runs on Agent Lifecycle 2.0 (projects,
packages, deployments and sessions), in batch and in serving.

The scenario: a bench recording of a **three-step o-ring cap assembly**, in twelve
takes, some of them with a step deliberately skipped:

```
Step 1: Install the rubber O-ring into the blue block-off cap, ensuring it is properly seated in the groove.
Step 2: Thread the blue cap onto the black manifold by hand until snug, without cross-threading.
Step 3: Using a wrench, tighten the blue cap to the specified torque.
```

TVA is zero-shot: the `tva` blueprint brings its own models, so there is nothing to
fit. You write the SOP, set three values, and run it on a video.

## Verified on production

Run against `https://platform.u1.archetypeai.app/api` on the official python client, all
12 clips, the same SOP and values. Both columns are the runs of 2026-12-09. Batch was run
again on 2026-12-28 and returned the same verdict on every step; serving was not, because
no deployment could get a GPU that morning:

| | Batch (`sweep.py`) | Serving (`sweep_serve.py`) |
|---|---|---|
| steps judged correctly | **27 / 36** | **28 / 36** |
| skipped wrench (step 3) caught | **4 of 4** | **4 of 4** |
| skipped o-ring (step 1) caught | **0 of 6** | **1 of 6** |
| correct steps rejected | 3 of 26 | 3 of 26 |
| time | ~10 min per clip; 69 min for all 12 submitted at once | 813 s for the deployment to start, then ~3 s per clip; 850 s in all |
| outputs | [`reference/batch/`](reference/batch) | [`reference/serving/`](reference/serving) |

`reference/batch/` holds the 2026-12-28 outputs. **`reference/serving/` still holds those
of 2026-11-12**, so its verdicts differ from the serving column on 3 clips.

Batch and serving agree on 33 of the 36 steps. On 2026-12-09, the code this replaced
(plain HTTP, standard library only) asked the same serving session about all 12 clips
and got answers identical to the client's, and a copy of `tva` made that day returned
the same answers as one made on 2026-11-12.

**`tva` was republished on 2026-12-02**, and its answers moved. Against the outputs
committed before (batch 2026-10-26, serving 2026-11-12), 3 of 12 clips changed verdicts
in each mode. Batch: 28/36 before, 27/36 now; the one o-ring skip it caught
(`1_fail_2_pass_3_pass_A`) now passes. Serving: 28/36 both times; it now catches that
o-ring skip on `1_fail_2_pass_3_fail_A` and rejects one more correct step. Reasons and
frame ranges moved slightly on clips whose verdicts did not. A copy does not freeze its
answers: rerun before trusting a number here.

Every clip, every step. ✗ marks a wrong verdict; where batch and serving differ, the
cell shows `batch / serving`:

| Clip | Step 1 (o-ring) | Step 2 (thread) | Step 3 (wrench) | TVA step 1 | TVA step 2 | TVA step 3 |
|---|---|---|---|---|---|---|
| `1_fail_2_pass_3_fail_A` | **skipped** | done | **skipped** | PASSED ✗ / MISSING | PASSED | MISSING |
| `1_fail_2_pass_3_pass_A` | **skipped** | done | done | PASSED ✗ | PASSED | PASSED |
| `1_fail_2_pass_3_pass_B` | **skipped** | done | done | PASSED ✗ | PASSED | PASSED |
| `1_fail_2_pass_3_pass_C` | **skipped** | done | done | PASSED ✗ | PASSED | PASSED |
| `1_fail_2_pass_3_pass_E` | **skipped** | done | done | PASSED ✗ | PASSED | FAILED ✗ / MISSING ✗ |
| `1_fail_2_pass_3_pass_F` | **skipped** | done | done | PASSED ✗ | PASSED | MISSING ✗ / FAILED ✗ |
| `1_pass_2_pass_3_fail_A` | done | done | **skipped** | PASSED | PASSED | MISSING |
| `1_pass_2_pass_3_fail_B` | done | done | **skipped** | PASSED | PASSED | MISSING |
| `1_pass_2_pass_3_fail_C` | done | done | **skipped** | PASSED | PASSED | MISSING |
| `1_pass_2_pass_3_pass_A` | done | done | done | PASSED | PASSED | FAILED ✗ |
| `1_pass_2_pass_3_pass_B` | done | done | done | PASSED | PASSED | PASSED |
| `1_pass_2_pass_3_pass_C` | done | done | done | PASSED | PASSED | PASSED |

Step 2 is done in every clip, so its 12 of 12 says nothing about whether TVA would
catch it skipped.

**What this means in practice:** TVA reliably catches a skipped step that leaves
something visibly absent: the wrench never enters the frame. It mostly **misses a
skipped step whose parts are on screen anyway**: the o-ring sits on the bench in every
take, and TVA passes the step, often with a confident `reason` describing an o-ring
being fitted that never was. So a `PASSED` verdict on a step like that needs a human
check, and the `reason` text is not evidence that the step happened.

Score the committed outputs yourself, offline:

```sh
python3 evaluate.py reference/batch/*.json
python3 evaluate.py reference/serving/*.json
```

## Quick start

You need Python 3.10+ and an API key. The scripts call the platform through the
official [Archetype AI python client](https://github.com/archetypeai/python-client),
which tags every call `agent_skills`. The 12 clips are in the repo (`data/clips/`,
80 MB), so there is nothing to download.

```sh
python3 -m venv .venv          # once
source .venv/bin/activate      # in every new terminal
pip install -r requirements.txt
cp .env.example .env           # set ATAI_API_KEY; the endpoint is already set
python3 run_tva_example.py
```

Install into a virtual environment: Homebrew's and Debian's Python refuse a
system-wide `pip install` (`externally-managed-environment`).

It uploads the default clip and the SOP, makes the agent (a copy of `tva` with the
values set, its package and a batch deployment), opens a session, prints the
session's events while it runs, then downloads the verdicts and prints them next to
the ground truth. Expect about 10 minutes, most of it the session downloading and loading
the model weights ([why](#downloading-the-model-weights-takes-time)); the 30 s clip itself
takes about 1.5 minutes.

```
step 1: expected PASS  got PASSED   [OK  ]
step 2: expected PASS  got PASSED   [OK  ]
step 3: expected PASS  got FAILED   [MISS]
```

All 12 clips, a session per clip on one deployment:

```sh
python3 sweep.py --list                        # the clips and their labels; no API calls
python3 sweep.py --all --submit-all            # queue all 12, then collect
python3 evaluate.py eval_out/tva-output-*.json
```

`--submit-all` queues every clip before collecting any, so the platform can run
several at once. The trade-off: a wrong value costs all twelve runs, not one, so run
`--dry-run` first.

## How it works

`run_tva_example.py` makes these calls. `--dry-run` prints them without making any.

| Step | Call | Notes |
|---|---|---|
| 1. Upload | `POST /files`, twice | The video (`video/mp4`) and the SOP (`text/plain`), under unique names: `file_id` is the filename, shared across your organization, so reusing a name replaces the file under any run still reading it. |
| 2. Project | `POST /projects` | `TVA o-ring`, found by name after the first run. |
| 3. Copy of `tva` | `POST /agents/blueprints/tva/copy` | With `max_frames`, `size` and `max_new_tokens` as `overrides.values`. One copy per setting, keyed `tva-f64-s224-t5760`. |
| 4. Package | `POST /agents/packages` | Poll until `ready`. |
| 5. Deployment | `POST /agents/deployments` | `kind: batch`; ready at once. |
| 6. Session | `POST /agents/sessions` | One per clip. `connectors.source` names **both** files: `{"type": "file", "id": <video file_id>, "format": "mp4"}` and the same for the SOP with `"format": "txt"`. The platform routes them by `format`. |
| 7. Watch | `GET /agents/sessions/{id}` and `/events` | `pending → running → completed`, or `failed` with an `error`. |
| 8. Results | `GET /agents/sessions/{id}/results` | The verdicts are a file: `ref` is a root path (`/api/files/…/content`), so resolve it against the host. |

Steps 2–5 happen once per setting. `state/lifecycle.json` (gitignored) keeps the ids,
and later runs reuse them. The SOP travels with each session, so one copy serves
every SOP.

### The SOP is your only lever

There is **no `prompt` value** on the `tva` blueprint: the SOP wording is the whole of
your influence on the model.

- **One step per line.** The line breaks are the step boundaries; a wrapped line
  becomes two steps. Blank lines and `#` comments are stripped before upload.
- **`Step N:` prefixes** tie each verdict to a numbered step. On a clip with two
  skipped steps, the same SOP without them returned no verdicts at all.
- **Name what distinguishes the parts** ("the blue cap", "the black manifold"): every
  frame is shrunk to 224×224 before the model sees it.
- **Describe behaviour, not numbers.** Nothing in a short video can show "12 Nm", so
  the SOP says "tighten to the specified torque".

Rewording the SOP did not fix the o-ring blind spot: eight variants, including ones
that name the o-ring's colour and where it comes from, gave the same verdicts on the
hardest clips.

### The three values

| Value | This example sends | Why |
|---|---|---|
| `max_frames` | 64 | Frames sampled evenly across the clip. Prod accepts 1–64. |
| `size` | 224 | Each frame is resized to `size × size`. A larger size uses more of the context per frame; 448 (with 32 frames to fit) returned no verdicts. |
| `max_new_tokens` | 5760 | The model reasons before it answers, out of the same budget, and its failure mode is **repetition**: given more room it repeats itself, and can run out mid-reasoning with nothing to show. On a clip with two skipped steps, 8192 returned no verdicts where 5760 returned correct ones. The blueprint default is 8192. |

The values go on the copy, so every run of it uses the same ones.
Before uploading, the script checks that `tva` actually uses each of them.

### The output

One JSON document per run:

```json
{"id": "1_pass_2_pass_3_pass_A", "results": [
  {"step": 0, "status": "PASSED", "timestamp_start": 3.9, "timestamp_end": 10.0,
   "frame_start": 117.0, "frame_end": 300.0, "invalid": "false",
   "reason": "The video clearly shows the person picking up the blue cap and the O-ring, then carefully placing the O-ring into the groove of the blue cap."},
  …]}
```

- `step` is 0-based; the SOP is 1-based. `evaluate.py` handles it.
- `invalid` is a string, not a boolean: compare it with `"false"`, since `if row["invalid"]`
  is true for every row. New between 2026-12-09 and 2026-12-28; all 36 batch rows of
  2026-12-28 say `"false"`.
- `MISSING` rows carry no timestamps: a step that never happened has no interval.
- The model can repeat itself, so `len(results)` is not the step count: collapse by
  `step` (`evaluate.py` does).
- **A `completed` session can hold no verdicts** (`results: []`). The scripts count
  them and exit non-zero when there are none.

## Downloading the model weights takes time

Nothing is cached between runs: every batch session and every new serving deployment
downloads TVA's model weights (mainly newton-fusion) and loads them before it can answer.
Measured in this repo:

| | Wait before the first answer |
|---|---|
| Batch, every clip | ~7–12 min: newton-fusion took ~5 min to download and 2–6 min to load, on each run |
| Serving, every start | 710 s on 2026-11-12, ~11 min on 2026-11-18 and 813 s on 2026-12-09, all of it while the deployment reports `deploying` (a GPU, then the download and load, with no progress reported); the session then opens and runs within seconds. The app's [start](app/README.md#starting-the-agent-takes-1020-minutes-mostly-downloading-model-weights) budgets 10–20 min |

Once loaded, a serving session answers in seconds (~3 s per 30 s clip, ~5 s per 20 s
chunk). So batch costs the download per clip, and serving costs it once per start. Keep a
serving session up for a batch of videos rather than starting it per video. Stopping it
frees the GPU, but the next start downloads everything again.

## Serving

A batch session loads the model for every clip. A serving deployment loads it once,
then answers a query per clip in seconds:

```sh
python3 sweep_serve.py --all
python3 evaluate.py eval_serving/tva-output-*.json
```

It deploys the same setting's package as `serving`, opens one session, waits for it to
be `running` (about 12 minutes), then sends each clip and the SOP to
`POST /agents/sessions/{id}/query`. At the end it cancels and deletes the session and
stops and deletes the deployment, which holds a GPU worker; Ctrl-C and `kill` do the
same. `--keep` leaves both up for `--session ses_…`.

- **The video goes inline, and a request is capped at 2 MiB**, so each clip is
  re-encoded to fit. The bytes differ from batch's, and a verdict can too.
- A session with no query for 30 minutes is closed.
- `--chunk` and `merge_chunks.py` split a clip into shorter pieces and merge the
  verdicts per step. Exploratory: on these clips it did not help on the o-ring step.

## Web app

`app/` is a local web UI over TVA in serving, for any video and any SOP, built with the
Archetype AI Design System (SvelteKit). See [`app/README.md`](app/README.md).

```sh
cd app && npm install && npm run build
python3 server/server.py       # http://127.0.0.1:8765; needs ffmpeg
```

Use the key from `.env` or paste one in the top bar (the endpoint is there too, to
override), and start the agent. Starting takes **10–20 minutes**, mostly downloading the
model weights, which happens again on every start
([above](#downloading-the-model-weights-takes-time)).
Then drop a video, type or load an SOP (`.txt`/`.md`), and
verify: a few seconds per video, or **Long video** mode for anything past a minute or two.

A 9-minute example to try that on, with its SOP and a download script (the video is not
committed): [`examples/gel-electrophoresis/`](examples/gel-electrophoresis/README.md).

![The app, set up for the 9-minute gel example: video, SOP, and Long video with one step per query](app/screenshots/setup.png)

The results of that example with one step per query. The grid shows what each 20-second
chunk said about each step. The outlined cells are the run of chunks that sets the step's
time. A step passing in most chunks is the model passing whatever is in view, which is why
every verdict needs a human check:

![Verdicts for the gel example: the steps × chunks grid, then each step with its time, agreement count and reason](app/screenshots/results.png)

## Ground truth

Each clip's name is its label: `1_pass_2_pass_3_fail_A.mp4` means steps 1 and 2 were
done and step 3 was not; the trailing letter is the take. Every failure in this set
is an **omission** (the o-ring or the wrench is never used), so `MISSING` is the
status that matches the video, and `evaluate.py` scores PASSED against not-PASSED.
The clips have no audio track; the blueprint transcribes audio anyway, and it
contributes nothing here.

## Cleanup

```sh
python3 cleanup.py          # list what would be deleted
python3 cleanup.py --yes    # delete it
```

It deletes the sessions, deployments and packages this example made, in that order,
starting from the packages in `state/lifecycle.json`. The project and its copies of
`tva` stay, so the next run only packages again. `state/` belongs to one platform
endpoint: to run against another, move it aside.

## Repo layout

| File | |
|---|---|
| `run_tva_example.py` | One clip, end to end, with the verdicts scored. |
| `sweep.py` | All 12 clips in batch, a session per clip. |
| `sweep_serve.py` | Serving: one deployment and session, a query per clip. |
| `merge_chunks.py` | Merges chunked serving answers per step. Offline. |
| `evaluate.py` | Scores outputs against the labels in the clip names. Offline. |
| `cleanup.py` | Deletes what the scripts made. |
| `tva_api.py`, `tva_project.py` | The API client and the project, copy, package and deployment bookkeeping. |
| `background.py` | `--background` for the long-running scripts. |
| `sop/oring-numbered.txt` | The SOP. `sop/paired/` holds a copy per clip, for `--pair-sop`. |
| `data/clips/` | The 12 recordings, made by Archetype AI for this example. |
| `reference/` | The verified batch and serving outputs. |
| `app/` | The web app: SvelteKit UI with the Archetype AI Design System, and `server/server.py`, the Python server over `tva_api`. See [`app/README.md`](app/README.md). |
| `examples/gel-electrophoresis/` | A 9-minute video to try Long video mode on: its SOP, a download script, approximate step times and what the runs returned. The video is not committed. |
| `LICENSE` | Apache License 2.0, for the code and the recordings. |

## Licence

The code and the 12 recordings in `data/clips/` are under the [Apache License
2.0](LICENSE). Archetype AI made the recordings for this example.

Two exceptions. `app/CLAUDE.md` and `app/ds-manifest.json` are the Archetype AI Design
System's own files, installed by its CLI, under the MIT licence. The gel electrophoresis
video is not in this repo: `examples/gel-electrophoresis/download.sh` fetches it from
Wikimedia Commons, where it is CC BY 3.0 (credit in its README).
