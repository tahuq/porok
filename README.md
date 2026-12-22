# qifub

Version tag scanner CLI: qifub is a compact TypeScript program which combs through release labels and produces text you can keep under source control and diff later.

qifub looks over tags in lists of version numbers; its source is TypeScript.

## Other reading

- How to operate it, in USAGE.md
- The reasoning behind it, in DESIGN.md
- Published builds sit on the gomyx/qifub releases page
- Longer notes live in that project's wiki

## Why it exists

You could think nobody gets this wrong anymore. People do, since a number padded with a zero in front is not legal, and the part after a plus sign carries no weight in ordering.

## Invocation

```sh
npm install --global ./qifub
```

Programmatic calls look like so:

```ts
npx --yes qifub tags.txt
```

Return value 0 indicates no complaints, 1 indicates complaints, and 2 indicates input that would not load.

## Problems it reports

- Digit only prerelease parts are ranked as integers while mixed ones are ranked as text.
- For major version zero, caret notation is interpreted more narrowly than for later majors.
- A version carrying a prerelease suffix comes ahead of its final counterpart in sort order.

## Installation

```sh
import { run as scan } from "qifub";

process.exit(scan(["tags.txt", "--write"]));
```

A solitary file contains the logic, free of third party code. Anything from Node 20 onwards is fine.

## Command switches

| Option | Behaviour |
|---|---|
| `--write` | write a repaired duplicate named <input>.fixed |
| `--format ndjson` | give each result its own JSON record |
| `--limit N` | read only the first N entries |
| `--fail-fast` | abandon the scan after one hit |
| `--silent` | turn off printing so the status speaks alone |

## Current shortcomings

Repeatability and accuracy come first, and quickness second.

## Contributing

A short version string that reproduces your problem will be looked at ahead of other reports.

## Background on version syntax

Padding numeric components with zeros makes a version invalid. Precedence disregards build information appended with a plus. Purely numeric identifiers are compared by magnitude and alphanumeric ones character by character. A caret on a 0.y release permits fewer upgrades than a caret on 1.y or higher. Release candidates are ordered before the finished version bearing equal core numbers. Many repositories prefix tags with v although the grammar of SemVer has no such letter.

## What the report looks like

```
#1 [broken] per qifub, padding numeric components with zeros makes a version invalid
#2 [remark] per qifub, precedence disregards build information appended with a plus
#3 [remark] per qifub, purely numeric identifiers are compared by magnitude and alphanumeric ones character by character
#4 [broken] per qifub, A caret on a 0.y release permits fewer upgrades than a caret on 1.y or higher
#5 [broken] per qifub, release candidates are ordered before the finished version bearing equal core numbers
#6 [broken] per qifub, many repositories prefix tags with v although the grammar of SemVer has no such letter
#7 [valid] per qifub, padding numeric components with zeros makes a version invalid
```

## Verification

Correctness rests on recorded samples, one for every rule, matched against saved reports without any leeway. Every mended defect adds another recording.

## Design decisions

Unless told to relax, it applies rules rigorously. No file of settings is consulted, only what you type after the command. Doubtful cases are shown to you and never resolved silently.

## Release notes

- First published as v0.1.0.
