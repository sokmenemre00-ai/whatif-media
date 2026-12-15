# whatif-media

Finished episodes of **History's Closest Calls** (YouTube Shorts, 1080×1920), published for scheduling tools such as Metricool.
The production code lives in a separate private repository; this one holds only the final files.

Each episode is a GitHub Release tagged `epNN-<clip>` (e.g. `ep12-c18_hero`) with these assets:

| File | What |
|---|---|
| `<clip>.mp4` | final video |
| `<clip>_cover.jpg` | thumbnail |
| `<clip>_title.txt` | YouTube title |
| `<clip>_description.txt` | YouTube description (with hashtags) |
| `<clip>.json` | all of the above in one file |

Direct download link of an asset:
`https://github.com/sokmenemre00-ai/whatif-media/releases/download/<tag>/<file>`

`episodes.json` lists every episode with those links.
