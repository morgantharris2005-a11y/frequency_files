# FrequencyFiles: handoff

*For picking this project up in a new chat. Written 15 December 2026. Attach this file and `frequency_files.zip` to the new chat.*

## What it is

FrequencyFiles is a house-music discovery app for Manchester, made by **Morgan Harris** as a uni prototype. It started as a Figma Make design and is now a working web app.

## Live links

| What | Link | Who can see it |
|---|---|---|
| The app | https://claude.ai/artifact/L2bvVz9fFv4jKsWZbtg3ps | Public |
| iPhone 18 Pro mockup with quick actions | https://claude.ai/artifact/CveMFZgmpDrEj6inTq582Z | Private (only Morgan) |

GitHub account: **morgantharris2005-a11y**. Repositories: `frequency_files` (new, **still empty**, see below), `FrequencyFiles-App` and `FrequencyFiles-Music-App` (earlier uploads).

## Still to do

1. **Push the project to `frequency_files`.** The commit is ready, but every push is refused with "Claude doesn't have GitHub access to morgantharris2005-a11y/frequency_files". The GitHub sign-in connection works, but the Claude GitHub App doesn't have write access to the repository. To fix it:
   - Install the app or give it the repository: https://github.com/apps/claude/installations/select_target → morgantharris2005-a11y → All repositories → Install/Save
   - Then re-link it to Claude: https://claude.ai/customize/connectors?auth_start=github&auth_start_force=1
   - Or skip all that: upload the contents of `frequency_files.zip` through GitHub's website. Show hidden files first with Cmd + Shift + . so the `.github` folder goes in.
2. After the push, set **Settings → Pages → Source → GitHub Actions** in the repository. The app then publishes at `https://morgantharris2005-a11y.github.io/frequency_files/`, with the mockup at `/mockup.html`.

## Screens and features

- **Home:**
  - The turntable logo spins and the tonearm drops onto the record when the app opens.
  - Dad's voice note plays over a music loop taken from the documentary.
  - Browsers block sound until the first tap, click or key press, so the sound starts then. That first tap doesn't stop it, even if it lands on the vinyl.
  - After that, pressing the vinyl stops it (the music slows and fades over about 2.5s) or starts it again.
  - Leaving Home fades the music out.
- **What's On:**
  - Seven demo nights, all 18+. They cover disco, tech, deep, classic, piano (Piano Energy, the **featured** demo listing, shown first), soulful and acid.
  - Filters for sound, date and price, with date and price side by side.
  - Listings are sorted featured first, then "Matches your sound" (from the profile), then date.
- **Event pages:** what you'll hear, a genre sound clip made live in the browser, an anonymous "who's interested" count, and a ticket link.
- **History:**
  - A timeline with a draggable scrubber.
  - Story pages (Chicago, Atlantic, Haçienda, Rave).
  - **Session 1**, Morgan's documentary made with his dad about the 1990s rave scene. The cover is the frame with the logo. The credit reads "Made by Morgan Harris, creator of FrequencyFiles · Session 2 coming soon".
- **Listen:** ported from Morgan's Lovable project. Artist cards, listening trails (orange only on hover or press), 30-second Apple Music previews (these only work when self-hosted, not in the Claude preview), a queue, a mini player, and a full-width vinyl you can scratch.
- **Saved:** saved nights.
- **Settings:** profile and sounds, past events, recently listened, calendar, notifications, ticketing FAQ, Safety & Privacy, Terms of Service (draft) and Privacy controls.
- **Insights:** creator-only, using Claude's artifact storage. Shows saves, ticket clicks and revisits.
- **Also in the app:**
  - pull-to-refresh with a spinning vinyl
  - a cookie/consent banner: statistics on by default with an opt-out, Apple previews only after Accept
  - links that open any screen directly (`#events`, `#event-piano-energy`, `#story-hacienda`, `#settings-terms`, …)

## Morgan's preferences so far

- Keep the original colours: cream `#fffdf8`, ink `#454d43`, orange `#f87525`, mist `#e2e7e3` (from the design). He asked to **remove** a grey-green background experiment.
- Fonts are Oswald, DM Sans, Archivo Black, Anton and Inter.
- Nav order: Home, What's On, Listen, History, Saved. What's On comes before History because his research showed people read the history after going to an event.
- House, decoded was removed, because event pages already have sound examples.
- The Home vinyl audio is **Dad's voice note**, taken from a WhatsApp screen recording Morgan uploaded:
  - The words stay clear, with a gentle slow-down (to about 80% speed) on the last 0.7s that fades into the music.
  - Light, clean echo: two quiet repeats in time with the beat.
  - Earlier versions that were too slurred or too echoey were rejected.
- The music loop is two 4-bar phrases from the rave-footage section of the documentary, cut so the loop is seamless.
- He likes a short summary of changes after each round. His decision log uses those summaries.

## Project structure (in `frequency_files.zip`)

```
src/js/            the app, one file per page or feature (one shared scope, joined in order by src/build-manifest.json)
src/styles/        CSS in number order (00 = original Figma design)
src/assets/        images, audio (dad-voice-note.mp3, documentary-music-loop.mp3), fonts + licences
src/mockup/        iPhone 18 Pro presentation page template
public/media/      session1.mp4 (24.4 MB, under GitHub's 25 MB web-upload limit) + cover
scripts/build.mjs  zero-dependency Node build → dist/index.html and dist/mockup.html
scripts/dev.mjs    local server with rebuild-on-save (npm run dev → http://localhost:5173)
.github/workflows/deploy.yml   builds and publishes to GitHub Pages on push to main
tools/make_logo_layers.py      re-cuts the logo into turntable + tonearm layers
```

`npm run build` reproduces both live pages byte for byte. Node 20 or newer is needed. There's nothing to install.

## Technical notes for whoever continues

- The app is a single self-contained HTML page: plain JavaScript with no framework, delegated `data-act` clicks, and re-rendering through innerHTML.
- **Turntable:**
  - The logo is split into a turntable layer (arm painted out), a canvas that redraws the record rotating in perspective, and a tonearm layer that rotates 28° from a pivot.
  - Perspective model: `x = 410 + 261.2·u/(1−0.3013·v)`, `y = (197.64 + 54.65·v)/(1−0.3013·v)` (source pixels, 1014×755 artwork).
- **Audio:**
  - Everything is Web Audio, and the music loops sample-accurately.
  - The voice comes in two beats after the music (beat = 5.783/16 s).
  - The music dips to 55% under the voice, then rises.
- **Shared counts:** the "interested" counts and Insights only work on the Claude link. On GitHub Pages, everything falls back to each person's own device.
- **The mockup** loads the app inside an iframe (srcdoc) in an iPhone 18 Pro frame: 402×874 screen, smaller Dynamic Island, colours Black/Silver/Burgundy/Glacier.

## Things to keep in mind

- **Copyright:** the documentary and the music loop include tracks by other artists. That's fine for a uni prototype, but they'd need licensing if the app goes public or commercial.
- **Demo content:** the Terms of Service and the event listings are drafts/demo content.
- **Licence:** there's no licence file yet. That's Morgan's choice.
