---
name: connect-iq-field-notes
description: Tested field notes for Garmin Connect IQ watch faces in Monkey C (Instinct 2, SDK 8.4.0). Use when you write, debug, review or shrink a Garmin watch face, or when the user says that the wrist gesture or the seconds stop, onExitSleep is not called, the face freezes, values stay old, saved history is gone, text is cut by the round sub-window, a sign prints as "?", the app is out of memory, or the simulator or monkeydo hangs.
---

# Connect IQ field notes

Bugs, causes and fixes from one real watch face: Garmin Instinct 2, Monkey C, SDK 8.4.0.
AI agents wrote most of the code. The notes are for people who do the same, and for
their agents.

Each note has a proof level. Do not raise it when you repeat the note.

| Level | Meaning |
|---|---|
| WATCH | Seen on a real watch |
| SIM | Shown by a test or a capture in the simulator |
| DOCS | Written in the Garmin documentation |
| REPORT | Other people report it on the Garmin forum |
| GUESS | It fits the facts, but nobody proved it |

## 1. The wrist gesture stops until you open a glance

**Symptom.** You raise your wrist. The seconds, or other "awake" parts, do not come. They
come back after you open a glance, a widget or the activity menu. Most of the time the
gesture works.

**Cause.** The watch stops calling `onExitSleep()`. It starts again when the face is shown
again.

