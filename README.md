# LathanTweaks

I build local desktop and command-line tools for a question PC gamers run into all the time:
**did that change help, and if not, what does the evidence say?**

## The five tools

| Start with | When to use it | Input |
| --- | --- | --- |
| **[FrameStat](https://github.com/LathanTweaks/framestat)** | Compare repeat runs before and after a graphics setting, driver, or hardware change. Get a verdict that accounts for run-to-run variation. | Frame-time captures from PresentMon, CapFrameX, MangoHud, or plain CSV |
| **[TweakAudit](https://github.com/LathanTweaks/tweakaudit)** | Inspect a tweak before running it. On Windows, snapshot the affected registry entries before applying a supported `.reg` file. | `.reg`, `.ps1`, `.bat`, or `.cmd` |
| **[CrashTrail](https://github.com/LathanTweaks/crashtrail)** | Distinguish a blue screen, a hard reset, and a planned restart. | Windows System event logs |
| **[SensorCheck](https://github.com/LathanTweaks/sensorcheck)** | Find out whether heat, clock drops, or hardware errors line up with a slowdown. | HWiNFO sensor CSV |
| **[DxDigest](https://github.com/LathanTweaks/dxdigest)** | Turn a long support report into a short list of driver, display, and storage findings. | DxDiag text report |

## A practical troubleshooting workflow

1. **Before changing Windows:** scan any proposed tweak with TweakAudit. Review
   the findings; a clean report is not proof a script is safe.
2. **Measure one change:** use FrameStat with at least four comparable runs on
   each side. Record the same scene, duration and settings except for the change
   under test.
3. **If a slowdown appears:** use SensorCheck on HWiNFO logs from the same
   test interval. Look for evidence of heat, clock changes, or hardware errors.
4. **If the PC restarts or crashes:** collect Windows System events for CrashTrail.
   Use DxDigest on a DxDiag export to summarize storage, display and driver details.

Start with the tool that matches the symptom. None of the tools promises to
repair every problem or improve FPS automatically.

## Prefer a window to a command prompt?

The tools are being upgraded with optional desktop interfaces while keeping their
command-line entry points for automation. The flagship
[FrameStat desktop interface and launch instructions](https://github.com/LathanTweaks/framestat/pull/7)
are available for review. Once the desktop changes are merged, Windows users
with Python and Tk installed can double-click the source launcher described in
the project README. No standalone installer is required. See each repository
for the current release and launch instructions.

## Try FrameStat without recording a game

Clone [FrameStat](https://github.com/LathanTweaks/framestat), open the checkout,
and run these commands with Python 3.10 or newer:

```text
python -m pip install .
framestat summary tests/fixtures/presentmon_test_case_0_v1.csv
```

For your own before-and-after test, follow the
[capture guide](https://github.com/LathanTweaks/framestat/blob/main/docs/capturing.md).
Use the same scene and settings except for the one change you are testing.

## Contribute a real case

The most useful report is a small, shareable capture plus the command you ran
and what you expected to see. Check the individual project's contribution
instructions first. Keep original logs private: remove computer names, usernames,
file paths, hardware identifiers, and anything else you do not want to publish.
A synthetic reproduction is welcome if you cannot share the original.

The tools are MIT-licensed Python projects with no third-party runtime
dependencies. They analyze files locally and do not automatically apply tweaks.
TweakAudit's optional undo command reads the Windows registry and writes a
separate backup file; importing that backup is a separate user action. Each project
documents its supported inputs, limitations, and test coverage.
