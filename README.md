# Stillwater Journal

A calm journaling site set beside a lake. The colours, the 3D landscape (Three.js) and the dashboard follow the time of day: morning, afternoon, evening, night and late night.

## Features

- Five time-of-day themes that change on their own, plus a manual preview and a 48-second "watch a day go by" time-lapse.
- A Three.js scene with hills, trees, cottages, a shore road with cars and street lamps, and a dotted lake that ripples softly while you type. The sun and moon follow the real clock.
- A minimal editor: heading, bold, italic and images up front, with the rest under **More**. Markdown shortcuts work: `# `, `## `, `- `, `1. `, `> `, `[] ` and `---`.
- A mood and tags for each entry, autosave, and a focus mode.
- A journal page with search, mood and time-of-day filters, and a 16-week mood calendar.
- Export to Markdown, plus backup and restore as JSON.

## Run locally

It's a single static file with no build step.

```bash
python -m http.server 8765
# open http://localhost:8765
```

## Deploy on Vercel

1. Push this folder to a GitHub repository.
2. In Vercel, choose **Add New → Project** and import the repo.
3. Set the framework preset to **Other**. Leave the build command empty and set the output directory to the repo root (or to this folder if it sits inside a larger repo).
4. Deploy.

## Where entries are stored

On a normal website, entries and images are saved in the visitor's own browser (`localStorage`). They stay on that device and in that browser only, and clearing site data erases them. Use **Journal → Back up** regularly, and **Restore** to move entries to another browser or device.

Images are resized before saving, but browser storage is limited to about 5 MB, so a journal with many photos will fill it quickly.
