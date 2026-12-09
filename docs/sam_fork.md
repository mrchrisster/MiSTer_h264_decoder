# The MiSTer SAM fork: the player on a small framebuffer, no info panel in `play`

This fork (`mrchrisster/MiSTer_h264_decoder`) carries one change for MiSTer SAM's
commercials, which run `h264player play FILE`.

## Why

`/dev/fb0` is sized by Main from its video mode (`video.cpp` `video_fb_config`): with
`fb_terminal=2`, `vga_scaler=0` and no direct video Main sizes the console for a 15 kHz
VGA screen, 640 x 240, so the framebuffer is 614,400 bytes. Upstream's `ui_open()` refused
anything below two 720 x 480 pages (`MIN_FB`, 1,382,400 bytes) and the player exited before
playing, even in `play FILE` mode where nothing is shown but the video.

## What changed (`clients/common/ui.c`)

- `ui_open()` no longer fails on a small framebuffer: it logs
  `ui: the framebuffer is small (...)` and carries on.
- `ui_draw()` already drew to the lines that fit (two pages of the raster's width); with
  fewer than `MIN_UI_LINES` (120) it now draws nothing and keeps the overlay hidden, so the
  video plays with no UI rather than none at all.
- `play FILE` starts the video with no info panel (`clients/player/src/main.c`
  `start_file`): SAM's commercials showed the file name for a few seconds. The panel
  still opens on a button press, as before.
- The core, the interface and every other client are unchanged.

## Building

The player as SAM ships it is linked fully static (`-static`), so it does not depend on the
MiSTer's glibc version; the upstream build (`clients/player/build.sh`) is unchanged.
