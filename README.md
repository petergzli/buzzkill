# Buzzkill

You are the fly. He is having a bad day.

A 3D browser game in a single `index.html`: ten levels against one increasingly unreasonable man, from a bare hand to an electric racket. Eat his crumbs, read his wind-ups, and don't get flattened.

**Play:** https://d27lzs2zh67e6k.cloudfront.net

Everything is procedural: models, textures, animation and sound are generated in code with Three.js, WebGL and the Web Audio API. There are no asset files.

## Controls

| Input | Action |
| --- | --- |
| Mouse | Steer |
| W / S | Faster / slower |
| A / D | Strafe |
| Space / Shift | Climb / dive |
| Q or right-click | Dodge dash |
| Arrow keys | Crawl when landed |
| Esc | Pause |

## Run locally

Serve the folder with any static server (the game loads Three.js from a CDN), for example:

```
python3 -m http.server 8000
```

Then open http://localhost:8000.
