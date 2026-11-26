<p align="center"><img src="banner.png" alt="hyprtk-rec — part of the hyprtk suite" width="100%" /></p>

# hyprtk-rec

**Part of the hyprtk suite** · version **0.2.5** · [repository ↗](https://github.com/hyprtk/hyprtk-rec) · [changelog ↗](https://github.com/hyprtk/hyprtk-rec/blob/main/CHANGELOG.md)


A Wayland-native screen recorder for the hyprtk desktop. Pick a monitor, a
region or a window, choose audio, press record. The app drives `wf-recorder` (or
`wl-screenrec` when it is installed) and stays out of the encoder's way.

![The recorder window](rec-window.png)

![Recording](rec-recording.png)

## What it does

- **Three sources** — the focused monitor (or a named one), a region drawn with
  `slurp`, or a window: the focused one by default, or any open window chosen
  from the picker (`--window ADDRESS` on the command line).
- **Audio** — off, system audio (the default sink's monitor), the default
  microphone, or **both** (a null sink fed by two loopbacks, so the recording has
  one mixed track); any named PipeWire/PulseAudio source via `--device`.
- **Sensible defaults** — 60 fps, H.264, CRF-based quality, MP4, cursor
  included, countdown off, CPU encoding.
- **VAAPI (opt-in)** — `--vaapi` / Encoder → VAAPI for h264 and hevc. The device
  is probed before it is offered: a `renderD*` node is not the same as a working
  VAAPI stack, and the window says why when it is not.
- **A real toggle** — `hyprtk-rec --toggle` starts if idle and stops if
  recording, from a keybinding, with no window involved.
- **State that survives the process** — the running recording is described in
  `$XDG_RUNTIME_DIR/hyprtk-rec/state.json`, so `status` and `stop` work from a
  second invocation and a stale file is cleaned up after a crash.
- **Pause and resume** — `SIGSTOP`/`SIGCONT`, best effort, documented below.
- **A recording HUD** — a pinned 240x56 window with the timer and Pause/Stop,
  visible for as long as a recording runs (including one started by a
  keybinding), and it never takes focus.

![The recording HUD](rec-hud.png)
- **Recent list** — every finished file with duration and size, open or delete.
- **A settings sheet** — the "Settings" link in the header opens the things the
  daily panel does not hold: the save folder (editable, `~` expanded),
  notifications on/off, the length of the recent list, the encoder backend
  (auto / wf-recorder / wl-screenrec) and a reset to defaults.
- **GIF output** — `container: gif` writes an animated GIF through
  `wf-recorder` (frame rate capped at 30, no audio track). Everything else stays
  a video container.
- **Buttons on the notification** — "Open folder" and "Copy path", handled by a
  detached helper so the buttons still work after the window has closed. A
  daemon that does not support actions gets the same notification without
  buttons rather than nothing.
- **Replay buffer (where `wl-screenrec` installs)** — `--replay 30` keeps the last
  30 seconds in memory; `Save replay` (window button, HUD, or
  `hyprtk-rec save-replay`) flushes them and keeps recording. Without
  `wl-screenrec` the setting is disabled and says why.
- **Trim without re-encoding** — `hyprtk-rec trim clip.mp4 --from 12 --to 30`
  (or `--last`) cuts with ffmpeg's stream copy; `--reencode` is the
  frame-accurate, slower option, `--replace` overwrites the original.
- **A crash does not lose the file** — the state file records the path, and the
  next start adopts a partial recording whose encoder is gone instead of
  forgetting it.

## Install

```sh
./install.sh            # ~/.local/share/hyprtk-rec + ~/.local/bin/hyprtk-rec
./install.sh --system   # /usr/local (used by the live ISO)
./install.sh --uninstall
```

Requirements: `python3` + PySide6 (Qt Quick) and one recorder — `wf-recorder`
is already a suite dependency; `wl-screenrec` is optional and faster. `slurp`
for region selection, `pactl` for audio device discovery, libnotify for
notifications.

`wl-screenrec` is built from upstream's git head, not the AUR release: the 0.3.2
tarball predates the ffmpeg-9 support commits, and the AUR `-git` lockfile pins
`ffmpeg-next`/`ffmpeg-sys-next` 9.0.x, which do not compile against ffmpeg 9.1.
`packaging/wl-screenrec-git/PKGBUILD` bumps both crates (semver-compatible with
upstream's `9.0.0` requirement) and builds from main:

```sh
cd packaging/wl-screenrec-git && makepkg -f && sudo pacman -U wl-screenrec-git-*.pkg.tar.zst
```

VAAPI needs the Mesa driver (`libva-mesa-driver`) **and** a session that is not
pinning `LIBVA_DRIVER_NAME` to another vendor — an NVIDIA env block applied on an
AMD box makes `vainfo` fail with `-1` and both recorders lose the GPU path.

## In this wiki

- **[Configuration](Configuration)**
- **[How it works](How-it-works)**
- **[Use](Use)**

---

Install instructions are in the [repository README ↗](https://github.com/hyprtk/hyprtk-rec#install); the wiki keeps the longer-form notes.
