# vehicle-develop-toolkit

Skills for Claude that help develop robots, drones, spacecraft and other vehicles.

| Skill | Use it for |
| --- | --- |
| [`develop-terminology`](skills/develop-terminology/SKILL.md) | Choosing a simulator, naming test stages, turning rules into limits, defining metrics, and saying what a test really showed |

## Install in Claude Code

```
/plugin marketplace add Shih28/vehicle-develop-toolkit
/plugin install vehicle-development@vehicle-develop-toolkit
```

Claude uses the skill by itself when a task fits. To call it yourself, type `/vehicle-development:develop-terminology`.

To get later changes, run `/plugin marketplace update vehicle-develop-toolkit`.

## Add a skill

1. Make `skills/NAME/SKILL.md`. Keep every skill directly under `skills/`, because Claude Code looks for `skills/NAME/SKILL.md` ([layout](https://code.claude.com/docs/en/plugins-reference)).
2. Add one only when there is a real case behind it. Skills for model, software and hardware testing (MIL, SIL, HIL) can come later.
3. Run `claude plugin validate .`. A warning about a missing version is expected: without one, users get every new commit ([versions](https://code.claude.com/docs/en/plugins/host-marketplace.md#release-a-new-version)).

## Change a skill

- Give every new statement a source, or mark it as a guess.
- Text marked **[Principle]** is the owner's own. Only the owner changes it.
- This repository is public. Leave out names, project details and unpublished results.
