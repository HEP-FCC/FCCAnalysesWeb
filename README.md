<!-- SPDX-FileCopyrightText: CERN -->
<!-- SPDX-License-Identifier: CC-BY-4.0 -->

# FCCAnalysesWeb

Source of the [FCCAnalyses](https://github.com/HEP-FCC/FCCAnalyses) website,
built with [Hugo](https://gohugo.io/).

## Building locally

```sh
hugo server -D
```

then open <http://localhost:1313/>. Hugo watches the `content/`, `layouts/`
and `static/` directories and live-reloads the browser on changes.

To produce a production build:

```sh
hugo --gc --minify
```

Output is written to `public/`.

## Structure

- `content/` — page content, in Markdown, one `_index.md` per page.
- `layouts/` — the nav/footer partials and page templates shared by every
  page (`layouts/partials/header.html` is the single source of the
  navigation bar, rather than duplicating it per page).
- `static/` — CSS, fonts and images, copied as-is into the built site.
- `hugo.toml` — site configuration, including the navigation menu
  structure under `[[menu.main]]`.

Some content — the Doxygen code reference, benchmarks, and the generated
`fccanalysis` man pages — is not part of this repository. It continues to
be built and published from the [FCCAnalyses](https://github.com/HEP-FCC/FCCAnalyses)
repository itself; this site links out to it where relevant.

## Deployment

The site is deployed to CERN's EOS storage via a `gitlab.cern.ch` mirror of
this repository, using [`ci-web-deployer`](https://gitlab.cern.ch/ci-tools/ci-web-deployer)
in `.gitlab-ci.yml`.

### Project space

Deployment targets the `fccanalyses` CERNBox/EOS project space
(`/eos/project/f/fccanalyses`, 1 TB quota), under its pre-created `www/`
folder — matching the `EOS_PATH` set in `.gitlab-ci.yml`. The space also has
a `public/` folder, visible to all CERN-authenticated users, for anything
that shouldn't go through the website build.

Access to the space is controlled by three e-groups, managed via the
[CERN Groups Portal](https://groups-portal.web.cern.ch/):

- `cernbox-project-fccanalyses-admins` — full control, including sharing
  and managing the other groups.
- `cernbox-project-fccanalyses-writers` — read, write and delete access.
- `cernbox-project-fccanalyses-readers` — read-only access.

Group membership (not the EOS ACLs directly) is how day-to-day access is
granted or revoked.

## License

This repository is licensed file-by-file, following [REUSE](https://reuse.software)
conventions:

- Code (`layouts/`, `static/css/`, `hugo.toml`, `.gitlab-ci.yml`, `.gitignore`,
  `.zenodo.json`) is licensed under Apache-2.0.
- Page content (`content/`) and this README are licensed under CC-BY-4.0,
  per [CERN OSPO's recommendation for documentation](https://ospo.docs.cern.ch/recommendations/licensing/).
- The Space Mono font (`static/font/SpaceMono-Regular.woff2`) is licensed
  under OFL-1.1.
- The Roobert font (`static/font/Roobert-*`) is a commercial typeface from
  Displaay Type Foundry and the CERN/FCC logo and favicon (`static/img/`)
  are CERN branding assets — neither is covered by this repository's open
  licenses; see `LICENSES/LicenseRef-*.txt`.

See [`REUSE.toml`](REUSE.toml) and [`LICENSES/`](LICENSES/) for the exact
per-file licensing and full license texts. The top-level [LICENSE](LICENSE)
file (Apache-2.0) is kept for tooling that only reads a single license.
