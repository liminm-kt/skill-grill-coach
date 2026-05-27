# skill-grill-coach

A skill that grills and coaches users through plans, architecture, domain modeling, implementation, refactoring, documentation, and recommendations. Built for [opencode](https://opencode.ai).

## What it does

Grill-coach combines pressure-testing with explicit teaching. When you're making or asking about decisions, it:

- Asks focused questions one at a time, each paired with a recommended answer
- Teaches the principles behind each decision, not just what to pick
- Challenges unclear ownership, hidden constraints, ambiguous terms, premature technology choices, missing failure modes, and untested assumptions
- Updates `CONTEXT.md` and ADRs as decisions crystallize
- Respects your boundaries — you can end the session at any time

## Installation

Add this skill to your opencode configuration. In your project's `.opencode/skills.json` or your global opencode config:

```json
{
  "skills": [
    {
      "name": "grill-coach",
      "source": "https://github.com/YOUR_USERNAME/skill-grill-coach"
    }
  ]
}
```

Replace `YOUR_USERNAME` with the actual GitHub username or organization.

Or install manually by cloning this repo and pointing your opencode config at the local path.

## How to use

Invoke the skill when you want to be grilled on a plan or decision:

```
grill coach me on my authentication strategy
```

The skill will:

1. Confirm scope with you
2. State the goal
3. Ask permission to begin
4. Walk through decisions one at a time, each with a recommendation
5. Close with a summary of all decisions and open items

You can end the grilling at any time by saying you're done.

## Files

- `SKILL.md` — The skill definition (frontmatter + instructions)
- `CONTEXT-FORMAT.md` — Reference format for `CONTEXT.md` glossary files
- `ADR-FORMAT.md` — Reference format for Architecture Decision Records

## License

MIT