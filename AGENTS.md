# AGENTS.md

Read this first. It is how agents and people work in this repo. It follows the wi11iamson operating plan (wi11iamson-brand/operating/), and the agent-ready check reads it.

## Purpose
Jordan's fork of the LegionIO Homebrew tap, kept to try formula changes before offering them back to LegionIO.

## Owner
jordan

## Agents that work here
- builder: formula changes on a branch of this fork.
- reviewer: reviews them before Jordan decides anything.

## Doors
Two-way doors (go ahead, then log it in DECISIONS.md or the pull request): drafts, branches, pull requests, evals, review comments, private previews.
One-way doors (prepare, then stop for Jordan's yes): send, spend, publish, delete, merge-main, contact-people, access-change, sign, client-data. Full list: wi11iamson-brand/operating/policy/doors.yaml.
This is someone else's project. Opening a pull request or issue on LegionIO's repo is a contact-people door. Never push to upstream. A push to `main` here runs `build-legion.yml`, which creates GitHub Releases, so merging is a publish door; running `build-bottles.yml` or the other build workflows by hand can delete and recreate releases and tags, so each run is a publish and delete door. The CLAUDE.md, CODEOWNERS and workflows here are upstream's: leave them as they are. Because of that, Claude Code doesn't load this file on its own here: read it first.

## Build and test
```
# See CONTRIBUTING.md for the tap's own steps, then:
brew test <formula>
brew audit --strict <formula>
```

## Evals
Not applicable for this fork: it carries LegionIO's formulas, not Jordan's code. Before offering a change upstream, run `brew test` and `brew audit` and note the result in the pull request.

## Data
Public formula code only.

## Brand
LegionIO's project; wi11iamson's brand rules don't apply here.

## Definition of done
- [ ] Work is on its own branch, one skill or change per branch
- [ ] Evals written and run; pass counts recorded, with and without the change where it applies
- [ ] Independent review by a different agent or person; High findings fixed
- [ ] brand-check passes for anything a wi11iamson customer will see
- [ ] Run cost logged; price never below run cost
- [ ] DECISIONS.md updated; Jordan's yes recorded for any one-way door
