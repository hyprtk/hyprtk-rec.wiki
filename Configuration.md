# Configuration

`~/.config/hyprtk-rec/config.json`:

| key | meaning |
|---|---|
| `source` | `output`, `region` or `window` |
| `window` | Hyprland client address from the picker (empty = focused) |
| `fps` | 5–240 |
| `codec`, `quality` | `h264`/`hevc`/`vp9`/`av1`, `low`/`medium`/`high` |
| `audio` | `none`, `system`, `mic`, `mix` |
| `countdown` | seconds before recording (0–30) |
| `dir` | output directory (empty = `~/Videos/Recordings`) |
| `backend` | `auto`, `wf-recorder`, `wl-screenrec` |
| `container` | `mp4`, `mkv`, `webm`, `gif` |
| `cursor` | include the pointer |
| `replay` | seconds of replay history, `wl-screenrec` only (0 = off) |
| `vaapi` | GPU encoding (probed; off by default) |
| `notify` | start/stop notifications |

Files are named `hyprtk-YYYY-MM-DD_HH-MM-SS-<source>.mp4` and logged to
`~/.config/hyprtk-rec/history.jsonl`.

---

Back to **[Home](Home)** · [repository ↗](https://github.com/hyprtk/hyprtk-rec)
