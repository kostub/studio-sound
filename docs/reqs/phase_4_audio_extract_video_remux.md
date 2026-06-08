# Phase 4 — Audio Extract & Video Remux Pipeline
## Product Requirements Document (thin / engineering-flavored)

**Status:** Draft (PRD)
**Date:** 2026-06-07
**Depends on:** Phase 3 (FFmpeg bundling & media probe)
**Feeds:** Phase 7 (enhance), Phase 8 (finish), Phase 10 (export), Phase 11 (analysis)
**Source plan:** [docs/implementation_plan.md](../implementation_plan.md) §"Phase 4 — Audio extract and video remux pipeline"
**IPC contract:** [docs/ipc-contract.md](../ipc-contract.md)

---

# 1. Purpose of This Document

This PRD captures the **product-level decisions** for Phase 4 so the LLD can be
written without re-litigating them. Phase 4 ships no real end-user UI, so this is
deliberately thin: there is no persona/UX/IA chapter. It pins the small set of
parameters and acceptance criteria that require human judgment, and defers
everything else (concrete handler code, schemas, temp-dir layout) to the LLD.

This document is the requirements source for the standard pipeline:
**research → LLD → plan → implementation.**

---

# 2. Goal / Outcome

Give the Go sidecar two primitives that the entire export path is built on:

1. **Extract** — given an input video, write its audio to a known, canonical PCM
   working file.
2. **Remux** — given the original video plus a replacement audio file, produce an
   output video where the **original video stream is preserved untouched** and the
   new audio is correctly placed, in sync, with no duration or timestamp drift.

These are headless capabilities, validated through a **Diagnostics-only
passthrough** flow. No user-facing export feature ships in this phase (that is
Phase 10). After Phase 4, the app *can* take audio out of a video and put audio
back in, correctly and cancellably — it does not yet give a normal user a reason
or a button to do so.

---

# 3. Non-Goals

- **No end-user export UI.** Only the Diagnostics passthrough flow is exposed.
  (Deferred to Phase 10.)
- **No enhancement or DSP.** Phase 4 moves audio in and out untouched; it does not
  denoise, normalize, EQ, or compress. (Phases 7 / 8.)
- **No platform presets or bitrate policy.** Phase 4 uses one fixed remux bitrate;
  per-platform targets are Phase 10's job.
- **No multi-track mixing.** Extract operates on a single selected/default audio
  track. Multi-track selection UX is out of scope.
- **No batch/queue.** Single file at a time. (Phase 12.)
- **No re-encoding of the video stream.** Remux is a stream copy of video; only
  audio is re-encoded.

---

# 4. Architecture Context (verified against the repo)

These are established facts Phase 4 must conform to, not new decisions:

- The sidecar is **Go**, bridged to Rust/Tauri over **NDJSON on stdin/stdout**.
  New capabilities are added as `media.*` methods. `[docs/ipc-contract.md]`
- The IPC channel has an **8 MiB per-message cap**. Audio and video therefore
  **never cross IPC** — extract/remux read input paths and write output to
  **disk paths**, returning paths (not bytes). `[docs/ipc-contract.md §Wire format]`
- Phase 3 bundled **`ffprobe` only** and explicitly deferred `ffmpeg` and
  per-job cancellation to Phase 4. `[docs/lld/2026-05-16-phase-3...md §1 Non-goals]`
- ffprobe is bundled from **BtbN/FFmpeg-Builds LGPL 7.x** via a fetch script +
  lock file, stored as per-target-triple gzip archives, and placed in
  `app/src-tauri/binaries/`. Phase 4's `ffmpeg` bundling **mirrors this exact
  mechanism**. `[third_party/ffprobe/, scripts/fetch-ffprobe.mjs]`
- The canonical `MediaProbeResult` from Phase 3 (codec, channels, sampleRate,
  duration, track list) is the input that lets Phase 4 decide resample/downmix
  behavior. `[docs/ipc-contract.md §media.probe]`

---

# 5. Decisions (locked)

The following were resolved during requirements and are **load-bearing inputs to
the LLD**.

## 5.1 Canonical PCM working format

`extract_audio` always produces:

| Property      | Value                                   | Rationale |
| ------------- | --------------------------------------- | --------- |
| Sample rate   | **48 kHz** (resample non-48k sources)   | Hard requirement: the Phase 7 denoiser (**DeepFilterNet**) and the **RNNoise** fallback are native 48 kHz models. |
| Sample format | **32-bit IEEE float**                   | The pipeline is multi-stage and file-to-file (extract → enhance → finish → remux). Float prevents inter-stage clipping (Phase 8 gain/compression can exceed 0 dBFS before final limiting) and quantization accumulation, and preserves the bit-exact determinism Phases 8/10 require. |
| Channels      | **Preserve source, capped at stereo (1–2 ch)** | Do not force mono. Denoise models are mono and run per-channel in Phase 7; forcing mono here would irreversibly destroy stereo creator content before the user chooses. Mono stays mono; stereo stays stereo. |
| Container     | **RF64** (always; not classic WAV)      | RF64 is uncompressed LPCM identical to WAV in processing cost — same sample payload, only a larger size header — but lifts WAV's 4 GB limit (~3 h of 48 kHz stereo float32 ≈ 1.38 GB/hour). Used unconditionally so there is no per-file format switching; tooling compatibility is irrelevant since the sidecar both writes and reads it. |

