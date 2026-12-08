# My Video Editing Work

A small, dependency-free portfolio site for video edits. Plain HTML, CSS and JS — no build step.

## Run it
Just open `index.html`, or serve the folder (e.g. `python3 -m http.server`) and visit http://localhost:8000.

## Add or change a video
1. Put the file in `videos/` (MP4, H.264 + AAC plays everywhere), e.g. `video6.mp4`.
2. Make a thumbnail: `ffmpeg -ss 2 -i videos/video6.mp4 -frames:v 1 -vf scale=540:-2 -q:v 4 videos/video6.jpg`
3. Copy one `<div class="video-card">…</div>` block in `index.html`, then update the file names, title, duration and the Instagram link.

Tip: run `ffmpeg -i in.mp4 -c copy -movflags +faststart out.mp4` so videos start playing before they fully download.

## Shortcuts
`T` theme · `G` gallery/cinema · `F` favorites only · `←` `→` step through reels in cinema mode
