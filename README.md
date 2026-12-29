# ProposalForge

An agent skill that turns a rough idea (notes, a voice note) into proposals that already carry preliminary evidence.

You should be able to walk in and say "I did this preliminary work and found X; help me take it further", and have
every word of that hold up to an expert.

```
/proposal-forge <your rough idea>
```

## How it works

1. **Argue.** A developer writes 2 to 5 proposals. A critic attacks them, a reviewer checks both sides against sources,
   and a defender repairs what is left. Up to 3 reviews. "Nothing survived" is a valid result.
2. **Plan, then do.** For each survivor, the plan is written before the results are looked at, and real public data comes first.
3. **Write up**, including what the work does not show.
4. **Verify.** New agents rerun the code, open every citation, and try to break the finding.

Every role is a new agent, so none judges its own work. A claim carries the URL the agent opened, or it is marked `unverified`.

## Install

Any agent that supports skills, through [skills](https://github.com/vercel-labs/skills):

```
npx skills add the-abraar/proposal-forge
```

By hand: copy `skills/proposal-forge/` to `~/.claude/skills/proposal-forge/`.

## Used by

[Idea Foundry](https://github.com/the-abraar/idea-foundry), a pipeline from rough idea to tested product. It downloads the
newest version of this skill on every start, so a change to `main` here reaches its users directly.

## Contributing

The skill is one file, `skills/proposal-forge/SKILL.md`. The most useful contribution is a real run: open an issue with what
survived, what was dropped, and where the skill let something wrong through. Keep changes short, and give each rule one place.

MIT licensed.
