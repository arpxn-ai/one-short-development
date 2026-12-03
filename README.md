# one short development

An agent skill for taking a business or product idea from research through planning, development, and launch verification.

The workflow covers industry and competitor research, pricing and unit economics, questions for the founder, a Product Development Report, a numbered execution plan, and browser and payment checks. It also identifies relevant skills for each step and revisits them as the work changes.

## Install

Clone this repository into your agent’s skills directory. For example, for Codex:

```sh
git clone https://github.com/arpxn-ai/one-short-development.git ~/.codex/skills/one-short-development
```

For another agent, clone the repository into the skills directory it supports and follow that agent’s instructions for loading a skill. You can also give an agent the path to [SKILL.md](SKILL.md) and its accompanying references. In Codex, invoke it with `$one-short-development`, followed by your idea and desired outcome. You can also request a narrower outcome, such as research or planning only.

## Files

- [SKILL.md](SKILL.md) contains the workflow.
- [Research and economics](references/research-and-economics.md) covers the research paper and financial assumptions.
- [Product and plan](references/product-and-plan.md) describes the Product Development Report and execution plan.
- [Verification and launch](references/verify-and-launch.md) covers customer journeys, commerce, and production checks.

The skill uses the tools, account access, and permissions available in the active agent session. Live publication, payment testing, and other external actions depend on the user's authorization and the relevant service.
