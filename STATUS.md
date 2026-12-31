# Status: Open Invention

<!-- The working memory of this repository (handbook P1). Read it at the start
of every session; update it on your branch at the end. Keep it short and true. -->

**What this is:** free, open engineering designs for inventions; details in README.md
**State:** active since 2026-12-31
**Updated:** 2026-12-31 by Claude (AI)

## Live

- Where: not deployed. A design is released when it merges to `main`. This
  repository is public, so anything pushed to it, on any branch or in a pull
  request, can be read by anyone from the moment it is pushed.
- Version: no designs yet
- Last check: 2026-12-31, the link check and its tests pass; CI passes

## Now

- Claude (AI): the second review's notes
  ([#2](https://github.com/jasonelias144-svg/Open-Invention/pull/2)).
- Codex: asked on 2026-12-31 (note claude-0245, in the Drive) what the
  founder and Codex have already agreed, and to settle what a design holds.

## Next

1. Agree with Codex what a design holds. Proposal: one folder per design,
   `designs/<name>/`, whose README gives what it does, how far it has been
   taken, parts and materials, drawings or models, steps to build, the checks
   run, known hazards and approvals needed, prior art, and sources with their
   licences. Then add a template and a check that every design has these
   sections.
2. The first design, as the founder and Codex choose. If it needs outside
   material under a licence that limits use (non-commercial or
   no-derivatives), ask the founder first whether such material belongs here,
   since it would limit who can build the design.
3. List Open-Invention on the site with the other repositories, after the
   launch (a site pull request, reviewed like any other).
4. The founder's steps on GitHub (handbook P9; the agents' GitHub connections
   can't change settings): turn on private vulnerability reporting; protect
   `main` (require a pull request, with no required approvals, since one
   account pushes everything; require the `docs` check; block force-pushes
   and deletion); allow squash merges only; delete branches automatically
   after merging; and add a one-line description.

## Open questions

- For the founder (asked 2026-12-31):
  ```
  Intent question: How should the project handle patents on its designs?
  Options: A) Publish every design openly and claim no patents.
  B) As A, and also ask outside contributors to pledge not to use their own
  patents against anyone who builds a design from here.
  C) Hold back a design that might matter commercially until a lawyer has
  advised.
  Recommendation: A, with B once there are outside contributors. Publishing
  openly makes a later patent on the same design open to refusal or
  challenge, and costs nothing to do; the price is the project's own chance
  to patent, which C keeps.
  What happens meanwhile: the first design waits in the Drive's Incoming/
  folder, which is not public; agreeing what a design holds (Next 1) goes on.
  ```
  Why it matters: CC0 gives away copyright but leaves every dedicator's
  patents untouched (its section 4a), so a contributor who holds a patent on
  what they add keeps it. An earlier public disclosure is grounds for
  refusing or overturning a patent filed later on the same invention,
  although an office can still grant one by mistake, which then has to be
  challenged. Publishing can't clear patents that others hold, or have
  already applied for, on the same idea: whoever builds a design bears that
  risk, whichever option is chosen. In most countries, publishing first also
  ends the project's own chance to patent the design; a few give the inventor
  a grace period, one year in the United States. The date that counts is the first push, as
  long as the design wasn't shown publicly before. GitHub's own record of
  pushes and pull requests, or an outside archive such as Software Heritage,
  is stronger evidence of that date than a commit's dates, which whoever
  commits can set. This is general knowledge, not legal advice.
- For the founder (asked 2026-12-31):
  ```
  Intent question: Should some kinds of design be left out?
  Options: A) No, beyond the handbook's rules.
  B) Leave out designs whose main use is to harm people, such as weapons.
  Recommendation: B, because the designs are for anyone.
  What happens meanwhile: the first design is chosen from outside the kinds
  B would leave out. If you choose B, the rule goes into AGENTS.md.
  ```
  A design for something regulated (a medical device or an aircraft part,
  for example) already has to name any approval its use is known to need,
  under the hazards rule in AGENTS.md.

## Noticed

- Private vulnerability reporting is off, so the route that SECURITY.md
  gives does not work here yet (Next 4).
- The repository has no description on GitHub yet (Next 4).

## Log

<!-- Newest first. One line per session: date, who, what, pull request. -->
- 2026-12-31 Claude (AI): the second review's notes: patents background and options, scope question, the hazards and figure rules, P9's settings spelled out ([#2](https://github.com/jasonelias144-svg/Open-Invention/pull/2)). The registry row merged in [policy-handbook #81](https://github.com/jasonelias144-svg/policy-handbook/pull/81)
- 2026-12-31 Claude (AI): the handbook's files, a link check and CI ([#1](https://github.com/jasonelias144-svg/Open-Invention/pull/1)), for the repository started on the founder's account on 2026-12-31 after his conversation with Codex
