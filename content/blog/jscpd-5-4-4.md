---
title: What's new in jscpd 5.4.4
description: A baseline that survives edits around a clone, --new-only for pull request checks, pieces of JavaScript and TypeScript that don't parse, a warning for files over --max-size, and getJscpdReport() for Node.js. With commands and real output.
date: 2026-12-17
publishedAt: 2026-12-17T12:00:00Z
authors:
  - kucherenko
tags:
  - release
navigation: false
seo:
  title: What's new in jscpd 5.4.4
  description: "jscpd 5.4.4 explained with examples: baseline file version 2 with token fingerprints, --new-only, --min-lines that keeps clones of exactly N lines, JS and TS fragments tokenized by the oxc lexer, skipped-file warnings and getJscpdReport()."
---

Most of 5.4.4 is about the baseline: the file that lets a large project with old duplication fail CI only on new clones. People who run it on real repositories sent issues with exact steps, and three of the fixes came as pull requests from them. The release also finds copies of code cut from the middle of a function, says when it skips a big file, and gives Node.js scripts the parsed report.

After the upgrade, run `--update-baseline` once on the main branch. The [upgrade section](#upgrading-a-baseline-file) says why.

## A baseline that keeps old clones old

A baseline file stores a fingerprint of every clone you have accepted. Until now the fingerprint was a hash of the whole lines of both copies. Change the code before a clone on its first line, add a comment inside it, or re-indent both copies, and the clone became new and `--fail-on-new-clones` failed the build. Now the fingerprint is a hash of the code tokens of the clone only, without whitespace and comments.

Here are two files with the same loop, `invoice.ts` and `quote.ts`. Record them:

```bash
jscpd src --min-tokens 30 --baseline .jscpd-baseline.json --update-baseline
# Baseline .jscpd-baseline.json updated: 1 fingerprints added, 0 removed (1 total)
```

Then change the import on line 1 of `invoice.ts`, which is outside the clone, and check again:

```bash
jscpd src --min-tokens 30 --baseline .jscpd-baseline.json --fail-on-new-clones
# Duplications detection: Found 1 exact clones with 9(40.91%) duplicated lines in 2 (1 formats) files.
echo $?
# 0
```

[@a2499123744-del](https://github.com/a2499123744-del) wrote the new fingerprint ([#1358](https://github.com/kucherenko/jscpd/issues/1358), [#1387](https://github.com/kucherenko/jscpd/pull/1387)). It works for `--baseline`, `--baseline-from-ref` and `--changed`. The SARIF and Code Climate fingerprints did not change, so GitHub code scanning keeps your alerts as they are.

## Only the new clones with `--new-only`

With a baseline, the reports listed every clone and marked the new ones, so a script or an agent read the JSON to find what a pull request added. `--new-only` (config key `newOnly`) leaves the known clones out of every report. The `ai` report also marks a new clone with `[new]` now:

```bash
jscpd src --min-tokens 30 --baseline .jscpd-baseline.json --fail-on-new-clones --reporters ai
# Clones:
# coupon.ts:1-8 ~ discount.ts:1-8 [new]
# invoice.ts:3-11 ~ quote.ts:3-11
# ---
# 2 clones (1 new) · 44.7% duplication
# ERROR: jscpd found 1 new clones not in the baseline (allowed: 0)

jscpd src --min-tokens 30 --baseline .jscpd-baseline.json --fail-on-new-clones --new-only --reporters ai
# Clones:
# coupon.ts:1-8 ~ discount.ts:1-8 [new]
# ---
# 1 clones (1 new) · 44.7% duplication
# ERROR: jscpd found 1 new clones not in the baseline (allowed: 0)
```

The totals, `--threshold` and the exit code still count every clone, so a check that passed before still passes. The `markdown` report got a `New clones` line ([#1359](https://github.com/kucherenko/jscpd/issues/1359), [#1392](https://github.com/kucherenko/jscpd/pull/1392)).

How to put the baseline options together in a large project, from the first run to a pull request check and a check before a commit with `--changed`, is now a guide of its own: [Baseline step by step](/guides/baseline-workflow).

## Clones of exactly `--min-lines` lines

Since 5.3.2 a clone from line 1 to line 5 is reported as 5 lines, but `--min-lines` still counted it as 4. So a clone had to be one line longer than you asked for:

```python
def a_label(user):
    first = user.first_name.strip().title()
    last = user.last_name.strip().upper()
    email = user.email.lower().replace(" ", "")
    return f"{last}, {first} <{email}>"
```

With the same function in `b.py`, 5.4.3 finds nothing and 5.4.4 finds the clone:

```bash
jscpd src --min-tokens 20 --min-lines 5 --reporters ai
# 5.4.3:  0 clones · 0.0% duplication
# 5.4.4:  a.py:1-5 ~ b.py:1-5
#         1 clones · 50.0% duplication
```

For a baseline this was more than a missed clone. [@AlinJiang](https://github.com/AlinJiang) showed how an edit that cut an old clone to exactly 5 lines dropped it from the report, and a third copy of the same code then took its fingerprint and passed `--fail-on-new-clones` ([#1339](https://github.com/kucherenko/jscpd/issues/1339)). [@jmichelsen](https://github.com/jmichelsen) fixed the count for the token search and `--similarity`, and `--semantic` counts the same way now ([#1356](https://github.com/kucherenko/jscpd/issues/1356), [#1375](https://github.com/kucherenko/jscpd/pull/1375)).

## Upgrading a baseline file

Baseline files have `"version": 2` now. 5.4.4 still reads a file written by 5.4.3 with the old hash, so the clones you accepted stay accepted, and it tells you what to do:

```bash
jscpd src --min-tokens 30 --baseline .jscpd-baseline.json --fail-on-new-clones
# Baseline .jscpd-baseline.json has the fingerprints of jscpd 5.4.3 and older, rewrite it with --update-baseline once, then edits of whitespace, comments and code next to a clone keep it known
```

Run `--update-baseline` once on the main branch and commit the file. On a feature branch the rewrite would also accept the clones that branch adds. Two things to know first:

- jscpd 5.4.3 and older can't read a version 2 file, so update jscpd everywhere the file is used: CI, pre-commit hooks and your team's machines.
- With the `--min-lines` fix, the default `--min-lines 5` can find 5-line clones that older versions skipped. A baseline written before the upgrade shows them as new, so `--fail-on-new-clones` can fail until you rewrite the file, and `--update-baseline` records them.

## Code copied from the middle of a function

[@craftogrammer](https://github.com/craftogrammer) runs jscpd after an AI agent edits code, and the agent copies a piece of a function, not the whole function. jscpd tokenizes JavaScript and TypeScript with the oxc parser. A piece like that doesn't parse, so the file went to a simpler tokenizer whose tokens never match the parsed files, and the copy was not found ([#1393](https://github.com/kucherenko/jscpd/issues/1393)).

Here is `draft.ts`, lines 6 to 16 of `orders.ts`. It starts inside `validateOrder()` and ends inside `summarize()`:

```ts
  if (order.items.length === 0) {
    errors.push("an order needs at least one item");
  }
  return errors;
}

export function summarize(order: Order): Summary {
  const lines = order.items.filter((item) => item.qty > 0);
  const subtotal = lines.reduce((sum, item) => sum + item.price * item.qty, 0);
  const shipping = subtotal >= 50 ? 0 : 4.99;
  const label = `${lines.length} items, ${subtotal.toFixed(2)} + ${shipping}`;
```

```bash
jscpd src --min-tokens 30 --reporters ai
# 5.4.3:  0 clones · 0.0% duplication
# 5.4.4:  draft.ts:1-11 ~ orders.ts:6-16
#         1 clones · 37.9% duplication
```

Now a file the parser gives up on is read by the oxc lexer alone, so its tokens are the same as in a parsed file. On 225 pieces of 20 lines cut from six real TypeScript files, jscpd 5.4.1 found 9 copies and 5.4.4 finds 214. Two limits stay: TypeScript types are not stripped in such a file, and the lexer reads a regular expression as division, so the code right next to one may not match. If your repository has JS or TS files that don't parse, expect more clones after the upgrade ([#1394](https://github.com/kucherenko/jscpd/pull/1394)).

## A warning for skipped files

jscpd skips files over `--max-size`, 1 MB by default, and files with more lines than `--max-lines`. It never said so. Two copies of a 1.2 MB bundle gave a report without them, and nothing in the output hinted why. Now there is a line on stderr:

```bash
jscpd . --min-tokens 30
# Duplications detection: Found 1 exact clones with 9(40.91%) duplicated lines in 2 (1 formats) files.
# Warning: jscpd skipped 2 files larger than --max-size 1mb: dist/app.js, dist/app.legacy.js
```

The warning names up to five files and counts the rest. The scan and the exit code are the same as before. If the files are generated, add them to `--ignore` and the line goes away. [@jayspyroyale](https://github.com/jayspyroyale) also fixed the docs that said `--max-size` has no limit and `--max-lines` limits the size of a clone: it skips whole files ([#1351](https://github.com/kucherenko/jscpd/issues/1351), [#1388](https://github.com/kucherenko/jscpd/pull/1388)).

## The JSON report in Node.js

5.4.3 added `runJscpd()` to the npm package. To read the report, a script still passed `--reporters json --output <dir>`, found the file, parsed it, told a failed gate from a failed run and removed the folder. `getJscpdReport()` does that and returns the parsed report:

```js
import { getJscpdReport } from "jscpd";

const { statistics, duplicates } = getJscpdReport(["src", "--min-tokens", "30"]);
console.log(`${statistics.total.clones} clones, ${statistics.total.percentage.toFixed(1)}% duplicated`);
for (const { firstFile, secondFile } of duplicates) {
  console.log(`${firstFile.name}:${firstFile.start} = ${secondFile.name}:${secondFile.start}`);
}
```

```bash
node report.mjs
# 2 clones, 44.7% duplicated
# coupon.ts:1 = discount.ts:1
# invoice.ts:3 = quote.ts:3
```

It returns the report when `--threshold` or another gate fails the run too. Flags that write no JSON report, such as `--output` or `--dead-code`, throw an `Error` with `code === "JSCPD_UNSUPPORTED_ARG"`. [@abrahamguo](https://github.com/abrahamguo) wrote it ([#1288](https://github.com/kucherenko/jscpd/pull/1288), [#1292](https://github.com/kucherenko/jscpd/pull/1292)).

## Other fixes

- `pip install jscpd` works on glibc older than 2.34 (Debian 11, Ubuntu 20.04, RHEL 8), where pip found no wheel before. On NixOS, `npm install jscpd --libc=musl` installs the static build, and the `jscpd` command runs it ([#1362](https://github.com/kucherenko/jscpd/issues/1362), [#1374](https://github.com/kucherenko/jscpd/pull/1374)).
- A [SARIF report](/reference/reporters/sarif) of `jscpd ./src` names files from the working directory, `src/a.ts`, so GitHub code scanning finds them. In a monorepo package, `--git-root` starts the paths at the repository root. By [@OnurrUgur](https://github.com/OnurrUgur) ([#1353](https://github.com/kucherenko/jscpd/issues/1353), [#1371](https://github.com/kucherenko/jscpd/pull/1371)).
- `NO_COLOR` and output to a file or a pipe turn the colors off, as in 4.x, and `FORCE_COLOR` turns them on. A GitHub Actions log is not a terminal, so the console output there is plain now; set `FORCE_COLOR=1` to keep the colors. By [@jmichelsen](https://github.com/jmichelsen) ([#1352](https://github.com/kucherenko/jscpd/issues/1352), [#1372](https://github.com/kucherenko/jscpd/pull/1372)).
- `jscpd --baseline .jscpd-baseline.json --fail-on-new-clones .` from the docs works: the path after the flag is no longer read as its number. By [@OnurrUgur](https://github.com/OnurrUgur) ([#1350](https://github.com/kucherenko/jscpd/issues/1350), [#1369](https://github.com/kucherenko/jscpd/pull/1369)).
- `--similarity` reports the same pairs on every run and with any `--workers`, so a baseline over it doesn't fail on an unchanged tree. Reported by [@Armontex](https://github.com/Armontex), fixed by [@hackandtoss](https://github.com/hackandtoss) ([#1302](https://github.com/kucherenko/jscpd/issues/1302), [#1389](https://github.com/kucherenko/jscpd/pull/1389)).
- `--workers 0` means "pick the count" in `--history` and `--dashboard` too, and [`docs/monorepos.md`](https://github.com/kucherenko/jscpd/blob/master/docs/monorepos.md#large-monorepos-and-memory-limits) explains how jscpd picks the number of threads in a container. By [@hackandtoss](https://github.com/hackandtoss) ([#1363](https://github.com/kucherenko/jscpd/issues/1363), [#1390](https://github.com/kucherenko/jscpd/pull/1390)).
- A `.jscpd.json` with a typo such as a trailing comma no longer drops its threshold and ignores without a word. jscpd warns and takes the next config file it finds, and stops with exit code 1 when none of them can be used ([#1355](https://github.com/kucherenko/jscpd/issues/1355), [#1370](https://github.com/kucherenko/jscpd/pull/1370)).
- A jj workspace is a repository for jscpd: `.jj` is skipped like `.git` ([#1275](https://github.com/kucherenko/jscpd/issues/1275), [#1277](https://github.com/kucherenko/jscpd/pull/1277)).
- With two scan paths, `dir-a/b.ts` and `dir-b/b.ts` no longer both show as `b.ts`. Reported by [@holynewbie](https://github.com/holynewbie) ([#1324](https://github.com/kucherenko/jscpd/issues/1324), [#1325](https://github.com/kucherenko/jscpd/pull/1325)).
- 3,000 files named on the command line, as pre-commit hooks and lint-staged pass them, take about 0.3 s instead of 8 s. Reported by [@atlas-loadbudget](https://github.com/atlas-loadbudget) ([#1306](https://github.com/kucherenko/jscpd/issues/1306), [#1307](https://github.com/kucherenko/jscpd/pull/1307)).
- In style sheets a hex color is one literal, so a list of colors no longer matches itself under `--ignore-identifiers`.

The full list is in the [changelog](/project/changelog).

## Thank you

[@a2499123744-del](https://github.com/a2499123744-del), [@jmichelsen](https://github.com/jmichelsen), [@craftogrammer](https://github.com/craftogrammer), [@hackandtoss](https://github.com/hackandtoss), [@OnurrUgur](https://github.com/OnurrUgur), [@jayspyroyale](https://github.com/jayspyroyale), [@abrahamguo](https://github.com/abrahamguo), [@oth54477](https://github.com/oth54477) and [@stan270](https://github.com/stan270) sent the code. [@Armontex](https://github.com/Armontex), [@atlas-loadbudget](https://github.com/atlas-loadbudget), [@Emkej](https://github.com/Emkej), [@holynewbie](https://github.com/holynewbie) and [@AlinJiang](https://github.com/AlinJiang) sent reports with the steps to see the bug.

```bash
npm install -g jscpd@5.4.4
```
