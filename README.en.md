# Template for source-backed knowledge packages

[Svenska](README.md) · **English**

A knowledge package collects facts about one well-defined subject. Each fact has an exact citation, a
date by which it must be checked against its source again, and a traceable review status. The package is
plain YAML and Markdown in a git repository. It is validated and built into a versioned JSON export that
an AI skill, an MCP server and a review web app can read.

This template belongs to [knowledge-kit](https://github.com/baraninja/knowledge-kit/blob/main/README.en.md),
which has the engine `kp`, the MCP server, the review web app and skills for Claude Code. The full
format is described in [FORMAT.md](FORMAT.md) (Swedish). This page is a short English guide. The
template version is in `TEMPLATE_VERSION`.

## The files

```text
knowledge-package.yaml      manifest: id, title, purpose, audience, scope, questions, language, fact types
sources.yaml                source register: stable ids, publisher, title, URL, when it was read, a hash of the text
facts/<id>.md               one fact per file: structured front matter, then the statement itself
notes/open-questions.yaml   what the package cannot answer yet
notes/conflicts.yaml        where sources disagree, what each says and how it was resolved
notes/watch.yaml            watch points: things published regularly that change facts (optional)
snapshots/<source-id>.txt   the text that was read in each source; kp verify-quotes checks every quote against it
reviews/                    human reviews, written by kp review import; never edited by hand
maintenance/                results, reports and log from /maintain-knowledge-package
dist/                       the export (kp build) and deliveries (kp package); not checked in
```

All ids, for facts, sources, questions, open questions and conflicts, share one namespace: lowercase
letters, digits and hyphens.

## The example: Swedish public holidays

`examples/allmanna-helgdagar/` is a small, complete package built on the Swedish Public Holidays Act
(1989:253). It has six facts, an open question, a fact with only partial support in the source,
questions linked to the facts that answer them, and a copy of the act's text that the quotes are checked
against. The content is in Swedish, as the package's `language: sv` says. Here is one fact, with the
comments translated:

```markdown
---
id: datum-paskdagen
type: date_rule                    # a key under fact_types in the manifest
title: Hur påskdagen bestäms        # "How Easter Sunday is set"
topics: [datum]
value: {holiday: påskdagen, rule: computed}     # checked against the fact type's value_schema
citations:
  - source: sfs-1989-253           # a source id in sources.yaml
    locator: {kind: provision, value: "2 §"}    # section 2 of the act
    quote: "söndagen närmast efter den fullmåne som infaller på eller närmast efter den 21 mars"
check:                             # what the agent or a person saw when comparing it with the source
  status: supported                # supported, partially_supported, unsupported, conflict, not_checked
  checked_on: 2026-12-06
  checked_by: agent
---
Påskdagen är söndagen närmast efter den fullmåne som infaller på eller närmast efter den 21 mars.
```

The statement says that Easter Sunday is the Sunday after the first full moon on or after 21 March. The
quote must appear word for word in `snapshots/sfs-1989-253.txt`. The source it cites, in `sources.yaml`:

```yaml
- id: sfs-1989-253
  publisher: Sveriges riksdag
  title: Lag (1989:253) om allmänna helgdagar
  url: https://www.riksdagen.se/sv/dokument-och-lagar/dokument/svensk-forfattningssamling/lag-1989253-om-allmanna-helgdagar_sfs-1989-253/
  kind: legislation
  content_hash: sha256:8608eb61…   # the hash of the text that was read
  accessed_on: 2026-12-06
  review_by: 2027-12-06            # check the facts against the source again by this date
```

Three things are kept apart:

- **Source check** (`check`): what an agent or a person saw when comparing the fact with its source.
  Anything short of `supported` must be explained in `check.note`.
- **Human review** (`reviews/`): an expert's Correct, Wrong or Unclear on one version of the fact. Only
  Correct on the current version makes a fact *reviewed and approved by a human*.
- **Dates:** `review_by` says when to check against the source again. A passed date means "check again",
  not that the fact has stopped being true. `valid_from` and `valid_to` say when a rule applies.

Try it:

```sh
kp build -C examples/allmanna-helgdagar && kp status -C examples/allmanna-helgdagar
kp verify-quotes -C examples/allmanna-helgdagar
kp search "midsommar" -C examples/allmanna-helgdagar
```

## Create your own package

Install `kp` once. After that everything works offline:

```sh
uv tool install "git+https://github.com/baraninja/knowledge-kit@v0.1.9#subdirectory=engine"
kp --version
```

For the MCP server and the Claude Code skills, follow the
[knowledge-kit quickstart](https://github.com/baraninja/knowledge-kit/blob/main/README.en.md#quickstart-from-sources-to-a-reviewed-package-a-skill-and-an-mcp-server)
instead.

Then pick one way:

- **With Claude Code:** `/create-knowledge-package <dir> ämne=… målgrupp=… avgränsning=… källor=…`
  (subject, audience, scope, sources). The skill copies the template, fills in the manifest and drafts
  the first facts from your sources.
- **With `kp`:** `kp new <dir> --id <id> --title "<title>" --language en`, then fill in `knowledge-package.yaml`. Set
  `language` to your content's language.
- **On GitHub:** click *Use this template*, clone the new repo and run `kp new .` in it. That replaces
  this README with the package's own and records the template version in the manifest. Delete
  `examples/`, `TEMPLATE_VERSION`, `PACKAGE_README.md` and `README.en.md`, and replace or delete
  `LICENSE` (see below).

Then, for each source:

```sh
kp snapshot <source-id>          # save the source's text, PDFs included
```

Write a fact in `facts/`, quote the saved text, and check your work:

```sh
kp validate                      # schema, unique ids, citations, dates, fact types, questions
kp verify-quotes                 # every quote against the saved text
kp build                         # writes dist/knowledge-export.json with an edition id
kp progress                      # which steps are done and what comes next
```

## Continuous validation

`.github/workflows/validate.yml` runs `kp validate`, `kp verify-quotes` and `kp build` on every push, and
the same for the examples if they are there. It works without any settings. To use another engine, for
example your own fork, set the repository variable `KP_ENGINE_SOURCE`.

## Licence

The template is licensed under [CC0 1.0](LICENSE): use it as you like, and choose your own licence for
your package. `kp new` therefore leaves the template's `LICENSE` behind. The licence of a package covers
what you write yourself. Quotes from sources keep their own terms, so keep them short and always cite
the source.
