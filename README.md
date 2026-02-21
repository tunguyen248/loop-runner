# LoopRunner

LoopRunner is a focused desktop automation utility for repetitive UI workflows. It records keyboard and mouse actions, replays them in a loop, and stops automatically when a screen condition is met.

## Product goals

- Keep automation approachable for non-programmers.
- Provide reliable loop playback controls for repetitive tasks.
- Add safety-first stop mechanisms for predictable behavior.
- Establish an architecture that can scale into advanced automation later.

## MVP scope

### 1) Action Recording
- Record global keyboard and mouse events (click, type, scroll).
- Render recorded actions in a timeline list.
- Support basic timeline editing (delete and reorder steps).

### 2) Loop Playback Engine
- Replay recorded actions with configurable delay between actions.
- Support loop interval configuration.
- Provide start, pause, and stop controls.

### 3) Condition-Based Stop Rule
- Let users select a screen region.
- Stop when either:
  - a target pixel color appears, or
  - a saved snapshot matches the selected region.

### 4) Safety Controls
- Global emergency hotkey to stop execution immediately.
- Optional max iteration cap.

### 5) Minimal Desktop UI
- Record button
- Stop button
- Loop settings panel
- Condition configuration panel
- Status indicator (`Idle`, `Recording`, `Running`, `Condition Met`)

## Non-goals for MVP

- Browser/mobile automation
- Multi-condition logical expressions
- Advanced computer vision
- Security bypass workflows, game bots, or protected software automation

## Audience

- QA testers
- Data-entry operators
- Knowledge workers
- Technical power users who need productivity automation without scripting

## Platform constraints

- Desktop only (Windows-first)
- Reliability and user clarity prioritized over advanced customization

## Suggested architecture baseline

- **UI Layer**: desktop shell for recorder, timeline, controls, and status updates.
- **Capture Layer**: global keyboard/mouse hook pipeline with normalized action events.
- **Playback Layer**: deterministic sequencer and loop scheduler.
- **Condition Engine**: region capture + pixel/image comparator.
- **Safety Supervisor**: global kill switch and iteration guard.
- **State Store**: immutable run state (`idle`, `recording`, `running`, `paused`, `condition_met`, `stopped`).

See `docs/mvp-spec.md` for detailed acceptance criteria and milestone suggestions.
