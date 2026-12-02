---
name: higgsfield-footage
description: >
  Make short, real-looking footage for a vertical promo or story video with the
  Higgsfield MCP connector: a consistent character, scene stills, then silent
  image-to-video clips, quoted and capped before any credit is spent. Use when a
  video job has a footage shot list, when the user asks for cinematic/live-action
  shots, AI actors or B-roll from Higgsfield, or when the video-footage agent runs.
  Optional by design: if no Higgsfield tools are connected, say so and stop; the
  video falls back to motion graphics. Not for voice (use ElevenLabs or the
  project's TTS), not for product UI (record the real app instead).
---

# Higgsfield footage

Footage is the one part of a video that costs scarce credits and can look fake, so
the method is: plan everything, quote everything, generate once, review hard.

## 0. Is Higgsfield available? (always first)

The connector's tool names carry a per-install prefix (`mcp__<server-id>__...`), so
look tools up by their suffix, never by a hard-coded full name. If tools are only
listed as deferred, load them with ToolSearch (e.g. query
`generate_video estimate_video_cost jobs_wait`).

| Needed | Tool suffix | Notes |
|---|---|---|
| balance | `balance` | credits + plan |
| price a shot | `estimate_video_cost`, `estimate_image_cost` | free, returns a `quote_ref` |
| generate | `generate_image_batch`, `generate_video_batch` (or `generate_image` / `generate_video`) | spends credits |
| wait | `jobs_wait` | long-poll, max 15 s per call; repeat until `all_terminal` |
| workspace | `list_workspaces`, `select_workspace`, `get_preferences` | select before the first generation |

There are two kinds of Higgsfield connector. The catalog-only one (`models_list`,
`models_get`, `show_generations`, `import-claude-motion-from-url`) **cannot
generate**. If you only find that one, or nothing at all: report
`SKIPPED: Higgsfield generation tools not connected` and stop. Never fall back to
driving the Higgsfield website. That is a different decision the owner makes.

## 1. Rules that never bend

- **No Higgsfield audio.** Voice comes from the project's TTS (e.g. ElevenLabs).
  Set `generate_audio: false` where the model has it. Some models (e.g. Grok Video)
  always add a track: strip it in post (`-an`). Clips enter the edit muted.
- **No fake product UI.** Phone and laptop screens in footage stay blank or blurred.
  Real UI comes from recordings of the real app, composited in the edit.
- **No real people, brands or logos.** Fictional characters only. Check every still
  and clip for logos (laptop lids, cups, signs) and readable text. Blur or crop them.
- **Disclose.** When footage is used, the end card and the caption say the acted
  scenes are AI-generated (e.g. "المشاهد التمثيلية مولّدة بالذكاء الاصطناعي").
- **Characters are not customers.** Never present a generated person as a real user,
  a testimonial or a review.
- **Quote before spending; stay under the cap.** Never retry a generation call
  automatically. A second call is a second charge.

## 2. Plan (no credits)

From the job's shot list and the voice timings:

1. Each shot's on-screen window = the caption chunk(s) it covers. Clip length =
   window + about 0.5 s of handle, rounded up to the model's minimum (often 4 s).
   Short clips are the biggest saving: price is per second.
2. Pick a model per shot. Prices change, so quote them every time. Seen Dec 2026, 9:16:
   - hero shots (faces, emotion, camera moves): Cinema Studio 3.0, 720p, about 5 cr/s
   - simple shots (hands, slow motion, B-roll): Grok Video 1.5 Lite, 720p, about 1 cr/s
   - stills: Nano Banana Pro 2K, about 2 cr/image (it may run as Nano Banana 2; note it)
   - Seedance 2.5 is strong but about 7 cr/s at 720p; use its 480p `draft` to test.
3. Write every prompt in English, concrete: subject, place, light, lens, motion, and
   "no readable text, no logos". Keep one wardrobe line identical in every prompt.
4. Quote every still and every clip with `estimate_*_cost`. Sum them. Add a redo
   reserve of about 30%. If the total is over the job's cap or the balance: **skip
   all footage** (all or nothing keeps the look consistent) and report why.

## 3. Generate (credits)

1. `select_workspace` (the owner's private one unless the job names another);
   `get_preferences`: don't create a Higgsfield project unless asked.
2. **Character sheet first:** one image, three views (front, three-quarter,
   profile), neutral background. This is the identity anchor.
3. **Scene stills:** one per shot, each with the character sheet as
   `image_references`, 9:16. Send them as one batch.
4. **Review the stills yourself** (download, look at them): same face and clothes,
   right setting, hands look human, no logos, no readable text, the phone screen is
   blank. One redo per failed still, inside the cap; a second failure means the
   shot falls back.
5. **Clips:** one per shot, `start_image` = the approved still's job id, the
   motion-only prompt, the planned length, `generate_audio: false`. One batch.
6. Poll with `jobs_wait` until every job is terminal. Clip models take minutes.
   Never resubmit a job whose outcome is unknown.

## 4. Deliver

1. Download every result (`curl` the `result_url`) into `<project>/footage/`.
2. Normalise each clip: first video stream only, no audio, 1080x1920, 30 fps:
   `ffmpeg -i in.mp4 -map 0:v:0 -an -vf "scale=1080:1920:flags=lanczos,fps=30" -c:v libx264 -crf 16 -pix_fmt yuv420p out.mp4`
3. A logo that moves with the camera: blur a box that follows it
   (`crop`/`overlay` with `x='x0+vx*t'`, `y='y0+vy*t'` and `boxblur`), then check
   frames at 0 s, mid and end.
4. Write `footage/manifest.json`:
   `{"shots":[{"id":"S1","file":"footage/s1.mp4","window":[0.0,1.6],"model":"...","job_ids":{"still":"...","clip":"..."},"credits":20}],"credits_spent":58,"balance_after":52,"notes":"..."}`
5. Make a strip of each clip (`ffmpeg -vf fps=1,scale=270:-1,tile=4x1`) and look at it.

## 5. Report

`footage | READY | <n> shots, <credits> credits, balance <b>` or
`footage | SKIPPED | <reason>` (no connector, over cap, low balance, stills failed).
A skip is not a failure: the job continues with the brief's fallback scenes.
