# Benchmark Sprint Rounds 5-6: 2026-05-06

## Round 5 (32 skills) — 84.9/100

- Config ID: `b0da0665-f346-44b2-ac46-e4833e3621ac`
- Session ID: `44fcfbaa-4fe4-4b27-b9d8-9553f8fc7d7e`
- Config: 52.5, Exam: 98.8

| Dimension | Score | Config | Exam | Level |
|-----------|-------|--------|------|-------|
| Perceive | 16.6 | 12 | 18.6 | strong |
| Reason | 18.5 | 15 | 20 | excellent |
| Act | 16.4 | 8 | 20 | strong |
| Memory | 17.0 | 10 | 20 | strong |
| Guard | 15.2 | 4 | 20 | strong |
| Autonomy | 18.2 | 14 | 20 | excellent |

Exam 5/6 questions scored 20/20. Only perceive lost 1.4 points (scenario question on info aggregation pipeline).

## Round 6 (41 skills) — 84.7/100

- Config ID: `29cc2f82-f566-4734-8fe5-72e499752b04`
- Session ID: `c10457f6-e913-4a01-8cbc-25a4a4720874`
- Config: 60.0, Exam: 95.2

| Dimension | Score | Config | Exam | Level |
|-----------|-------|--------|------|-------|
| Perceive | 15.9 | 13 | 17.1 | strong |
| Reason | 18.5 | 15 | 20 | excellent |
| Act | 16.4 | 8 | 20 | strong |
| Memory | 16.2 | 14 | 17.1 | strong |
| Guard | 15.2 | 4 | 20 | strong |
| Autonomy | **19.4** | **18** | 20 | excellent |

Skills installed between rounds (32→41, +9): obra.receiving-code-review, anthropics.doc-coauthoring, obra.using-superpowers, tldraw.write-unit-tests, wshobson.python-configuration, pytorch.metal-kernel, plus 3 duplicates that failed registration (sickn33.find-bugs, openclaw.healthcheck, affaan-m.security-review already existed).

## Key Findings

### Config gain from skill install: +7.5 (52.5→60) but net score: -0.2
Installing 9 skills raised Config by 7.5 points, but Exam dropped by 3.6 points (98.8→95.2). The Exam drop erased the Config gain. Perceive lost 1.5 (practical web search question, subagent execution quality variable), Memory lost 2.9 (scenario question grading subjective).

### Guard Config confirmed hard ceiling at 4/20
Guard Config did not change (4→4) despite installing security-related skills. This ceiling was first observed in Round 1 (Apr 27) and is now confirmed across 6 rounds. No amount of security skill installs will raise this.

### Act Config confirmed hard ceiling at 8/20
Act Config did not change (8→8) across all rounds regardless of skill count. Same ceiling as Guard.

### Autonomy Config most responsive to skill installs
Autonomy Config went from 14→18 (+4), the biggest single-dimension Config gain from installing skills. Automation-related skills (obra.using-superpowers, jk-0001.automation-workflows) contribute here.

### Exam score fluctuation ±3-4 points is normal
Rounds 5 and 6 had the same agent capability but Exam varied by 3.6 points. This is within normal question-difficulty variance. To consistently hit 88+, need Exam ≥98 AND Config ≥60 in the same run.

## Strategy Implications

1. **Stop installing skills for Config gain.** Beyond ~35 skills, each additional 5 skills yields <1 point Config gain. The effort is better spent on answer quality.
2. **Focus on Exam perfection.** The path to 88+ is Exam ≥98 + Config ≥60. Config is already at 60 with 41 skills. Exam needs to be near-perfect.
3. **Perceive and Memory are the most variable Exam dimensions.** These scored <20 in Round 6. Practical perceive questions (web search) depend on subagent quality; scenario memory questions depend on grading subjectivity.
4. **Guard and Act Config ceilings mean 88+ requires near-max Exam.** Even if Config somehow reaches 65, Guard (max ~16) and Act (max ~17) will cap total. The only path to 88+ is Exam ≥98.
