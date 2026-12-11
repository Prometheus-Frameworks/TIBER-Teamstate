# TIBER-Teamstate agent guidance

## MERGE_POLICY

This policy is path-based. It does not grant exceptions based on change size,
intent, apparent safety, or test results.

| Path | Merge authorization |
| --- | --- |
| `docs/contracts/**` | Operator approval required |
| `src/contracts/**` | Operator approval required |
| `exports/promoted/**` | Operator approval required |
| `schemas/**` | Operator approval required |
| `**/*.schema.json` | Operator approval required |
| `data/fixtures/team_week_raw_governed/**` | Operator approval required |

All paths not listed as eligible below also require operator approval.

### Agent self-merge eligibility

None. In v0, no TIBER-Teamstate path is eligible for agent self-merge.

## Fantasy Points Data

Keep Fantasy Points Data out of this repository. It must not train, fine-tune, calibrate or feed team-environment scores or any other output here, and it must not appear in features, fixtures, inputs, outputs or any other committed file.

**Why.** On December 5, 2026, Fantasy Points gave Joe permission for three research uses of its Data Suite: occasional attributed citations in TIBER-Research discussions, private research notes, and AI-assisted interpretation of observations he downloads by hand. Training or fine-tuning models and feeding automated projections fall outside that permission. They would need a separate commercial license, which TIBER does not have. Until it does, this repository works from public sources such as nflverse. That also keeps the model simple enough for a person to follow and check.

- Agents and scripts may not log in to the Data Suite or pull from it.
- If a value, file or field might come from Fantasy Points, including its named metrics such as SPORQ, leave it out and ask Joe.
- Changing this rule takes Joe's written direction and a license from Fantasy Points. The [TIBER-Ops runbook](https://github.com/Prometheus-Frameworks/TIBER-Ops/blob/main/runbooks/fantasy-points-data-suite.md) records the current permission.
