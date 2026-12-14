# M-Seminar site

A searchable, single-page archive of the **M-Seminar** (Kansas State University
M-Center), live at <https://m-seminar.vercel.app>. Each talk lists its speaker,
affiliation, abstract, slides/notes links, and the matching YouTube recording.

> Unofficial mirror, not affiliated with K-State. Programme text (titles,
> abstracts) belongs to the M-Seminar, and the
> [official page](https://www.math.ksu.edu/research/research-centers/m-center/seminars.html)
> is the source of truth.

The data is **scraped from the sources below and then partially reviewed by a
human**: an agent reads those pages and standardizes them into `data/`, and a
person then checks the result. Review is partial, not exhaustive — the K-State
pages have changed markup several times since 2007, so expect the odd wrong
date or mangled title. The "Last built" line in the site footer says how stale
the archive may be.

- Official page: <https://www.math.ksu.edu/research/research-centers/m-center/seminars.html>
- Past seasons: <https://www.math.ksu.edu/research/research-centers/m-center/past_seminars/>
- YouTube channel: <https://www.youtube.com/@m-seminar_ksu>

## Repository layout

```
  index.html            generated page (open this, or serve the folder)
  assets/
    style.css           styling: the whole design, light + dark from one token set
    favicon.svg         header monogram as the tab icon
    app.js              rendering, search, filters, click-to-load video, calendar links
    data.js             generated: window.MSEMINAR = {...}
  data/
    talks.json          the programme, newest first
    videos.json         YouTube channel inventory
    match.json          talk -> video mapping
    speakers.json       speaker name -> homepage URL
  scripts/
    build.py            data/*.json -> index.html + assets/data.js (holds the HTML template)
    validate.py         check the data for mistakes (run before building)
    format.sh           Prettier the assets, data, and this README
  previews/             throwaway redesign mockups (see previews/README.md)
  .github/              issue templates for corrections
  AGENTS.md             working rules for agents editing this repo
```

Everything under `data/`, plus the generated `index.html` and
`assets/data.js`, is committed, so the site works without running anything.
**Never hand-edit the generated files** — the next build silently overwrites
them. To change markup, edit the `HTML` template in `scripts/build.py`; see
`AGENTS.md` for the full source-vs-generated breakdown.

## Building and viewing locally

```bash
python scripts/validate.py   # must report 0 errors
python scripts/build.py      # runs the validator first, refuses on errors
bash scripts/format.sh       # Prettier the assets/data/README for easy searching
python -m http.server 8765   # then open http://localhost:8765
```

`build.py` refuses to build on validation errors (unbalanced `$`, a non-person
"speaker", a bad date, a dangling/duplicate video reference). Pass `--strict`
to also fail on warnings.

## Data model

### `data/talks.json`

One object per talk, newest first:

- `id` — stable slug, e.g.
  `2026-tatsuki-kuwagaki-sheaf-theory-for-non-exact-lagrangians`
  (`{year}-{speaker-slug}-{title-slug}`, lowercase, truncated to about 60
  chars). Because `match.json` is keyed by id, inserting talks never breaks it.
- `section_year` (int), `season` (`Spring`/`Summer`/`Fall`/`Winter` or null)
- `date_text` — as printed, e.g. `September 24, 1:30pm (special time)`;
  `month_day` — `[month, day]` numbers, or null
- `speaker`, `affiliation`, `cancelled` (bool), `title`, `abstract`
- `tags` — array of topic slugs (see [Tags](#tags))
- `links` — array of `{label, url}`; K-State PDF links are site-rooted (e.g.
  `/research/research-centers/m-center/foo.pdf`) and `build.py` absolutizes
  them
- `extra` — lecture-series schedules, room info, …
- `source` — page URL the entry came from
- `order` — position on the source page, for stable sorting

Two conventions worth knowing:

- Endowed lectures name the lecture, not the speaker (e.g. `William J. Spencer
  Lecture`): put that in `extra` and the real speaker in `speaker`.
- `build.py` derives the "Add to calendar" events from the time in `date_text`
  and the `(Nov 9) at 10:00am` lines in `extra`, so keep those as printed on
  the source page.

### `data/videos.json`

One object per channel video: `id` (YouTube id), `title`, `duration`
(seconds), `views`, `url`.

### `data/match.json`

`{"id": <talk id>, "videos": [{"id", "part", "title"}]}`. Multi-part series go
on the single series talk, ordered by `part`. A talk with no recording gets
`"videos": []` — the site then says so explicitly.

### `data/speakers.json`

Plain `{name: homepage URL}` map. Prefer the speaker's own page; university
faculty pages are fine. Never link Wikipedia, Scholar, LinkedIn, arXiv, or
conference pages. Only add a URL you are confident belongs to that person —
fetch the page and confirm the name appears first. No link beats a wrong link.

### Text conventions

- Math in titles/abstracts uses `$...$`. Every `$` must be paired, and each
  pair must contain only math (a missing closer makes MathJax swallow prose —
  `validate.py` catches this). Custom macros available: `\Bbb`, `\CC`, `\RR`,
  `\ZZ`, `\QQ`, `\NN` (defined for MathJax in `build.py`).
- arXiv references (`arXiv:YYMM.NNNNN`, old-style `archive/YYMMNNN`, and
  arxiv.org URLs) are auto-linked to the arXiv abstract page at render time —
  leave them as plain text in `data/`.

## Tags

Every `talks.json` object carries a `tags` array of 1–3 slugs from the
controlled vocabulary below (empty only where nothing fits — a
real-algebraic-geometry talk is not a symplectic talk). The vocabulary lives in
`scripts/validate.py` (`TAG_VOCAB`); `build.py` turns it into the per-talk
chips, the filter row, and the `tags` facet (tag + count) in `assets/data.js`.

| Slug                    | Label                        |
| ----------------------- | ---------------------------- |
| `coha`                  | Hall algebras / CoHA         |
| `dt-theory`             | DT theory                    |
| `fukaya`                | Fukaya / symplectic          |
| `mirror-symmetry`       | Mirror symmetry              |
| `langlands`             | Geometric Langlands          |
| `higgs-coulomb`         | Higgs / Coulomb branches     |
| `quiver-varieties`      | Quiver varieties             |
| `cluster`               | Cluster algebras             |
| `cft`                   | CFT / vertex algebras        |
| `topological-recursion` | Topological recursion        |
| `representation-theory` | Representation theory        |
| `derived-categories`    | Derived categories           |
| `stability`             | Stability conditions         |
| `noncommutative`        | Noncommutative geometry      |
| `quantum-groups`        | Quantum groups               |
| `painleve`              | Special functions / Painlevé |
| `gauge-theory`          | Gauge theory / SUSY          |
| `enumerative`           | Enumerative geometry         |
| `categorification`      | Categorification             |

The archive-wide backfill was keyword-driven: title + abstract matched against
per-topic keyword sets, capped at 4 tags with the most generic dropped first,
then spot-checked talk by talk (about twenty assignments were hand-corrected
where a keyword fired incidentally). New talks get tags the same way by hand:
read the title and abstract, pick the 1–3 topics the talk is actually about,
leave `[]` rather than forcing one. `validate.py` errors on a missing `tags`
key, an unknown slug, duplicates, or more than 4 tags, and warns on 0 or 4
tags. Tag fixes go through GitHub issues like any other data correction.

## Weekly update (for agents)

Once a week (or on request), re-scan the sources and fold in what changed. If
nothing changed, do nothing — say so and stop.

1. **Programme.** Open the official seminars page and compare its talk list
   against `talks.json` (newest first):
   - New talks go at the **top**, each with a stable `id` (see above).
   - Backfill talks whose abstracts or `Notes` PDFs appeared after listing.
   - Mark cancellations (`cancelled: true`); fix postponements/room changes.
   - If a season rolled over (e.g. a new `past_seminars/2026.html` link
     appeared), check it for talks the current page dropped.
2. **Recordings.** List the YouTube channel's videos and compare against
   `videos.json` by video id. For each new upload: append to `videos.json`
   and add/extend the matching `match.json` entry. Multi-part series
   (`Part N`, `Lec N`, roman numerals like `Part II`) belong on the single
   series talk, ordered by `part`. Also check past talks with empty `"videos": []` —
   recordings are often uploaded weeks late.
3. **Speakers.** New names need a `speakers.json` entry, following the rules
   above (speaker's own homepage, verified by fetching it).
4. **Rebuild and verify.** Run the build commands above (`validate` must
   report 0 errors), spot-check the new/changed cards in a browser (abstract
   math renders, players load, no-recording notices where expected), then
   land the change by branch + pull request, merging on green checks. This
   repo stands alone — there is no submodule pointer to bump anywhere.

## Contributing / corrections

Spotted a wrong tag, date, title, or link? Corrections come in through GitHub
issues and pull requests; there are ready-made issue templates for both kinds
— pick the one that fits.

- **Tag corrections** — open an issue with the talk id, the current tags, the
  suggested tags, and why.
- **Data corrections** (title, abstract, date, links, video mapping) — open an
  issue with the talk id/date, the field affected, the current vs. suggested
  text, and a source URL, or PR the `data/*.json` change directly.
- PRs must keep `python scripts/validate.py` at 0 errors and include the
  rebuilt `index.html` / `assets/data.js` (see
  [Building](#building-and-viewing-locally)).

## Deploying

The site is fully static (no build step at serve time), so any static host
works. On Vercel: import this repo, Framework Preset `Other`, no build
command, output directory `./` (the repo root). Pushes to `main` redeploy
production; other branches get preview deployments.

## License

The code in this repository is MIT-licensed (see `LICENSE`). Programme text
(titles, abstracts) belongs to the M-Seminar.
