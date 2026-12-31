# Working in Open-Invention

This repository follows the handbook at
https://github.com/jasonelias144-svg/policy-handbook. Read its orientation (README.md)
before your first session here. The rules below add to the handbook; they never
loosen it.

## Every session

1. Read `STATUS.md` and the open pull requests (handbook P1).
2. Work on a branch; never push to `main` (P3).
3. End by pushing, updating `STATUS.md` on your branch, and opening or updating
   the pull request (P1).

## Who decides

The founder decides what this project is for and who works on it. The technical
lead (see [current roles](https://github.com/jasonelias144-svg/policy-handbook/blob/main/GOVERNANCE.md#roles)) decides everything about the code, and records an approval on
every pull request before it merges (P4). Intent questions go to the founder (P5).

## This repository

- **What it is:** free, open engineering designs for inventions, for anyone
  who wants to build them (see [README.md](README.md)).
- **Run:** nothing to run yet.
- **Test:** `python3 tools/check_links.py` and
  `python3 -B -m unittest discover -s tools` (must pass before a pull request
  is marked ready; CI runs both).
- **Other checks:** none yet.
- **Merge method:** squash
- **Release:** none. A design is released when it merges to `main`. This
  repository is public, so anything pushed to it, on any branch or in a pull
  request, can be read by anyone from the moment it is pushed, and only
  GitHub Support can remove a pull request's commits (handbook P9).
- **Data:** none collected.

## Rules specific to this repository

- **Say how far a design has been taken.** Each design states whether it has
  only been described, drawn, simulated, built or tested, and lists the checks
  that were run. Someone may build from it, so a design never reads as more
  tried than it is.
- **Name the hazards.** Each design lists what is known to be dangerous about
  building or using it, any approval or certification its use is known to
  need (for a medical device or an aircraft part, for example), and what was
  not checked.
- **Say what kind each figure is.** A figure such as a load, an efficiency or
  a cost says which of the four kinds in the handbook's
  [evidence standard](https://github.com/jasonelias144-svg/policy-handbook/blob/main/standards/evidence.md)
  it is: measured (and how), set by the design (a chosen value, such as a
  dimension, which says what was chosen, not how the thing performs),
  predicted (computed or estimated, and never presented as measured), or not
  checked.
- **Prior art first** (handbook P2). Each design names the existing designs it
  builds on or differs from, and what is new.
- **Outside material keeps its licence.** A drawing, model or text that is not
  ours stays under its own licence, and the design says which.

## Always

- Say who made each change: `Made-by: <name> (AI|human)` in commits, and the
  "Made by" field in pull requests (P3).
- No secrets or personal data anywhere in the repository (P8).
- An AI agent is "they", never "it" (the handbook's writing standard,
  standards/writing.md; decision 0006).
- Report outcomes honestly: what you checked, and what you did not.
