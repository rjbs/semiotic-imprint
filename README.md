# imprint

Imprint is what the Semiotic Systems sites have in common: their look, how
they are built, and how they are deployed.  Each site is a Zensical site in
its own project's repository, usually in `doc/web`, and keeps there only
what is its own: its name, address, and color, its nav, its pages, and the
`prepare` step that writes any generated pages, like an API reference.

What is here:

- `config/base.yml` holds the theme and Markdown settings every site shares,
  and `config/sectioned.yml` adds the tabs and section index pages of a site
  in sections, like a manual beside a booklet.  A site's `mkdocs.yml`
  inherits one of them.
- `css/imprint.css` holds the style rules every site shares.
- `bin/build-site` builds or serves a site, locally in Docker or in CI.
- `.github/workflows/site.yml` is the workflow that builds and deploys a
  site, called by the site's own workflow.
- `bin/github-rebuild` rebuilds the sites listed in `sites.txt` on GitHub.
- `bin/local-rebuild` builds the same sites from the checkouts beside this
  one, writing each to `build/NAME.tar`.
- `requirements.txt` gives the version of Zensical, for every site, in CI
  and in Docker.
- `STYLE.md` is how the sites are written.  Each site's project imports it
  into its CLAUDE.md, with a line reading `@../semiotic-imprint/STYLE.md`.

## What is shared, and what isn't

What is here is the same for every site.  Something that only some sites
want stays in those sites, rather than becoming an option here.

Zensical merges a site's config with the one it inherits, mapping by
mapping, but a list is replaced whole, without complaint.  So a site must
not give `theme.features`, `markdown_extensions`, or `extra_css`, or it
silently loses what is here.  The one list a site does give is
`theme.palette`, because that is where its color is.

## A site

A site sits beside imprint: on a workstation, its repository and this one,
`semiotic-imprint`, are checked out in the same directory, and the site
workflow checks them out the same way.  Its `mkdocs.yml` begins:

```yaml
INHERIT: ../../../semiotic-imprint/config/base.yml
```

and gives `site_name`, `site_description`, `site_url`, `theme.palette`, and
`nav`, and anything else of its own, like a logo.  The palette has three
entries, each giving the site's color: one for `(prefers-color-scheme)`,
with no scheme, which follows the reader's system and comes first so that
it is the default, then one each for light and dark.  The toggle cycles
through them, so a reader who picks light or dark can get back to following
the system.  Copy the palette from a site that has one.  Its `docs/extra.css`
holds its own style rules, and must exist even if it has none.  Its
`build.sh` is:

```sh
#!/bin/sh
exec "$(dirname "$0")/../../../semiotic-imprint/bin/build-site" "$(dirname "$0")" "$@"
```

Its project's CLAUDE.md imports `STYLE.md`, as above.  Claude Code asks,
once for each project, whether to allow an import from outside it; if that
is declined, the import is quietly ignored from then on.

Its `.gitignore` leaves out `docs/imprint.css`, which `build-site` copies
in, and `site/`.  Its workflow, `.github/workflows/pages.yml`, says when to
build, and calls `site.yml`, whose header says how.

## Changing imprint

The sites build from imprint's `main`, so a change here reaches each site
the next time it builds.  A change that could break one is made in one
sitting:

1. Try it on a site or two locally, with their `build.sh`, or on all of
   them with `bin/local-rebuild`.
2. Push it to `main`.
3. Run `bin/github-rebuild`, which rebuilds every site and waits for each.
4. If a site fails, fix it or revert the change before stopping.  A failed
   build doesn't touch the live site, but the next push to that site's
   repository will fail too, and whoever makes it won't know why.
