# Use

| Action | How |
|---|---|
| Window | `hyprtk-rec` |
| Settings | "Settings" in the window header |
| HUD | appears by itself while recording |
| Start / stop | `hyprtk-rec --toggle` (keyboard: `Super+Shift+Print`) |
| Start with a region | `hyprtk-rec start --source region --countdown 3` |
| Start with system audio | `hyprtk-rec start --audio system` |
| Stop and get the path | `hyprtk-rec stop --json` |
| Is it recording? | `hyprtk-rec status --json` |
| What can be recorded? | `hyprtk-rec sources` |
| Start a 30 s replay buffer | `hyprtk-rec start --replay 30` |
| Save the buffered seconds | `hyprtk-rec save-replay` |
| Trim the last recording | `hyprtk-rec trim --last --from 5 --to 20` |
| Trim a file (keep it) | `hyprtk-rec trim clip.mp4 --from 0:10 --to 0:45` |

Options: `--source output|region|window`, `--output NAME`, `--region "x,y WxH"`,
`--fps 5-240`, `--codec h264|hevc|vp9|av1`, `--quality low|medium|high`,
`--audio none|system|mic|mix`, `--device NAME`, `--countdown N`, `--dir PATH`,
`--backend auto|wf-recorder|wl-screenrec`, `--container mp4|mkv|webm|gif`,
`--window ADDRESS`, `--vaapi`, `--replay N`, `--no-cursor`, `--json`.

In the window: `Ctrl+R` toggles recording, `Space` pauses, `Esc` quits.

---

Back to **[Home](Home)** · [repository ↗](https://github.com/hyprtk/hyprtk-rec)
