Put the screens for the design TV in this folder, then list them in the #tvChannels block of src/index.html
(or directly in dist/index.html). The README at the top of the project has the steps.

Screenshots: WebP, about 1600px wide, quality 80. That is roughly 100 to 200 KB each.
Short clips:  MP4 (H.264), 1280px wide, 6 seconds or less, no sound. Under 1.5 MB each.
              ffmpeg -i clip.mov -vf scale=1280:-2 -an -c:v libx264 -crf 28 -movflags +faststart clip.mp4
Avoid animated WebP and GIF: for the same clip they come out two to five times heavier than an MP4.
