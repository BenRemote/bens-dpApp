# Ben's DP — Dynamics Profiler

A studio dynamics profiler that runs entirely in the browser. Drop in a master and it
measures crest factor, PLR, PSR, micro- and macro-dynamics, draws a peak/RMS envelope,
and exports a session sheet you can file with a project. A companion to CX Sonic Analyzer.

It is a single, self-contained `index.html` file. No build step, no framework, no backend,
no dependencies beyond the web fonts. Open the file and it works.

## What it measures

| Metric | What it is | What it tells you |
| --- | --- | --- |
| Crest factor | Peak vs RMS across the whole track (dB) | Wide gap = transients intact; narrow = squashed |
| PLR | True peak minus integrated loudness (dB) | Headroom vs perceived loudness; small = brick-walled |
| PSR | True peak minus loudest 3 s loudness (dB) | Crushing in the loudest section specifically |
| Micro-dynamics | Median short-window (100 ms) peak-to-RMS gap (dB) | How much individual hits poke out |
| Macro-dynamics | Loudness range across the track (LU) | The quiet-to-loud arc of the song |

It also reports integrated loudness (LUFS) and true peak (dBTP), and tells you in plain
language how the track sits relative to the ~−14 LUFS target most streaming services
normalise to.

## How it works

1. The file is decoded in the browser to raw samples — nothing is uploaded.
2. Loudness is measured the way a LUFS meter does: the audio is run through an
   `OfflineAudioContext` with the ITU-R BS.1770 K-weighting filters (implemented as two
   `IIRFilterNode` stages), then gated per the standard.
3. The decoded samples are windowed for peak, RMS, true peak (4× oversampled estimate),
   and the dynamics figures.
4. Results render to screen and to a Canvas 2D session sheet exported as JPG.

All decoding and analysis happen on your device. No audio is uploaded, stored, or sent.

## Accessibility

Designed to be calm and predictable: stable layout with controls in fixed places, an
explicit "reduce motion" toggle that also respects `prefers-reduced-motion`, literal
plain-language verdicts, determinate progress (never a vague spinner), status shown with
icon + text + colour (not colour alone), and tooltips that open on hover and keyboard
focus and stay until dismissed.

## Run it locally

Open `index.html` in any modern browser. That's it. (Web fonts load from Google Fonts;
without a connection the layout falls back to system mono/sans.)

## Deploy with GitHub + Vercel (browser only, no CLI)

There is no command-line step. Everything below is done in the web UI.

### 1. Put it on GitHub

1. Sign in at [github.com](https://github.com) and click **New repository**.
2. Name it (e.g. `bens-dp`), keep it Public or Private, and create it.
3. On the empty repo page, click **uploading an existing file**.
4. Drag in `index.html` and `README.md`.
5. Click **Commit changes**.

The entry file must be named `index.html` so it serves at the site root.

### 2. Deploy on Vercel

1. Sign in at [vercel.com](https://vercel.com) with your GitHub account.
2. Click **Add New… → Project**.
3. Find your repo in the list and click **Import**.
4. Leave every setting at its default — there is no framework, build command, or output
   directory to set. It is a static file.
5. Click **Deploy**.

Vercel gives you a live URL in a few seconds. Every later commit to the repo (made through
the GitHub web UI) redeploys automatically.

### Updating later

Edit `index.html` directly on GitHub (open the file → pencil icon → commit), or upload a
new version with **Add file → Upload files**. Vercel redeploys on each commit.

## Constraints (by design)

- One self-contained HTML file. No bundler, no framework.
- No backend, no server, no uploads.
- All audio processing client-side via the Web Audio API and `OfflineAudioContext`.
- No browser storage — state lives in memory only and clears on refresh.

## Notes on accuracy

True peak is a 4× oversampled estimate, not a certified BS.1770-4 true-peak meter; loudness
gating follows BS.1770 / EBU R128. Treat the figures as a fast, honest profiling aid, not a
substitute for a calibrated compliance meter when one is contractually required.

## License

Add a license of your choice before publishing.
