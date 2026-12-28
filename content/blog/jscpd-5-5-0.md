---
title: What's new in jscpd 5.5.0
description: Half the memory for a scan, faster reports on big repositories, a security fix for scans of code you don't trust, --ignore that works with folder names and braces, and fixes in --ignore-identifiers and --dead-code. With commands and real output.
date: 2026-12-28
publishedAt: 2026-12-28T09:50:00Z
authors:
  - kucherenko
tags:
  - release
navigation: false
seo:
  title: What's new in jscpd 5.5.0
  description: "jscpd 5.5.0 explained with examples: a scan with half the memory, faster JSON, XML, SARIF and Code Climate reports, reports that are never written through a link at their path, --ignore with folders and braces, and more renamed clones in JavaScript and TypeScript."
---

jscpd 5.5.0 needs about half the memory of 5.4.4, and on big repositories much less than that. It also writes big reports faster and closes a security hole that matters if you scan code you did not write. Most of the other changes are fixes from people who use jscpd every day, and ten contributors sent the code and the docs.

## Half the memory

jscpd kept the text of every token of every file until the end of the run, though after a file is read only three numbers are used: its tokens, its lines and its complexity. Now it keeps the numbers and drops the tokens. [@md384](https://github.com/md384) found this and measured it on a TypeScript codebase of 78,000 files: the peak went from 10.7 GB to 4.9 GB with the same report ([#1305](https://github.com/kucherenko/jscpd/pull/1305)).

[@lkjsxc](https://github.com/lkjsxc) went further on the PostHog repository, 91 million tokens in 66,765 sources. Detection stored a table entry for every run of `--min-tokens` tokens, and most of them occur once, so they can't match anything. Now jscpd first finds the runs that repeat and stores only those ([#1407](https://github.com/kucherenko/jscpd/pull/1407)). The JSON report writes the clones one at a time instead of holding all of them ([#1409](https://github.com/kucherenko/jscpd/pull/1409)).

Together it looks like this on a GitHub runner with 16 GB and 4 workers:

| PostHog, peak memory | Before | After |
|---|---|---|
| Scan without a report | does not fit, the runner stops | 3.5 GB |
| Scan with a 244 MB JSON report | does not fit | 3.5 GB |

You don't need a repository of that size to see it. I ran the published versions over the `rust` and `fixtures` folders of jscpd itself: 211 MB with 5.4.4, 95 MB with 5.5.0.

## Faster reports

For every clone the JSON, XML, SARIF and Code Climate reports walked the file from its first line to find the fragment. In a file with many clones that adds up. Now they note once where the lines start. These are whole runs over PostHog with 80,026 clones, on the same kind of runner:

| Reporter | Before | After |
|---|---|---|
| `json` | 17.8 s | 16.3 s |
| `xml` | 33.1 s | 26.3 s |
| `sarif` | 35.6 s | 31.1 s |
| `codeclimate` | 25.8 s | 21.9 s |

The reports are the same, byte for byte apart from the dates. This one is from [@lkjsxc](https://github.com/lkjsxc) too ([#1412](https://github.com/kucherenko/jscpd/pull/1412)).

## A security fix: a report never goes through a link at its path

Update if you run jscpd on repositories you don't trust. A repository could commit `report/jscpd-report.csv` as a link to a file in `.git`. jscpd wrote the report through the link, and the next `git status` ran a command of the repository's author.

Now a report, a badge or a baseline goes to a new temporary file that is renamed into place. A link at that path is replaced and never followed. A config file can't set an `output` inside a `.git` folder either.

Adam Palmer ([@adam-palmer1](https://github.com/adam-palmer1), [CWA Security](https://cwasec.com)) reported it privately with a full reproduction ([GHSA-x7fq-hvcv-7m6q](https://github.com/kucherenko/jscpd/security/advisories/GHSA-x7fq-hvcv-7m6q)). If you are still on 4.x, install [4.3.1](https://github.com/kucherenko/jscpd/releases/tag/v4.3.1): it has the same fix and one more, for `reporters` and `store` in a config file that could load JavaScript from the scanned repository ([GHSA-5hqx-2736-gjcr](https://github.com/kucherenko/jscpd/security/advisories/GHSA-5hqx-2736-gjcr)).

## `--ignore` does what it says

Two common ways to write `--ignore` did nothing, without a word. A glob with braces was cut at the comma inside them:

```bash
jscpd src --min-tokens 30 --ignore '**/*.{test,spec}.ts' --reporters ai
# 5.4.4:  generated/api.ts:1-6 ~ range.spec.ts:1-6
#         generated/api.ts:1-6 ~ range.test.ts:1-6
#         generated/api.ts:1-6 ~ range.ts:1-6
#         3 clones · 60.0% duplication
# 5.5.0:  generated/api.ts:1-6 ~ range.ts:1-6
#         1 clones · 33.3% duplication
```

And the name of a folder, which worked in 4.x, left nothing out:

```bash
jscpd src --min-tokens 30 --ignore 'src/generated,**/*.test.ts,**/*.spec.ts' --reporters ai
# 5.4.4:  generated/api.ts:1-6 ~ range.ts:1-6
#         1 clones · 33.3% duplication
# 5.5.0:  0 clones · 0.0% duplication
```

A glob that is not valid prints a warning now. [@arturict](https://github.com/arturict) fixed both ([#1416](https://github.com/kucherenko/jscpd/pull/1416), [#1417](https://github.com/kucherenko/jscpd/pull/1417)). [@robin11030o](https://github.com/robin11030o) fixed the opposite case, where an absolute scan path made `--ignore` drop every file, for example in a checkout under `.worktrees/` ([#1354](https://github.com/kucherenko/jscpd/issues/1354), [#1384](https://github.com/kucherenko/jscpd/pull/1384)).

## More renamed clones in JavaScript and TypeScript

`--ignore-identifiers` finds copies where only the names differ. But a variable named `from`, `type`, `get` or `match` was kept as if it were a keyword, so it matched no other name. Here are two functions that differ only in names:

```ts [src/range.ts]
export function clampRange(points: number[], limits: Limits): Range {
  const [from, to] = limits.edges;
  const inside = points.filter((point) => point >= from && point <= to);
  const total = inside.reduce((sum, point) => sum + point, 0);
  return { from, to, mean: inside.length ? total / inside.length : from };
}
```

```ts [src/window.ts]
export function clampWindow(samples: number[], bounds: Limits): Range {
  const [first, last] = bounds.edges;
  const kept = samples.filter((sample) => sample >= first && sample <= last);
  const sum = kept.reduce((acc, sample) => acc + sample, 0);
  return { first, last, mean: kept.length ? sum / kept.length : first };
}
```

```bash
jscpd src/range.ts src/window.ts --min-tokens 30 --ignore-identifiers --reporters ai
# 5.4.4:  0 clones · 0.0% duplication
# 5.5.0:  range.ts:1-6 ~ window.ts:1-6 (renamed)
#         1 clones · 50.0% duplication
```

Such a word is still a keyword where it is one, as in `import a from 'b'`. By [@abrahamguo](https://github.com/abrahamguo) ([#1430](https://github.com/kucherenko/jscpd/pull/1430)). In Markdown the option no longer renames prose, so two paragraphs don't match just because they have the same number of words. By [@himanshujain112](https://github.com/himanshujain112) ([#1403](https://github.com/kucherenko/jscpd/issues/1403), [#1404](https://github.com/kucherenko/jscpd/pull/1404)).

## `--dead-code` over a subfolder

`jscpd --dead-code scripts` looked for configs only inside `scripts`. A script named in the `package.json` one folder up was reported as unused:

```bash
# package.json: "scripts": { "seed": "node scripts/seed.mjs" }
jscpd --dead-code scripts
# 5.4.4:  Unused files (2)
#          - old.mjs  certain 95%  1 lines
#          - seed.mjs  certain 95%  1 lines
# 5.5.0:  Unused files (1)
#          - old.mjs  certain 95%  1 lines
```

Now jscpd reads the manifests and configs up to the root of the repository. By [@Manoj7ar](https://github.com/Manoj7ar) ([#1361](https://github.com/kucherenko/jscpd/issues/1361), [#1386](https://github.com/kucherenko/jscpd/pull/1386), [#1425](https://github.com/kucherenko/jscpd/pull/1425)).

## Other fixes

- The [Code Climate report](/reference/reporters/codeclimate) of `jscpd src` names files from the working directory, `src/range.ts`, so GitLab finds them. `--git-root` starts the paths at the repository root. By [@arturict](https://github.com/arturict) ([#1406](https://github.com/kucherenko/jscpd/pull/1406)). The SARIF and Code Climate reports of `--dead-code` do the same ([#1410](https://github.com/kucherenko/jscpd/issues/1410), [#1411](https://github.com/kucherenko/jscpd/pull/1411)).
- A file name with a space, `#`, `?` or `%` is percent-encoded in the [SARIF report](/reference/reporters/sarif). By [@Kernel-Hunter](https://github.com/Kernel-Hunter) ([#1405](https://github.com/kucherenko/jscpd/pull/1405)).
- `--blame` names the author of every line. Before, a line could get the author of the commit above it. By [@arturict](https://github.com/arturict) ([#1427](https://github.com/kucherenko/jscpd/pull/1427)).
- The XML and Xcode reports count the lines of a clone like the console does. They were one line short. By [@arturict](https://github.com/arturict) and [@DaniilPak](https://github.com/DaniilPak) ([#1428](https://github.com/kucherenko/jscpd/pull/1428), [#1415](https://github.com/kucherenko/jscpd/pull/1415)).
- `newDuplicatedLines` in the JSON report was one line short for every new clone, the Markdown report had its total row twice, and the console showed too few lines for a `--similarity` clone. By [@robin11030o](https://github.com/robin11030o) ([#1357](https://github.com/kucherenko/jscpd/issues/1357), [#1385](https://github.com/kucherenko/jscpd/pull/1385)).
- `--similarity` and `--semantic` read C# 15 and the code in `#elif` and `#else` branches ([#1422](https://github.com/kucherenko/jscpd/pull/1422)).
- [`docs/monorepos.md`](https://github.com/kucherenko/jscpd/blob/master/docs/monorepos.md) has a recipe for Nx. By [@ds1s1s1](https://github.com/ds1s1s1) ([#1429](https://github.com/kucherenko/jscpd/pull/1429)).

The full list is in the [changelog](/project/changelog).

## Before you upgrade

There is nothing to migrate, but some numbers can change:

- An `--ignore` that did nothing before may leave files out now, so check the number of files after the upgrade.
- `--ignore-identifiers` can find more clones in JavaScript and TypeScript, and fewer in Markdown. If you use it with a [baseline](/guides/baseline), look at the new clones before you run `--update-baseline`.
- A script that compares `newDuplicatedLines` with a limit may need a new limit.
- Rust code that uses the crates: `RunResult.sources` and `compute_summary` work with `SourceStats` instead of `SourceFile`, and the crates are 0.2.0.

## Thank you

[@md384](https://github.com/md384), [@lkjsxc](https://github.com/lkjsxc), [@arturict](https://github.com/arturict), [@robin11030o](https://github.com/robin11030o), [@abrahamguo](https://github.com/abrahamguo), [@himanshujain112](https://github.com/himanshujain112), [@Manoj7ar](https://github.com/Manoj7ar), [@Kernel-Hunter](https://github.com/Kernel-Hunter), [@DaniilPak](https://github.com/DaniilPak) and [@ds1s1s1](https://github.com/ds1s1s1) sent the code and the docs. [@adam-palmer1](https://github.com/adam-palmer1) reported the security problems.

```bash
npm install -g jscpd@5.5.0
```