This format is intended to remain **stable through Phase 11** — later phases read
and write it without renegotiation.

## 5.2 Remux audio encoding

- Output audio codec: **AAC**.
- Bitrate: **256 kbps, stereo** — a fixed, transparent, platform-safe default for
  the Phase 4 passthrough path. **Phase 10 owns the real per-platform bitrate
  policy and may override this.**
- Video stream: **copied untouched** (stream copy; no re-encode).
- Duration and timestamps preserved; audio start aligned to video start.

## 5.3 Phase 4 surface

- **Diagnostics passthrough only.** The capability is exercised through a flow in
  the existing Diagnostics drawer: pick a video → extract audio → immediately
  remux that exact audio back → save output. No end-user-facing export affordance
  ships in this phase.

## 5.4 Test basis

- Acceptance tests run against the committed **`test-assets/`** fixtures
  (CC0/CC-BY), **plus a small number of new fixtures** added in this phase —
  notably a **long (>30 min) synthetic clapperboard clip** with a known transient
  at start and end for drift measurement.
- Phase 4 does **not** block on the (not-yet-built) Phase 2 benchmark corpus. The
  harness should be structured so it can additionally point at the P2 corpus once
  that phase lands, but P2 is not a dependency.

---

# 6. Functional Requirements

## 6.1 `media.extract_audio`

- Input: an absolute video path and an output PCM path (plus, implicitly, which
  audio track when the source is multi-track — default/first track for this phase).
- Output: a PCM file in the §5.1 canonical format; returns the output path and
  basic metadata (duration, channels, sample rate, sample count).
- Resamples non-48 kHz sources to 48 kHz; preserves channel count up to stereo.
- Reports progress via IPC **events** (see §6.4).
- Cancellable (see §6.5).

## 6.2 `media.remux`

- Input: original video path, replacement audio path, output video path.
- Copies the original **video stream untouched**; re-encodes audio to AAC 256 kbps
  stereo; preserves container duration and timestamps.
- Verifies audio start matches video start; output is sync-correct (see §7).
- Reports progress via IPC **events**; cancellable.

## 6.3 FFmpeg bundling

- Bundle the `ffmpeg` binary per platform (macOS Intel, macOS Apple Silicon,
  Windows x86-64), mirroring the Phase 3 ffprobe mechanism: fetch script, lock
  file, per-triple gzip archive, placement under `app/src-tauri/binaries/`,
  LGPL 7.x build, license file committed, macOS co-signing so first launch works
  in dev/CI.
- New IPC error codes for the ffmpeg path, analogous to the existing ffprobe set
  (e.g. `FFMPEG_MISSING`, `FFMPEG_FAILURE`, plus a cancellation code). Exact codes
  are defined in the LLD and mirrored into `docs/ipc-contract.md`.

## 6.4 Progress reporting

- Both extract and remux emit `kind:"event"` progress messages at **sub-second
  intervals** during long operations, correlated to the request `id`.
- Progress payload conveys at minimum a fractional/percentage completion; exact
  shape defined in the LLD. This is the **first long-running-job + progress-event
  pattern** in the codebase and should be designed to be reused by Phases 7/8/10.

## 6.5 Cancellation

- A long-running extract or remux can be cancelled cleanly: the FFmpeg **child
  process is terminated**, and **temp/partial output files are removed** — no
  orphan temp files, no half-written output.
- Cancellation is the first such wiring in the codebase (Phase 3 deferred it here)
  and should generalize to later long-running jobs.

## 6.6 Temp / working-directory management

- A documented working directory holds intermediate PCM and partial outputs.
- Temp files are cleaned on success, on failure, and on cancellation.

---

# 7. Acceptance Criteria

- **Passthrough fidelity:** pick a video → extract → remux that exact audio back →
  save. Output is visually and audibly identical to the input across every fixture
  in the §5.4 test set (100% success).
- **Sync drift:** on the long (>30 min) synthetic clapperboard clip, measured drift
  between the start/end transients is **under 40 ms** (the proposal's MVP
  acceptance criterion).
- **Cancellation:** starting an extract on a long clip and cancelling terminates
  the FFmpeg child process and removes all temp files; no orphans, no partial
  output.
- **Progress:** progress events arrive at sub-second intervals during a long
  operation and reach completion.
- **Format conformance:** extracted PCM is exactly 48 kHz / 32-bit float /
  source-channel-count (≤2) / RF64, verified by re-probing the output.
- **Video integrity:** remux output's video stream is byte-identical to the input's
  (stream copy verified), and the file plays in QuickTime and (CI permitting)
  Windows Media Player / VLC.
- **Long-file stability:** a 30-minute file extracts and remuxes without crashing
  or unbounded memory growth.

---

# 8. Open Questions for the LLD

These are intentionally left for the design step (not product decisions):

- Exact progress-event payload schema and how percentage is derived from FFmpeg's
  `-progress` output vs. known duration.
- Exact new error-code names and their mapping from FFmpeg exit codes / stderr.
- Working-directory location per OS and its relationship to the existing log dir.
- Whether extract and remux share a common "long-running job" abstraction (child
  process + progress + cancel) and what that abstraction looks like, given Phases
  7/8/10 will reuse it.
- The exact FFmpeg invocation that guarantees RF64 + float32 (`pcm_f32le`) output.
- Multi-track default-selection rule when the probe reports multiple audio tracks.
