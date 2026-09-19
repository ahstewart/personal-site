# Personal site

[Minimal Mistakes](https://mmistakes.github.io/minimal-mistakes/) (Jekyll),
set up for three things: projects, ideas, and a CV.

## Where things live

| What | Where | How to add one |
|---|---|---|
| A project | `_projects/*.md` | Copy `_projects/_TEMPLATE.md` to `_projects/my-thing.md` |
| An idea | `_data/ideas.yml` | Append 2–4 lines at the top |
| CV content | `_data/cv.yml` | Edit in place |
| CV PDF | `assets/cv.pdf` | Drop the file in; the button appears automatically |
| About text | `_pages/about.md` | Edit in place |
| A blog post | `_posts/YYYY-MM-DD-slug.md` | Optional; delete `_posts/` if you never blog |
| Nav bar | `_data/navigation.yml` | |
| Site title, author, links | `_config.yml` | |

## Adding an idea

Ideas render as a sortable, searchable, paginated table at `/ideas/` -- one row
each. The minimum is two lines:

```yaml
- title: "Bird feeder that identifies what lands on it"
  note: "Camera + species classifier."
```

Optional extras: `complexity` (a sortable column, using the Low -> Very High
scale), `tags` (each becomes a filter chip automatically), `status`
(`raw` | `brewing` | `next` | `promoted` | `dead`), `repo`, `site`, `added`.

When an idea becomes real, set `status: promoted`, add
`project: /projects/the-thing/`, and write the project file. Ideas marked
`dead` are hidden from the default view but stay in the file under the "Dead"
filter. Nothing is ever deleted.

## Adding a project

```yaml
---
title: "Desk Tide Clock"
excerpt: "One sentence for the project card."
date: 2026-08-02
status: active         # active | shipped | paused | archived
tags: [hardware, e-ink]
tech: [Python, Raspberry Pi]
repo: https://github.com/you/tide-clock
header:
  teaser: /assets/images/projects/tide-clock.png
---
```

`status` controls which section of `/projects/` it lands in. `active` projects
also appear on the homepage.

## Running it locally

Requires Ruby. Not currently installed on this machine — install
[RubyInstaller with the DevKit](https://rubyinstaller.org/) first, then:

```sh
bundle install
bundle exec jekyll serve --livereload
```

Site at <http://localhost:4000>.

## Deploying

Push to GitHub and enable Pages (Settings → Pages → Deploy from branch →
`master` / root). Then uncomment and set `url:` in `_config.yml` — some theme
features generate absolute URLs and need it.

For a user site (`you.github.io`), leave `baseurl` empty. For a project repo,
set `baseurl: "/repo-name"`.

## Ported from the old Pelican site

Content came from `C:/Users/ahste/Projects/website/ahstewart.github.io`:

- 4 project writeups (`content/projects/`) -> `_projects/`
- The ideas table (`content/pages/ideas.md`) -> `_data/ideas.yml`, keeping the
  Complexity / Human Value / Originality columns
- Bio (`content/pages/about.md`) -> `_pages/about.md`
- `content/att/resume_2-13-25.pdf` -> `assets/cv.pdf`, and its text parsed into
  `_data/cv.yml`

The old site's `plan.txt` to-do list, still outstanding:

- [ ] Figure out what kind of voice to use
- [ ] Finish the OASIS writeup (Results / Takeaways / Looking Forward are empty)
- [ ] Finish the Signal Snapshot writeup
- [ ] Finish the 4ear writeup
- [ ] Write the Sleeper writeup (`_projects/sleeper.md` is a stub)
- [ ] Jot down all ideas (only 5 carried over)
- [ ] Choose a theme skin (`minimal_mistakes_skin` in `_config.yml`)

## Still to check

- [ ] `assets/images/bio-photo.jpg` is still the theme's placeholder
- [ ] Project `status` values were inferred, not stated -- verify each one
- [ ] `_config.yml` -- set `url:` before deploying
- [ ] Phone number from the resume was deliberately left out of `_data/cv.yml`
- [ ] The bio says "ed tech company" and mentions homeschool teaching, which
      isn't on the resume -- reconcile the two if you want them consistent
