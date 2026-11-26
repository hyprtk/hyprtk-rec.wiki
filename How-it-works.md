# How it works

```
hyprtk_rec/
  sources.py   hyprctl monitors/clients, slurp, geometry (no Qt)
  audio.py     pactl: default sink monitor, default source, source list
  recorder.py  argv builders, state file, start/stop/pause, backend/container choice
  notify.py    "Open folder" / "Copy path" on the saved notification
  trim.py      time parsing + ffmpeg stream-copy trimming
  store.py     naming, history, duration and size formatting
  settings.py  validated config file
  palette.py   pywal/bar theme → tokens
  bridge.py    QML facade: countdown, elapsed tick, notifications, recents
  cli.py       start/stop/toggle/status/pause/resume/sources
  app.py       QGuiApplication + QQmlApplicationEngine
  qml/         Main.qml (state card, options, recents), components/
```

Three things worth knowing:

1. **The state file is the API.** A keybinding starts a recording in one
   process and stops it in another; the pid, path, start time and pause
   accounting live on disk, not in memory. `pid_alive()` decides whether the file
   is truth or a leftover.
2. **SIGINT stops, SIGSTOP pauses.** Both encoders finalize their container on
   SIGINT, which is why "stop" waits for the process instead of killing it.
   Pause is the kernel's signal, so the file keeps its timeline but the frozen
   frames are written on resume — good enough for a demo, not frame-accurate.
3. **The backend is a policy, not a hard dependency.** `auto` prefers
   `wl-screenrec` (GPU-encoded, ~2% CPU in its own benchmarks) and falls back to
   `wf-recorder`; an explicit choice that is missing is an error, never a silent
   switch.

---

Back to **[Home](Home)** · [repository ↗](https://github.com/hyprtk/hyprtk-rec)
