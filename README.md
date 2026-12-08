# Aaryan Muku — Portfolio

A personal portfolio presenting software engineering experience, selected projects,
and a little experimentation. Built with plain HTML, CSS, and JavaScript and
published through GitHub Pages.

**[Visit the live portfolio](https://aaryan-mk7.github.io/AaryanMk-profile/)**

See the [changelog](CHANGELOG.md) for completed updates and deployment verification.

## Project overview

- A focused introduction and featured Ripple preview before the experience list.
- Experience, projects, about, and contact sections.
- Expandable project panels with synchronized SVG diagrams, categories, captions,
  and project counters.
- Consistent architecture-style concept diagrams for all six projects, showing
  their core components and connections rather than product logos.
- Portrait hover effects and responsive desktop/mobile layouts.
- A fixed background-music player with play/pause, desktop seeking, volume,
  mute/unmute, looping, loading feedback, and retry behavior.
- Keyboard navigation, visible focus indicators, and reduced-motion support.
- Native project details and audio controls remain usable without JavaScript;
  diagram synchronization and the custom player require JavaScript.

There is no application backend, package installation, or build step. A browser
runs the website directly; Python 3 is useful for local preview, and Node.js is
optional for checking JavaScript syntax.

## Repository structure

- [index.html](index.html) — page content, metadata, project panels, inline SVG
  diagrams, navigation, and audio markup.
- [styles.css](styles.css) — typography, colors, layout, breakpoints, effects,
  focus styling, and the fixed music bar.
- [script.js](script.js) — project synchronization, music controls and recovery,
  and the automatic copyright year.
- [assets/](assets/) — public media:
  - `Aaryan_Muku_Resume.pdf` — downloadable résumé.
  - `aaryan-muku.jpg` — portrait.
  - `monogram.svg` — favicon.
  - `in-the-air-tonight.mp3` — soundtrack.
  - Employer logo images.
- [.github/workflows/pages.yml](.github/workflows/pages.yml) — validation and
  GitHub Pages deployment.
- [.nojekyll](.nojekyll) — static-hosting marker.
- `README.md` — project overview and maintenance instructions.
- [CHANGELOG.md](CHANGELOG.md) — completed updates, deployment references, and
  verification scope.

Keep private documents, credentials, local backups, and temporary review artifacts
out of the tracked repository. The deployment packages the repository root.

## Local preview

From the repository root:

```sh
python3 -m http.server 8080 --bind 127.0.0.1
```

Open <http://127.0.0.1:8080>. Stop the server with **Ctrl+C**.

Use relative, case-correct paths for website assets so they work both locally and
under the production `/AaryanMk-profile/` path.

## Maintenance

### Content, experience, and résumé

- Edit page content in `index.html`.
- Keep the hero's featured project, optional status label, concept sketch, and link
  consistent with its entry in the project list. The Ripple link targets its
  summary's `project-ripple` ID; JavaScript opens and synchronizes that panel.
- Keep the biography, experience dates, project status, contact links, résumé,
  page description, social metadata, and structured Person data consistent.
- Replace the résumé at its existing path, or update every link if renaming it.
- Preserve image alt text, meaningful headings, unique IDs, and valid fragment
  targets.
- Review the fallback copyright year periodically; JavaScript updates the visible
  year automatically when enabled.

### Add or remove a project

1. Add or update a `<details class="project">` panel and its corresponding SVG.
2. Match the panel's unique `data-project` value to the SVG's `data-art` value.
3. Set `data-category`, `data-caption`, the project number, description, stack,
   optional status label, and repository link.
4. Update the navigation's displayed project count and the initial
   `#project-counter` value.
5. Keep the initially open panel, visible SVG, category, caption, and counter
   aligned. Other initial SVGs should retain their `hidden` attributes.
6. Check mouse, keyboard, and touch interaction. With JavaScript enabled, opening
   one panel should close the others and update the illustration.

### Styling and responsive behavior

- Make visual changes in `styles.css`; retain the reduced-motion media query and
  visible keyboard focus styles.
- Check narrow phones, tablets, and desktop layouts after changing spacing,
  typography, or project content.
- If the music bar's height changes, keep its height variable and the page's bottom
  spacing coordinated so the bar does not cover content or footer links.
- Preserve usable controls on touchscreens; hover effects must not be required to
  access content.

### Background music

- Replace the audio asset only with media you have permission to publish.
- Update the audio `src`, fallback link, displayed title/artist, and accessible
  labels in `index.html`. Also update the track name used by `script.js` when it
  generates play/pause labels.
- Preserve explicit click-to-play rather than forced autoplay, native looping,
  loading/error feedback, and retry behavior.
- The custom player starts at 35% volume. If changing that default, update the
  volume input's initial value and accessible text together.
- Keep native audio controls in the HTML. JavaScript hides them only after enabling
  the custom controls.
- The seek timeline is intentionally hidden in the compact mobile layout.
- Playback continues during on-page navigation. Leaving the page pauses playback;
  settings are not persisted across reloads.

## Validate before publishing

From the repository root:

```sh
node --check script.js
git --no-pager diff --check
```

Then review the site in a browser:

- Open every project and verify its diagram, caption, category, and counter.
- Follow the featured Ripple link and load `#project-ripple` directly; both should
  open Ripple and synchronize its diagram. Without JavaScript, the link should
  still reach its keyboard-operable project summary.
- Check navigation, back-to-top, résumé, contact, and external project links.
- Verify portrait and link hover effects without relying on them for navigation.
- Confirm that music starts only after pressing Play and produces sound.
- Exercise play/pause, seeking, volume, mute/unmute, looping, and rapid clicks.
- Confirm that changing sections or projects does not interrupt playback.
- Check loading failures and retry behavior using browser network controls.
- Test narrow/mobile layouts, touch controls, keyboard navigation, and reduced
  motion; ensure the fixed player does not cover content.
- Disable JavaScript and check that project descriptions and native audio remain
  usable.
- Inspect the browser Console and Network panels for unexpected errors.

Use desktop Chrome and a real mobile device when possible, including Safari on
iPhone. Emulation does not establish physical-device audio behavior.

**Current automation boundary:** the GitHub workflow checks the HTML doctype,
duplicate IDs, fragment targets, résumé presence, and whitespace. It does not run
JavaScript syntax checks or a full browser, accessibility, or music regression
suite. Run the checks above when changing content or interactions.

## Publish updates

1. Start a feature branch from an up-to-date `main`.
2. Make focused changes, review the diff, and run the validation steps above.
3. Commit using the configured human maintainer identity and open a pull request.
4. Wait for the **Validate and deploy portfolio** workflow's validation job.
5. Merge into `main`. The workflow deploys automatically after validation succeeds;
   pull requests do not deploy.
6. Open the public website and verify the changed content, asset loading, and music
   controls. A green workflow alone is not proof that fresh content is being served.

The workflow also supports manual dispatch. For a manual production deployment,
select `main` and retain the `github-pages` environment and its production branch
restriction. GitHub Pages must use **GitHub Actions** as its publishing source.

## Troubleshooting and routine upkeep

- **Old content after deployment:** confirm the workflow used the expected `main`
  commit, compare its uploaded artifact with the live files, and allow for CDN
  refresh. Retry a manual workflow dispatch from `main` if necessary rather than
  rewriting Git history.
- **No music:** press Play, check player and device mute/volume settings, inspect
  the MP3 request, and use the displayed retry action. The file should be served
  as audio; range requests may return HTTP 206.
- **Wrong project diagram:** check matching `data-project`/`data-art` values and the
  initial visible/open state. SVG visibility is represented by the `hidden`
  attribute.
- **Custom controls missing:** check that `script.js` loaded without errors and
  that required player IDs remain present. Native controls are the expected
  fallback when JavaScript is disabled.
- **Broken links or assets:** verify filename case and relative paths; GitHub
  Pages paths are case-sensitive.
- **Routine review:** check résumé accuracy, dates, links, accessibility, media
  sizes, media permissions, and pinned GitHub Actions versions periodically.
- **Rollback:** revert the faulty change through a reviewed pull request and
  redeploy. Do not force-push shared `main` history as a rollback mechanism.
