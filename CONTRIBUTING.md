# Contributing

When cloning the repository, it's beneficial to only include history from commit
following v2.0 release.

```
git clone https://github.com/gwatcha/reaper-keys --shallow-since="2024-05-22"
```

For running tests locally you'd need some Linux distribution with X11 and `xdotool`.

```sh
cd tests;
chmod +x prepare copy-configs test

./prepare # Create a local Reaper installation
./copy-configs # Make current instance of reaper-keys testable
./test # Run every test and compare with reference projects
./test ololo.rks # Run only one test
./test ololo.rks -s # Run test slowly
```

If you don't use X11 you can have a look at `.github/workflows/wf.yml` to see
how x11 is emulated with Xvfb.

Each test is a sequence of keys you press to achieve some result. One notable
exception is a hotkey or a special key like "Return" (Enter) or "Backspace". In
that case, prefix line with `&` and enter the key combination after, like
`&Return`. Have a look at Reaper's project file
[docs](https://github.com/ReaTeam/Doc/blob/master/State%20Chunk%20Definitions).

To report performance issues,

1. Download "Lua profiler" from ReaTeam Scripts and "ReaImGui" from ReaTeam
   Extensions via ReaPack.
2. Change "profile" to "true" in internal/definitions/config.lua
3. In Reaper, click Actions > Running script > rk.lua > Terminate instances.
   There may be no "Running script", then just skip this step.
4. Press any key. A profiler window will open.
5. Click "Acquisition > Stop" in the profiler window after you're done
6. Click "Copy to clipboard". Paste in a GitHub issue.
7. When you're done, change "profile" back to false and repeat (3)
