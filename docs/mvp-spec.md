# LoopRunner MVP Specification

## 1. Objective
Deliver a reliable Windows desktop tool that records a sequence of keyboard/mouse actions and replays them until a simple visual condition is met.

## 2. User stories

1. As a user, I can record mouse and keyboard actions globally so I don't need to script repetitive work.
2. As a user, I can review and edit the recorded timeline (delete/reorder) before running.
3. As a user, I can replay actions continuously with configurable delays and loop intervals.
4. As a user, I can define a screen-based stop condition so the loop exits automatically when work is done.
5. As a user, I can stop any run immediately via emergency hotkey.

## 3. Functional requirements

### Recording
- Capture global events:
  - Mouse move (optional to persist)
  - Mouse click (button + coordinates)
  - Scroll direction and amount
  - Keyboard key press/release or composed text input
- Persist events in a timestamped action list.

### Timeline editing
- Delete any step.
- Reorder steps.
- Recalculate timing metadata after edits.

### Playback
- Action-level delay setting.
- Loop interval setting.
- Start / pause / stop controls.
- Optional max iterations.

### Condition stop (single condition model)
- Region selection overlay.
- Choose one condition type per run:
  - Pixel color equals target (with tolerance setting), or
  - Snapshot image match in region (with threshold).
- Poll condition at configurable interval.
- Stop playback immediately when condition matches.

### Safety
- Global emergency hotkey active while running.
- Always-on run guard:
  - Transition to `stopped` on emergency hotkey.
  - Transition to `stopped` on max-iteration hit.

### Status reporting
- Visible status enum:
  - `Idle`
  - `Recording`
  - `Running`
  - `Paused`
  - `Condition Met`
  - `Stopped`
- Show loop count and last action timestamp while running.

## 4. Reliability requirements

- Input replay should preserve action order deterministically.
- Recorder and playback pipelines should not deadlock UI thread.
- Emergency stop reaction target: sub-200ms (best effort on local machine).
- If condition sampling fails, continue loop and surface warning state.

## 5. Out-of-scope for MVP

- Cross-platform support
- Complex logic (`AND`/`OR`) for conditions
- OCR / full template recognition engine
- Task scheduling
- Script generation/export

## 6. Suggested milestone plan

### Milestone A: Core recorder and timeline
- Global hook capture
- Timeline rendering
- Delete/reorder support

### Milestone B: Playback loop controls
- Deterministic action replay
- Loop interval and pause/resume
- Max iteration support

### Milestone C: Condition stop
- Region selector
- Pixel and snapshot evaluator
- Condition polling loop + stop transition

### Milestone D: Safety and polish
- Emergency hotkey
- State/status telemetry
- Error handling and UX refinements

## 7. Acceptance criteria checklist

- [ ] User can record a sequence of at least 20 mixed actions.
- [ ] User can delete and reorder timeline steps.
- [ ] Playback loops correctly with configured interval.
- [ ] Condition detection can stop an active loop.
- [ ] Emergency hotkey always stops an active run.
- [ ] Max iteration cap stops loop at configured threshold.
- [ ] Status indicator transitions correctly through run lifecycle.
