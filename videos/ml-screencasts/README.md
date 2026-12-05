# ML proof screencasts

Place MP4s here for the `/ml` proof-of-concept carousel (filenames below). Clips are **1280×720**, **30 fps** CFR, H.264, muted, `+faststart` for streaming. (High-refresh captures e.g. 120 Hz should be **time-normalized to 30 fps** for the web — do not ship variable / bogus `r_frame_rate`.)

**Carousel order:** integrated → discrete → distributed → chat.

```bash
mkdir -p public/videos/ml-screencasts
cp ~/Videos/Screencasts/TrainIntegrated.mp4 public/videos/ml-screencasts/
cp ~/Videos/Screencasts/TrainDiscrete1.mp4 public/videos/ml-screencasts/
cp ~/Videos/Screencasts/TrainDistributed1.mp4 public/videos/ml-screencasts/
cp ~/Videos/Screencasts/Chat.mp4 public/videos/ml-screencasts/
```

The repo ships only the four **720p** carousel clips above (~1–3 MB each). Keep full-res or long masters out of git.

## Web encode (from high-res captures)

From a wider capture (e.g. 2522×1186), scale to fit **1280×720** with letterboxing, strip audio, then normalize for browsers (constant **30 fps**, square SAR, Main profile):

```bash
cd public/videos/ml-screencasts
for f in TrainIntegrated.mp4 TrainDiscrete1.mp4 TrainDistributed1.mp4 Chat.mp4; do
  ffmpeg -y -i "$f" \
    -vf "scale=1280:-2:flags=lanczos,pad=1280:720:(ow-iw)/2:(oh-ih)/2:color=black" \
    -c:v libx264 -preset slow -crf 26 -pix_fmt yuv420p -profile:v main -level 4.0 \
    -r 30 -vsync cfr -movflags +faststart -an \
    "${f%.mp4}.web.mp4" && mv "${f%.mp4}.web.mp4" "$f"
done
```

One-liner **remux/re-encode** if an MP4 already is 720p but shows black in some browsers (bad VFR / SAR / wrong `r_frame_rate` from a 120 Hz display):

```bash
ffmpeg -y -i TrainIntegrated.mp4 -vf "format=yuv420p,setsar=1" \
  -c:v libx264 -preset slow -crf 26 -pix_fmt yuv420p -profile:v main -level 4.0 \
  -r 30 -vsync cfr -movflags +faststart -an TrainIntegrated_fixed.mp4
```

Tune `-crf` (23–28): higher = smaller files. The landing carousel uses **`aspect-[1261/593]`** (2522×1186 capture ratio) for the inner frame — wider than 16:9 — with `object-cover` on the 720p file so letterboxing is cropped.
