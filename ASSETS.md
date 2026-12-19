# Demo media — drop targets

Drop a file at the exact path below and it upgrades automatically: both the
`/work` project card and the case-study page check `public/` at render time and
swap the styled "pending" placeholder for the real media. No code changes needed.

Run `pnpm media:status` any time to see what's present vs. still pending (it
reads `src/data/projects.ts`, so it never drifts).

| Project        | Kind         | Drop file at                                                  | Shows on                  |
| -------------- | ------------ | ------------------------------------------------------------- | ------------------------- |
| NutriScan      | image        | `public/images/projects/nutriscan/pipeline.png`               | /work card + case study   |
| Billions       | video        | `public/videos/billions-loop.mp4`                             | /work card + case study   |
| Billions       | poster       | `public/images/projects/billions/poster.png`                  | video poster frame        |
| scenario-arena | audio        | `public/audio/scenario-arena-clip.mp3`                        | case study (audio player) |
| venture-map    | image        | `public/images/projects/venture-map/map.png`                  | ✅ already present        |
| token-counter  | terminal-svg | `public/images/projects/token-counter/screenshot-savings.svg` | ✅ already present        |
| fly-brain      | image        | `public/images/projects/fly-brain/ride.jpg`                   | ✅ already present        |
| tastetogether  | image        | `public/images/projects/tastetogether/landing.jpg`            | ✅ already present        |
| garmin-mcp     | terminal-svg | `public/images/projects/garmin-mcp/merged-prs.svg`            | ✅ already present        |
| cal-dining     | image        | `public/images/projects/cal-dining/email-alert.jpg`           | ✅ already present        |
| FitPet         | image (gif)  | `public/images/projects/fitpet/fitpet.gif`                    | ⚠️ **nowhere** — see note |

## Notes

- **Filenames must match exactly** (case-sensitive) — the paths above are the ones
  in `src/data/projects.ts` and the case-study MDX. To use a different name, change
  the `demo.src` there too.
- **Formats:** image = `.png`/`.jpg`/`.gif` (gif animates); video = `.mp4` (H.264,
  autoplays muted/looped); audio = `.mp3`. Keep files reasonably small — they're
  served as static assets and load on the page.
- **Billions video:** the card and the case-study embed both accept a poster alone,
  so dropping just `poster.png` already upgrades the placeholder while the clip is
  still pending.
- **scenario-arena** is audio-only, so its `/work` card keeps the title placeholder
  (audio has no thumbnail); the playable clip appears on its case-study page.
- **FitPet renders nowhere right now.** It's `featured: false` (small cards have no
  media band) and has no case-study page, so `fitpet.gif` would sit unused. To make
  the drop count, either give FitPet a case study (add `src/app/work/(case-studies)/
fitpet/page.mdx` embedding the gif), promote it to `featured: true`, or drop the
  `demo` from its entry in `src/data/projects.ts`. `pnpm media:status` flags this.
