# LathanTweaks

I build small, tested command-line tools for PC gamers and the people who help
them: tools that read the files Windows and benchmarking apps already produce
and turn them into a plain answer.

| Project | What it does |
|---|---|
| [FrameStat](https://github.com/LathanTweaks/framestat) | Tells you whether a PC or game change really changed frame times, from PresentMon, CapFrameX, MangoHud or FrameView captures, with run-level statistics |
| [TweakAudit](https://github.com/LathanTweaks/tweakaudit) | Shows what a Windows tweak or debloat script changes, and how risky it is, before you run it, and can write an undo file for `.reg` tweaks |
| [SensorCheck](https://github.com/LathanTweaks/sensorcheck) | Reads a HWiNFO sensor log and gives a verdict on throttling, heat, clock drops and hardware errors |
| [CrashTrail](https://github.com/LathanTweaks/crashtrail) | Explains why a Windows PC restarted or crashed, from its event log, in a report that is safe to share |
| [DxDigest](https://github.com/LathanTweaks/dxdigest) | Turns a DxDiag report into a short summary with the problems first, without the machine name or ID |

All five are MIT licensed, written in Python with no dependencies, read only
(none of them change your system), and tested in CI on Linux and Windows.
Each README has a table of what has and has not been tested.

Bug reports with real-world files are the most useful contribution. Every
project explains how to share one without personal details.
