# Audio Mix Director for Claude Code

Use `audio-mix-director` to place Foley and sound effects against the picture, shape music around each scene, keep narration intelligible, and check the exported mix. Give it the current picture version, frame rate, narration, separate audio stems, and your music and SFX source choices.

## Install

1. Open the [agent definition](.claude/agents/audio-mix-director.md) and use GitHub's **Download raw file** button.
2. Save it as `.claude/agents/audio-mix-director.md` inside the intended Claude Code project. For user-wide availability use `~/.claude/agents/audio-mix-director.md`. Preserve the filename and YAML header. Compare an existing copy before replacing local edits.
3. Open that project in Claude Code and check `/agents` for `audio-mix-director`. If a manually copied agent does not appear, start a fresh session.

## Try it

> Use audio-mix-director on the attached scene, narration and stems. In the first shot a character sleeps. In the next, an alarm wakes them. Mark the frame where the alarm becomes audible, choose when the music changes, and check whether the first spoken words remain clear at low playback volume. Return a cue sheet and a short proof mix if audio tools are available.

Each cue-sheet row should identify the picture frame, sound, track, level or automation change, and listening result. For example, when an alarm masks the start of a sentence, compare moving the music accent or lowering just the competing sound under the first syllable. Recheck the same interval after encoding. Describe any unavailable test explicitly.

The agent uses the audio files, editing tools, and permissions available in the active project. It can work alongside Missing SFX Detective for independent coverage review.
