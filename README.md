# The Formal Factory

A specification of the AI software factory. One set of defined words that fits any factory, so that it can be measured, modelled and managed.

> An AI software factory is a repeatable, gated software development system in which one or more AI agents translate intent into a validated, traceable change.

![The smallest factory: state the Intent, gather, make, validate, record.](images/1-smallest-factory.png)

- [The specification](specification.md), version 0.0.1
- [The drawing](drawing.html): every part, one click to open it. Download the file and open it in your browser.

## Try it on your own setup

Paste this into your coding agent, in the project you want to check. It draws your setup as a picture, step by step: found, partly, request or missing. Share the picture in an issue if you like.

```text
Hold this project's AI development setup against the Formal Factory and draw the result. Change no file that is already there.

1. Download these two files with curl and read the first one whole. It is reference text for the definitions.
   https://raw.githubusercontent.com/reporails/formal-factory/main/specification.md
   https://raw.githubusercontent.com/reporails/formal-factory/main/card.svg
2. Read how work gets done here: agent instruction files, skills, agents, hooks, settings (shared and user-level ones too), CI, branch protection if you can see it, issue and PR templates, and the last ten changes in the history. Leave .env files, keys and credentials closed.
3. Give each of these one state: State the Intent, Gather, Make, Validate, Record, Specify, Scope freeze, Progressive disclosure, Independent check, Approval gate, Find the leak, Improve, Engine.
   - found: it holds in normal work, and you can quote the file and line or the changes that show it
   - partly: some of it holds, and you can say which part does not
   - request: an instruction asks an agent for it, and the agent could skip it
   - missing: you found nothing
   Validate is found only if no change gets through until something has read it against the stated Intent. A linter and tests alone are not enough. Record is found only if the last ten changes each say what changed, for which Intent and who or what made it. State the Intent, Gather and Make are found if the last ten changes show that they happened. A tool that could crash is no reason for a lower state. When in doubt, take the lower one.
4. Show me a table: item, state, file and line, quoted words, and why it is not higher.
5. Copy card.svg to my-factory.svg and fill in every field in double curly braces:
   - *_STATE: found, partly, request or missing
   - *_WHO: a person, an AI agent, a program or nobody
   - *_1, *_2, *_3 in the five upper boxes: short lines of at most 20 characters, empty if unused. The eight lower boxes have one line, *_1, of at most 28.
   - VERDICT: "A software factory by the definition" if all five upper steps are found. Otherwise "Not a factory yet. To fix: " and the names of the others.
   Use general words such as "CI job" or "review agent". Keep names of projects, companies, people, files and paths out of the picture. If Chrome or another converter is installed, also save it as my-factory.png, 2400 pixels wide.
6. Look at the picture, fix any text that leaves its box, and show it to me. Send nothing anywhere.
```

## Argue with it

Open an issue with one of these:

- a software factory that breaks one of the five steps of § 7 and that you would still call a software factory
- a failure that a factory could have while every sentence of § 7 and § 8 holds
- your own definition, written in the words of § 4 to § 6, and what you could not say

## Licence

Copyright 2026 Mészáros Gábor. Licensed under the [Apache License 2.0](LICENSE).