- REPORT, fēnix 6: after the sleep period `onExitSleep()` never comes again
  ([2021](https://forums.garmin.com/developer/connect-iq/i/bug-reports/fenix-6-series---onexitsleep-doesn-t-work-after-wake-up-in-the-morning),
  [2023](https://forums.garmin.com/developer/connect-iq/i/bug-reports/onexitsleep-no-longer-called-after-user-sleep-time)).
- REPORT, Enduro 2: the other direction. After midnight `onEnterSleep()` does not come
  ([2023](https://forums.garmin.com/developer/connect-iq/i/bug-reports/enduro-2-firmware-10-46-onentersleep-is-triggered-at-00-00-00-no-onexitsleep-follows)).
- WATCH, Instinct 2: the same symptom. GUESS: the same cause.

**What it is not.** It is not the power budget of `onPartialUpdate()`. The symptom was
still there in a build without `onPartialUpdate()` (WATCH).

**Fix.** Do not trust the sleep callbacks alone. Look at the time between two frames.
Awake, `onUpdate()` runs each second. In low power it runs once a minute
([DOCS](https://developer.garmin.com/connect-iq/api-docs/Toybox/WatchUi/WatchFace.html)).
So a run of frames one second apart, that no callback announced, is a wake.

```monkeyc
// file: FaceView.mc
import Toybox.WatchUi;
import Toybox.Time;

class FaceView extends WatchUi.WatchFace {
    var awakeUntil = 0;           // draw the seconds until this time
    var wakes = 0;
    private var _lastFrame = 0;
    private var _runStart = 0;    // first of the frames that are a second apart
    private var _lastWake = 0;    // last onShow or onExitSleep

    function initialize() { WatchFace.initialize(); }

    function onShow() { _lastWake = Time.now().value(); }

    function onExitSleep() {
        var now = Time.now().value();
        _lastWake = now;
        if (now < awakeUntil) { return; }   // the rescue was faster: do not count it twice
        awakeUntil = now + 10;
        wakes++;                            // your own work for a wake goes here
    }

    function onEnterSleep() { awakeUntil = 0; }

    function onUpdate(dc) {
        var now = Time.now().value();
        var gap = now - _lastFrame;
        _lastFrame = now;
        if (gap < 0) { _lastWake = now; awakeUntil = 0; }   // the clock was set back
        if (gap < 0 || gap > 2) { _runStart = now; }
        else if (gap > 0 && _lastWake < _runStart - 5) { onExitSleep(); }
        // Now draw. Put no "return" above this block.
    }
}
```

**Proof.** SIM: the test in note 6 passes. Not proven on a watch yet. It cannot help if
the watch does not wake at all. Then look at the watch settings for the backlight gesture,
also "During sleep" (REPORT).

**Do not copy it to an AMOLED watch with always-on.** REPORT, epix Pro (Gen 2): in
always-on, `onUpdate()` runs about 16 times a minute, sometimes each second
([2026](https://forums.garmin.com/developer/connect-iq/i/bug-reports/watch-face-onupdate-runs-in-always-on-before-onentersleep-and-far-more-often-than-once-a-minute)).
This fix would take that for a wake. On such a watch look at `System.getDisplayMode()`.

**Traps in this fix.** The first version fell into the first one. Only a test that runs the
frames found it.

- The frames after `onShow()` are also one second apart. They are not a gesture.
- A late `onExitSleep()` can come after the rescue. Count that wake once.

## 2. You do not need onPartialUpdate for seconds after a wrist raise

While the watch is awake, `onUpdate()` runs each second (DOCS). If you show seconds only
after a gesture, remove `onPartialUpdate()`, its clip code and its timers.

- WATCH, Instinct 2: the seconds count without it.
- It removed 2,272 bytes and a full class of clip bugs.
- Keep it only if the seconds must run all the time in low power.

## 3. The clock runs, but all other values are old

**Cause.** A throttle such as `if (now - _last < 60) { return; }` stops when the clock goes
back. `_last` is then in the future. The update waits until the old time comes again.
SIM: with a jump of one day, five updates were still stuck for 85,200 seconds after 20
minutes. The clock digits continued, so the face looked alive.

**Fix.** Reset the stamps when they are in the future.

```monkeyc
// file: Throttle.mc
class Throttle {
    var last = 0;

    // True at most once in each period, also after the clock was set back.
    function isDue(now, period) {
        if (now < last) { last = 0; }
        if (now - last < period) { return false; }
        last = now;
        return true;
    }
}
```

For a save every 30 minutes, count your one-minute polls. Do not compare clock times.

**Also look for a silent `return`.** `onHide()` set a flag "not visible". Only `onShow()`
cleared it. When a wake came without `onShow()`, `onUpdate()` returned at its first line
each time, and the face was frozen without an error. For each early `return` in
`onUpdate()` ask: who repairs the screen if this happens forever?

## 4. The saved history is gone after a restart

**Cause.** The load fails one time, for example because memory is low at boot. The code
starts with an empty buffer. The next save writes the empty buffer over the good data.

**Fix.** Remember if the load was good. Refuse to save until it was. Try the load again.

```monkeyc
// file: History.mc
import Toybox.Application;
import Toybox.Lang;

class History {
    var data = null;
    var loaded = false;    // false: Storage may hold better data than we do

    function load() {
        try {
            data = read();
            loaded = true;
        } catch (e) {
            loaded = false;
        }
        return loaded;
    }

    function save() {
        if (!loaded && !load()) { return false; }
        Application.Storage.setValue("history", data);
        return true;
    }

    function read() {
        var saved = Application.Storage.getValue("history") as Array?;
        var copy = new [60];
        if (saved != null) {
            for (var i = 0; i < copy.size() && i < saved.size(); i++) { copy[i] = saved[i]; }
        }
        return copy;
    }
}
```

SIM: tests make the load fail and throw. The old data stays.

**Why `read()` copies each element (WATCH).** Storage gives back an array of only numbers
as a typed array. A later `array[i] = null` then throws
`UnexpectedTypeException: Expected Number, given null`. The crash comes hours after the
install, when the buffer is full for the first time. Copy the elements into a new array.
Do not use the array from Storage as your buffer.

## 5. Text is cut, or a sign prints as "?"

Instinct 2: 176 x 176 pixels, 1 bit for each pixel, cut corners, and a round sub-window of
62 x 62 pixels at the top right (device files of the SDK).

- **The rim of the sub-window hides more than its circle.** On a text row near the top,
  the main screen was hidden from x = 100, not from x = 113 (SIM, capture). `-11` looked
  like `-1`.
- **`dc.getWidth()` is not the end of a row.** The corners are cut.
- **The system font has no degree sign.** It printed `?`. Draw a small ring with
  `drawCircle()` (WATCH).
- **A test that records draw calls does not see this.** The call is correct, but the glass
  hides the result. Take a capture of the simulator window with the longest real text,
  for example `-12/-10|-11`.

## 6. Test the running view, not only the helpers

An AI review read every line of this face and called all 28 features clean. At least four
real bugs were in those lines. Each function was correct alone. The order of the calls,
or the real screen, was not. Reading finds waste. Running finds freezes.

**Make a test copy.** A script copies the source to a temporary folder and changes the copy:

- `Time.now()` becomes `FakeTime.now()`, so that a test can move the clock.
- `private ` is removed, so that a test can read the state.
- Do the same with other inputs: weather, sensors, `Application.Properties`.

Then a test plays a day in milliseconds:

```monkeyc
// file: FaceTest.mc
import Toybox.Lang;
import Toybox.Test;
import Toybox.Time;

module FakeTime {
    var seconds = 1750000000;
    function now() { return new Time.Moment(seconds); }
    function frames(view, count, step) {
        for (var i = 0; i < count; i++) { seconds += step; view.onUpdate(null); }
    }
}

(:test)
function lostWakeIsFound(logger as Test.Logger) as Boolean {
    var v = new FaceView();
    v.onShow();
    FakeTime.frames(v, 10, 1);                       // back from a glance
    v.onEnterSleep();
    FakeTime.frames(v, 5, 60);                       // low power
    Test.assertEqualMessage(v.wakes, 0, "a wake that was not there");
    FakeTime.frames(v, 1, 20);                       // a wake without onExitSleep
    FakeTime.frames(v, 1, 1);
    Test.assertEqualMessage(v.wakes, 1, "the lost wake was not found");
    v.onExitSleep();                                 // the call comes late
    FakeTime.frames(v, 5, 1);
    Test.assertEqualMessage(v.wakes, 1, "the wake was counted twice");
    FakeTime.seconds -= 86400;                       // the clock is set back
    FakeTime.frames(v, 5, 1);
    Test.assertEqualMessage(v.wakes, 1, "a clock change looks like a wake");
    v.onEnterSleep();
    FakeTime.frames(v, 5, 60);
    FakeTime.frames(v, 1, 20);
    FakeTime.frames(v, 1, 1);
    Test.assertEqualMessage(v.wakes, 2, "no rescue after a clock change");
    return true;
}

(:test)
function throttleSurvivesClockChange(logger as Test.Logger) as Boolean {
    var t = new Throttle();
    Test.assert(t.isDue(1000000, 60));
    Test.assert(!t.isDue(1000059, 60));
    Test.assert(t.isDue(900000, 60));
    return !t.isDue(900059, 60);
}

class BrokenHistory extends History {
    var broken = true;
    function initialize() { History.initialize(); }
    function read() {
        if (broken) { throw new Lang.Exception(); }
        return History.read();
    }
}

(:test)
function failedLoadKeepsHistory(logger as Test.Logger) as Boolean {
    Toybox.Application.Storage.setValue("history", [7, 8, 9]);
    var h = new BrokenHistory();
    h.load();
    Test.assert(!h.save());
    Test.assertEqual(Toybox.Application.Storage.getValue("history")[0], 7);
    h.broken = false;
    Test.assert(h.save());
    h.data[1] = null;                                // must not throw
    return h.data[0] == 7;
}
```

If the view draws, give it the `Dc` of a buffered bitmap in place of `null`.

Build and run (Windows; the simulator must be open):

```
monkeyc -f tests/tests.jungle -d instinct2 -o out/app.prg -y developer_key --unit-test
monkeydo out/app.prg instinct2 /t
```

**More checks that paid off**

| Check | What it gives |
|---|---|
| Play show, hide, sleep, wake and a settings change in many orders | Finds a face that is stuck |
| Record each draw call of the old and the new code, and compare | Proves "same picture" after a refactor |
| Put each old bug back, one at a time. A test must fail | Proves that the tests work |
| Count the draw calls of the worst frame | Unit tests have no watchdog, and simulator time says nothing about the watch |
| Use a full graph, the longest duration and each style | A watchdog stop comes only with full data |

**Traps**

- A `(:test)` function is not in a normal build, but a `(:test)` class is (+192 bytes). Put
  tests in their own folder with their own `.jungle` file.
- Builds at the same time need one output folder each. They overwrite each other's files.

## 7. The simulator hangs, or a run stops without an error

Windows, SDK 8.4.0 (SIM).

- **There is one simulator for all projects.** It listens on port 1234. If a second project
  or a second AI agent starts an app, your run stops. The log has no error.
- **Wait until it is free.** Each `monkeydo` run has a process `shell.exe`. Wait until none
  is left, then start.
- **A dead `shell.exe` blocks all later runs.** If you stop `monkeydo` too early, java ends
  and `shell.exe` stays. Stop the child processes too. Stop only those that you started.
- **Tell agents to ask before they close the simulator.** It can belong to another session.
- **Start `monkeydo.bat` directly.** `cmd /c` with two quoted paths did not start it.

## 8. Make the face smaller

The watch build went from 44,460 to about 37,600 bytes (-15%). The picture stayed the same,
apart from three small changes on purpose. The bytes come from release builds for
`instinct2`.

| Change | Bytes |
|---|---|
| Remove `onPartialUpdate()` and its clip code | -2,272 |
| One check for "night" and "next sun event", not several with their own timers | -624 |
| One loop for the graph columns and the y-scale, not two, without dead checks | -544 |
| Remove clamps and null checks that cannot fire, in one graph function | -352 to -416 |
| Ask the bitmap for its size when you draw it. Do not keep ten size members | -368 |
| Draw labels with `toString()`. Do not cache the strings | -192 |

- **A cache of a cheap value costs more than it saves.** It needs a member, a key, a check
  and a reset. Each reset that you forget is a bug with an old value.
- **A new helper function can add bytes.** Measure each change. Do not estimate.
- **"It is defensive" is not a reason.** Name the failure that the line prevents.
- **But first find out why the line is there** (`git log -S"<the line>"`). One
  `.toNumber()` looked useless. It was the only trace of a real bug: an array index that
  was not a whole number throws on the watch (WATCH).
- **Look at the memory peak at start.** This face loaded the day icons and then the night
  icons. Find out if it is night first.

## 9. Rules for the agent

1. Build after each change. Run the tests after each change. Paste the real error.
2. Before you explain a crash, read the message: `e.getErrorMessage()`. Show it on the
   face or save it. A guess from the place of the crash cost nine builds.
3. An empty `catch` hides a dead feature. Report the first error in each `catch`.
4. One finding, one change, one commit. Write the size change in the commit.
5. For each bug, write the test that fails first. Then fix it.
6. Say what is proven and what is not: watch, simulator, documentation, or guess.
7. The simulator does not show lost callbacks, sensor gaps or battery use. Wear the build.
