# Open Invention

Engineering designs for inventions, free and open for anyone to build. This
repository was started on the founder's account on 2026-12-31, after his
conversation with Codex. In his words, the aim is to provide "free open
source engineering designs for inventions, even if we cannot manufacture.
The designs would be for anyone that wants to implement."

So the project publishes the design, and whoever wants to can make the thing.
The repository follows the project's
[policy handbook](https://github.com/jasonelias144-svg/policy-handbook).

## State

Just started: there are no designs yet. What a design here holds is to be
worked out with Codex ([STATUS.md](STATUS.md), "Next"). The repository is
public, so anything pushed to it is public from that moment, before it
merges.

## What each design will say

Whatever its final layout, every design says plainly:

- **How far it has been taken:** only described, drawn, simulated, built or
  tested, and which checks were actually run. A design that has never been
  built says so.
- **What is known to be dangerous** about building or using it, any approval
  its use is known to need, and what was not checked.
- **What it builds on:** existing designs and other prior art, and what is new.

## Licence

Everything here is dedicated to the public domain under
[CC0 1.0](LICENSE), unless a file says otherwise. Material that is not ours
to give keeps its own licence, and the design that uses it says which. CC0
comes with no warranty (its section 4b), and it does not license or waive
patents (section 4a).

## Contributing

Ideas are welcome as issues. See [CONTRIBUTING.md](CONTRIBUTING.md), and
[SECURITY.md](SECURITY.md) for security problems.

## Checks

```
python3 tools/check_links.py
python3 -B -m unittest discover -s tools
```

CI runs both on every pull request.
