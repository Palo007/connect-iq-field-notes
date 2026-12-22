# Connect IQ field notes for people who code with AI agents

Bugs, causes and tested fixes for Garmin Connect IQ watch faces in Monkey C.
They come from one real watch face: Garmin Instinct 2, SDK 8.4.0, December 2026.
AI agents (Claude Code, Gemini, Cursor and others) know little about Monkey C. These notes
give them what the documentation does not say.

**All notes are in one file: [SKILL.md](SKILL.md).** It is plain Markdown, and any agent
can read it.

## Find your problem

| What you see | Why | Note |
|---|---|---|
| The wrist gesture or the seconds stop until you open a glance or a widget | The watch does not call `onExitSleep()` any more | [1](SKILL.md#1-the-wrist-gesture-stops-until-you-open-a-glance) |
| Bugs with `onPartialUpdate()`, clip areas or the power budget | For seconds after a gesture you do not need it | [2](SKILL.md#2-you-do-not-need-onpartialupdate-for-seconds-after-a-wrist-raise) |
| The clock runs, but heart rate, weather or graphs stay old | The clock went back, and `now - last < 60` waits | [3](SKILL.md#3-the-clock-runs-but-all-other-values-are-old) |
| The face is frozen, and there is no error | An early `return` in `onUpdate()` that nobody repairs | [3](SKILL.md#3-the-clock-runs-but-all-other-values-are-old) |
| The saved history is empty after a restart | A failed load, then a save over the good data | [4](SKILL.md#4-the-saved-history-is-gone-after-a-restart) |
| `UnexpectedTypeException: Expected Number, given null`, hours after the install | An array from `Application.Storage` is typed | [4](SKILL.md#4-the-saved-history-is-gone-after-a-restart) |
| `?` in place of the degree sign, or a digit is cut on an Instinct | No such sign in the font. The round sub-window hides pixels | [5](SKILL.md#5-text-is-cut-or-a-sign-prints-as-) |
| The agent says "all clean", but the watch shows bugs | Reading does not find errors in the order of calls | [6](SKILL.md#6-test-the-running-view-not-only-the-helpers) |
| `monkeydo` or the simulator hangs, or a test run stops without an error | One simulator for all projects, or a dead `shell.exe` | [7](SKILL.md#7-the-simulator-hangs-or-a-run-stops-without-an-error) |
| Out of memory, or the `.prg` is too big | Caches and checks that do nothing | [8](SKILL.md#8-make-the-face-smaller) |

## Give the notes to your agent

- **Claude Code:** copy `SKILL.md` to `.claude/skills/connect-iq-field-notes/SKILL.md` in
  your project. Claude loads it when it needs it.
- **Other agents:** put `SKILL.md` in your project. Then add this line to `AGENTS.md`, or
  to the rule file of your tool:

  ```
  Before you change or debug Monkey C code, read connect-iq-field-notes/SKILL.md.
  ```

## How far you can trust them

- Each note says how it was proven: on a watch, in the simulator, in the documentation, in
  a forum report, or only a guess.
- The code samples compile with SDK 8.4.0 for `instinct2`. Their tests pass in the
  simulator, and the tests fail when a fix is taken out.
- The fix in note 1 is not proven on a watch yet.
- Other watches can behave in another way. Do not use the fix in note 1 on an AMOLED watch
  with always-on.
