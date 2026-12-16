# How this manual is published

`docs/manual/` holds the manual once, and it is published twice:

| Where | What | How |
|:------|:-----|:----|
| The GitHub wiki | One page per file, `[[Page]]` links resolved by GitHub | `.github/workflows/docs.yml`, job `wiki` |
| A PDF | Every page concatenated in reading order | The same workflow, job `manual` |

The wiki is the browsable form and the PDF is the printable one, so a
correction is made once, in `docs/manual/`, and both follow. That is why the
pages are written to stand alone: each one opens on its subject, without
"as we saw in the previous chapter".

## Writing a page

A page is one Markdown file, named after its title, starting with a `# ` heading
that is the page's title and its chapter title in the PDF:

```markdown
# Cache and engine

Why WeasyPrint is pinned, and where the rendered images are kept.
```

Links between pages are `[[Page-name]]`, GitHub's wiki syntax. That is not
pandoc's, so the build rewrites them to ordinary links to the chapter; write
them as the file name, without `.md`:

```markdown
See [[Installation]] for the commands, or [[Usage|how to run it]].
```

A page added to `docs/manual/` is not part of the PDF until it is named in
`ORDER`, at the top of `docs/manual/build-manual.py`, which is also where the
reading order lives.

## Building the PDF locally

```sh
python3 docs/manual/build-manual.py                 # build the PDF
python3 docs/manual/build-manual.py --print-source  # show the Markdown
```

The pages are rendered with `docs/manual/manual.css`, which turns the YAML
title block into the cover and keeps the table of contents.
[[Report-documents]] explains the recipe; the stylesheet is its application.

The PDF is not committed: its cover carries the build date, so a rebuild would
always differ. It is produced locally by the command above, and attached to
every run of the `docs` workflow as the `md2pdf-manual` artifact.

Review the result before pushing: `pdftoppm -png` renders every page, and a
table's last column is what usually goes wrong. `pdftotext -bbox` gives the
right edge of every word, to compare with the page width.

## The wiki, and why it needs a token

A GitHub wiki is a git repository of its own, `<repo>.wiki.git`, and
`GITHUB_TOKEN` **cannot** write to it — no workflow can, whatever permissions
it declares. The `wiki` job therefore looks for a secret named `WIKI_TOKEN`
and skips itself, with a notice, when it is absent.

To enable it:

1. Create a fine-grained personal access token on the repository, with
   `Contents: read and write` — that permission covers the wiki repository.
2. Add it as a repository secret named `WIKI_TOKEN`.
   `gh secret set WIKI_TOKEN --repo rcoscali/md2pdf`
3. Run the `docs` workflow once; the wiki is then up to date.

**The wiki must exist first.** GitHub creates `<repo>.wiki.git` only once a
first page has been created through the web interface at
<https://github.com/rcoscali/md2pdf/wiki>. Until then the clone fails with
"Repository not found", whatever the token grants. Creating that page by hand,
once, is the only way.

## What the workflow checks

Two things a renderer gets wrong silently, and which are therefore asserted on
every run: the PDF must stay a full-length A4 document (a broken render still
produces a valid PDF, only a shorter one), and its text must contain no
`base64` — a data URI there means a fenced block was rendered instead of being
kept as code, which is
[issue #12](https://github.com/rcoscali/md2pdf/issues/12).

## What the workflow does not do

- **It does not delete a page.** A file removed from `docs/manual/` stays in the
  wiki: a missing page there is indistinguishable from one written directly in
  the wiki, and deleting a contributor's page on every sync is worse than
  leaving a stale one.
- **It does not publish the PDF.** It is uploaded as a build artifact of the
  run. Attaching it to a release would make it unavailable between releases,
  and the wiki is the version that stays current.
