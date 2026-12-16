# Untold India

**An AI-assisted short-video pipeline for the untold stories of Indian history.**

Untold India turns little-known moments from Indian history into short vertical videos (Reels / Shorts, 30–90 seconds). Each video starts from real historical sources and original artwork, and uses AI tools to help with scripting, visuals, voiceover and editing.

Built for a build-a-thon.

---

## First episode

**The war elephants Citranand and Udiya** — a Mughal painting from the Akbarnama tradition showing two of Emperor Akbar's elephants in combat. The video will explore what the painting shows, who made it, and the story behind it.

---

## How a video gets made

Each stage has its own folder. Work flows top to bottom:

| # | Stage | Folder | What goes here |
|---|-------|--------|----------------|
| 1 | Research | `research/historical-sources/` | Notes, citations and links from books, museums and archives |
| 1 | Research | `research/original-artwork/` | Reference images of the original artwork (with source and licence noted) |
| 1 | Research | `research/painting-analysis/` | Breakdowns of each painting: artist, date, details, symbolism |
| 2 | Script | `scripts/` | Narration scripts, with every fact traced to a source |
| 3 | Storyboard | `storyboards/` | Shot-by-shot plan: what's on screen, what's said, how long |
| 4 | Visual prompts | `visual-prompts/` | Prompts for AI image/video tools, one file per shot |
| 5 | Images | `generated-images/` | AI-generated stills |
| 5 | Video clips | `generated-videos/` | AI-generated or animated clips |
| 6 | Voice | `voiceovers/` | Narration recordings |
| 6 | Sound | `audio/` | Music and sound effects (royalty-free, licence noted) |
| 7 | Edit | `edits/` | Editing project files and rough cuts |
| 8 | Export | `exports/` | Final rendered videos |
| 8 | Publish-ready | `output/` | Final video + caption, hashtags, thumbnail — ready to post |
| 9 | Results | `analytics/` | Views, retention and engagement after posting |

---

## Principles

- **Accuracy first.** Every claim in a script must trace back to a source in `research/`. If a detail is uncertain or disputed, the video says so.
- **Credit the original.** Original artworks and their holding museums are credited in every video.
- **AI is labelled.** AI-generated visuals are disclosed, and never passed off as historical artwork.
- **Free tools by default.** Paid services are only used after a deliberate decision.
- **No secrets in the repo.** API keys live in a `.env` file, which `.gitignore` keeps out of version control.

---

## Status

- [x] Project structure set up
- [ ] Research: Citranand and Udiya painting
- [ ] Script
- [ ] Storyboard
- [ ] Visuals
- [ ] Voiceover and audio
- [ ] Edit and export
- [ ] Publish

---

## ▶ Run it: one command

```bash
pip install numpy opencv-python pillow scipy   # plus ffmpeg on your PATH
python pipeline/make_video.py
```

This renders the illustrated scenes and captions, builds the original soundtrack, and writes **`output/untold-india_ep001.mp4`** (1080×1920, 90 s).

| File | What it does |
|---|---|
| `pipeline/make_video.py` | The one command: render, then soundtrack, then the final MP4 |
| `pipeline/render_episode.py` | Scene timeline and captions (edit the `S` list for a new topic) |
| `pipeline/chars.py` | Reusable illustrated characters (elephants, soldiers, riders) |
| `pipeline/music.py` | Original synthesized soundtrack, with no third-party audio |

**New episode:** research → `scripts/` → edit the scene list `S` in `render_episode.py` → run the command.

No API keys are needed. Any future keys go in `.env`, which is git-ignored.
