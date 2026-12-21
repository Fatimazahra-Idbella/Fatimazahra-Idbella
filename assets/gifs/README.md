# Real GIFs: one hero GIF per section (full width, never side by side)

Save these files here, then uncomment the matching line in the root README.

| File            | What to look for (Giphy / Tenor)                                  |
|-----------------|--------------------------------------------------------------------|
| f1.gif          | "Max Verstappen onboard", "Red Bull RB F1 overtake", "lights out"  |
| ufc.gif         | "Islam Makhachev takedown", "Makhachev walkout"                    |
| space.gif       | "galaxy timelapse", "milky way night sky", "nebula zoom"           |
| chess.gif       | "chess queen sacrifice", "chess board timelapse"                   |

Tips
- Wide / 16:9 clips look best (they are displayed at full width).
- Keep each file under ~5 MB. Convert an MP4:
    ffmpeg -i clip.mp4 -vf "fps=15,scale=900:-1:flags=lanczos" -loop 0 f1.gif
- For a real video: drag the .mp4 into any GitHub issue/comment box, copy the
  generated URL and paste it alone on its own line in the README.
