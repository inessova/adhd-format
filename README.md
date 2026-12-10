# adhd-format

A Claude skill that shapes replies so they are easy to scan and keep, for anyone who wants it, with or without ADHD. It also helps write content for ADHD readers.

## What it does

- Puts the answer first, then a short explanation.
- Uses bold titles, short paragraphs, lists, a fixed set of icons and a concrete example for every explanation.
- Changes shape with the message: action, question, learning, discussion, documentation or casual.
- Adds a diagram or table when the content has 3 or more parts.

## How to start it

- By name: `/adhd-format`, `adhd format` or `adhd mode`. It stays on until `stop adhd mode`.
- When a message mentions ADHD and it is not on, Claude asks once whether to use it.
- `make this ADHD friendly` starts it for that one piece.

## Install

1. Put `SKILL.md` and the `references` folder in a folder named `adhd-format`, then zip that folder so the folder itself is at the top of the ZIP.
2. In Claude, go to Customize > Skills and upload the ZIP.

## What the research supports

See `references/research.md`. It does not use bionic reading or learning-style matching, because the studies found no benefit.

## Credit

Derived from the `i-have-adhd` plugin by Ayoub Ghriss (MIT License, see `LICENSE`).
