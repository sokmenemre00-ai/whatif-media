# whatif-media

Finished episodes of **History's Closest Calls** (YouTube Shorts, 1080×1920), kept here so scheduling tools such as Metricool can download them from a public link.
The production code lives in a separate private repository; this one holds only the final files.

Each episode has a folder `episodes/epNN_<clip>/` with:

| File | What |
|---|---|
| `<clip>.mp4` | final video |
| `<clip>_cover.jpg` | thumbnail |
| `<clip>_title.txt` | YouTube title |
| `<clip>_description.txt` | YouTube description (with hashtags) |
| `<clip>.json` | all of the above, plus the direct links |

Direct download link of a file:
`https://raw.githubusercontent.com/sokmenemre00-ai/whatif-media/main/episodes/epNN_<clip>/<file>`

`episodes.json` lists every episode, newest first, with those links.
