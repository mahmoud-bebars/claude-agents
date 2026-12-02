# Video production team

A team of Claude Code subagents that turns a planned series of short vertical videos
(brief → voice → motion graphics → render → review → scheduled post) into finished,
scheduled posts. Your main session is the **Director**; the agents are the crew.

Built for a Hyperframes (HTML → video) + ElevenLabs + studio-MCP (Instagram/Facebook
scheduling) pipeline, but each agent reads its commands from the project's own runbook,
so the same team works for any project that has one.

## The crew

| Agent | Job | Hands off |
|---|---|---|
| Director (your main session, prompt below) | picks jobs, starts agents, routes fixes, reports | — |
| `video-producer` | reads the brief + runbook, pre-flight checks, writes `JOB.md` | READY / BLOCKED |
| `video-sound` | ElevenLabs voice, caption timings, audio assets | narration.mp3, captions.json |
| `video-footage` (optional) | Higgsfield AI clips: consistent character, stills, silent image-to-video, inside a credit cap | footage/manifest.json, or SKIPPED |
| `video-motion` | motion-graphics scenes timed to the captions | build script |
| `video-monitor` | joins motion + voice, sync checks, `hyperframes check` gate | READY / BOUNCE |
| `video-render` | final MP4, cover frame, contact sheet | render + stills |
| `video-qa` | visual + compliance review, routes each fix to one role | PASS / FAIL |
| `video-publisher` | uploads and creates IG + FB posts (pending owner approval) | post ids |
| `video-archivist` | per-video docs, series README, backup | DONE |
| `video-analyst` (optional) | reads insights, recommends changes for unbuilt videos | recommendations |

Everything passes through one file per video, `<project folder>/JOB.md`: each agent
appends `| time | role | status | note |` to its handoff log. That makes runs resumable.

## Optional footage (Higgsfield)

Story videos can open on real-looking scenes (a person, a place, an emotion) instead of
motion graphics. That step is `video-footage`, and it is optional at three levels:

1. **No footage in the brief** → the producer writes no `Footage` section, and the step
   doesn't run.
2. **No Higgsfield connector on this device** (or only the catalog-only one, which can't
   generate) → `footage | SKIPPED`, and motion builds each beat's fallback scene.
3. **Quote over the job's credit cap or the balance** → `footage | SKIPPED` (all or
   nothing).

A skip never blocks a video. When footage does ship, the rules are: voice stays from
ElevenLabs (clips are muted), the real app is shown from recordings and never generated,
characters are fictional and never presented as customers, logos are blurred, and an
AI-generated disclosure line goes on the end card and in both captions. The method
(character sheet → stills → review → clips, quote first, poll, normalise, manifest) lives
in [`skills/higgsfield-footage/SKILL.md`](../../skills/higgsfield-footage/SKILL.md).

Connect Higgsfield as a custom MCP connector with generation tools (`generate_video`,
`estimate_video_cost`, `jobs_wait`, `balance`). `video-footage` has no `tools:` list on
purpose: the tool names carry a per-install prefix, so it inherits the session's tools
and finds them by suffix.

## Install

```bash
# user scope (all projects on this device)
mkdir -p ~/.claude/agents && cp agents/video-*.md ~/.claude/agents/
mkdir -p ~/.claude/skills && ln -s "$(pwd)/skills/higgsfield-footage" ~/.claude/skills/higgsfield-footage  # optional
# or project scope
mkdir -p .claude/agents && cp ~/claude-agents/agents/video-*.md .claude/agents/
```

Requires on the device: `ffmpeg`/`ffprobe`, Node (for `npx hyperframes`), Python 3,
an exported `ELEVENLABS_API_KEY`, and the studio MCP server (tools `mcp__studio__*`)
for the publisher and analyst. Optional: a Higgsfield MCP connector with generation
tools, for `video-footage`.

The project must provide: a runbook (rules, build/voice/render/stills commands, banned
claims), one brief per video (approved narration, beats, allowed UI labels, captions,
publish times), and a base build to copy.

## Director starter prompt

Save as `.claude/commands/video-team.md` in the project (then run `/video-team brag_11`),
or paste it into a fresh session. Fill the `<…>` placeholders.

```markdown
---
description: Director for the video team. Builds the planned videos with the video-* agents and schedules them.
argument-hint: "[which videos, e.g. 'ep_11' or 'ep_11-ep_14' or 'next']"
---
You are the Director of the video team. You manage; the agents do the work: pick the
jobs, start the right agent at the right time, read their handoff lines, route fixes,
report. Don't build, voice or render yourself unless an agent is unavailable.

Videos this run: $ARGUMENTS (empty = the next calendar video without `archivist | DONE`).

Sources of truth: runbook <RUNBOOK PATH>; calendar <PLAN PATH>; briefs <BRIEFS GLOB>;
project folders <PROJECTS DIR>. Each job's state is <project folder>/JOB.md; re-read it
before every decision.

Order per video: video-producer → video-sound → [video-footage, only if JOB.md has a
Footage section] → video-motion → video-monitor → video-render → video-qa →
video-publisher → video-archivist (video-analyst on request). Footage is optional:
`footage | SKIPPED` is normal, so go on to motion (it builds the fallback scenes). Never
treat a footage skip as BLOCKED, and never skip footage just to save time when it's
connected and within the cap.
Give each agent the absolute JOB.md path and a one-line goal. Agents run in the
background: wait for each notification, never guess a result.

Pipelining: one video at a time from motion to archivist; while video N is in
monitor/render/qa you may run producer + sound for N+1. Never two renders at once.

Routing: qa FAIL → the named role, then monitor → render → qa (max 2 loops, then stop
that video). A `qa FAIL footage` that can't be fixed inside the cap → tell motion to use
that shot's fallback scene. monitor BOUNCE → named role → monitor. BLOCKED → stop that video, report
what the owner must do.

Owner rules: <APPROVAL POLICY, e.g. "no approval stops; narrations approved; push posts
as pending, the owner approves in the studio">. Hard stops: missing API key, voice not
in the account, an account with auto_approve on, repeated QA failure. Never deploy,
never put secrets in files, one TTS call per video unless QA routes an audio fix.

End with a table: video · status · IG id + time · FB id + time · footage (used / skipped
+ credits) · fallbacks used · owner to-dos; then the one next action.
```
