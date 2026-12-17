# Skills of the review kit

Each folder is a skill: only the `description` in its `SKILL.md` sits in memory; the body loads when the skill is
used. With Claude Code, install per workspace: copy the folders to `<workspace>/.claude/skills/`. Do not install them
in the user-wide skills folder, where they would be offered in every project. Other agents can be pointed at the
`SKILL.md` files directly.

| Skill | Use it for |
|---|---|
| `review-start` | Setting up a review: the scope questions, the subject folder, the scope, the clean export, the scans |
| `review-verify` | The lead check and the refuter, and applying what they find |
| `review-report` | Turning pass files into the register, the finding files and the report |

The passes themselves need no skill: their briefs are in `review-kit/briefs/`.
