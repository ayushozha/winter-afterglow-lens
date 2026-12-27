# Afterglow Lens

Photograph a gold bloom, a rose ring and a mint willow over a summer river. Time the shutter and save a strip of your own three exposures.

[Open Afterglow Lens](https://winterlabs.srv1165436.hstgr.cloud/afterglow-lens/) · [Watch the 25-second film](https://winterlabs.srv1165436.hstgr.cloud/afterglow-lens/watch.html) · [Read the project notes](projects/afterglow-lens/README.md)

[![Afterglow Lens film poster](projects/afterglow-lens/poster.jpg)](https://winterlabs.srv1165436.hstgr.cloud/afterglow-lens/watch.html)

Built for [Weekly AI Game Jam #7](https://itch.io/jam/weekly-ai-game-jam-5). OpenAI Codex developed the project and tests at Ayush Ojha’s request. See the [full credits and limitations](projects/afterglow-lens/README.md) for the methods, data and tools used.

## Run locally

Use Node.js 22 or newer and Python 3.12 from the repository root. The browser build uses Node's built-in modules.

```sh
npm test
npm run build
npm start
```

Open [the local app](http://127.0.0.1:8090/afterglow-lens/). The server binds to loopback. The film streams from Winter Labs.

## Browser checks

In a Python virtual environment, run these commands after the build. The test starts its own server for desktop and mobile checks.

```sh
python -m pip install -r test/requirements.txt
python -m playwright install chromium
python test/flows.py afterglow-lens
```

To test the hosted app and film playback, run `python test/flows.py afterglow-lens --url https://winterlabs.srv1165436.hstgr.cloud --video`.

## Source and film

The [application source](projects/afterglow-lens/) matches the [deployed project snapshot](https://github.com/ayushozha/winter-labs-2026/tree/0524324a61fe18e61d0d99b3b5f17f11203f0e9c/projects/afterglow-lens/) byte for byte. The per-project build and test runner are adapted for this repository.

The [Motion Studio composition](https://github.com/ayushozha/winter-labs-2026/tree/0524324a61fe18e61d0d99b3b5f17f11203f0e9c/motion/afterglow-lens) includes the creative brief and render checks. [Download the MP4](https://winterlabs.srv1165436.hstgr.cloud/films/afterglow-lens.mp4). The film’s SHA-256 digest is `952c0535d13624785af215db036de8ce567cf6d6520dcb92cc2507f6df2973b2`.
