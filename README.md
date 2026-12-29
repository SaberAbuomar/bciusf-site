# BCI Build Sprint

[Visit the event site](https://bciusf.club/) · [USF Brain Computer Interface Club](https://bullsconnect.usf.edu/bcic/leadership-team/)

A 12-hour hackathon at the University of South Florida where students built projects with EEG headsets. The site brings together the event tracks, schedule, sponsors, FAQs and application information for the November 2026 event.

## Preview locally

From the repository root, run the following command with Python 3.

```sh
python -m http.server 8000 --bind 127.0.0.1
```

Open [the local preview](http://127.0.0.1:8000/). No package install or build step is needed.

## Working on the site

| Path | Purpose |
| --- | --- |
| [index.html](index.html) | Landing page and event details |
| [apply.html](apply.html) | Application page |
| [assets/](assets/) | Site artwork and supporting files |
| [CNAME](CNAME) | Custom domain for GitHub Pages |

Before publishing an update, check the mobile layout, section links and application destination. Keep the domain file intact unless the club is moving the site.
