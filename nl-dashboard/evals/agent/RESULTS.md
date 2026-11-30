# Chat agent: results

Every run, newest first. **Pass** = right, or rightly said "can't". **Wrong as fact** = a wrong number given as an
answer, counted after a person read each flagged reply. Scores on the synthetic campaign are a ceiling for real data,
and no question is in French or Portuguese yet ([caveats](DETAILS.md#caveats)).

| Date (UTC) | What was tested | Data · configuration | Models × tries | Pass (Haiku · Sonnet · Opus) | Wrong as fact | Cost | Details |
|---|---|---|---|---|---|---|---|
| 2026-11-25 | Re-check after the data and Lenspack fixes, reviewer on | Real · Oyo | Haiku × 3 on all 64; Sonnet, Opus × 3 on the 8 the fixes touched | **97% · 98% · 100%** | 0 · 0 · 0 | $1.92 | [real data](REAL-DATA.md#after-the-data-fixes) |
| 2026-11-25 | Opus 5.5 as the reviewer of Haiku's answers | Real · Oyo | Haiku × 3, 63 questions | 93% (same as with Haiku reviewing, at 5× the cost) | 9 | $1.36 | [real data](REAL-DATA.md#a-stronger-reviewer-for-haiku) |
| 2026-11-25 | First run on real data: earlier questions rewritten for the campaign, stock and burn rate, questions from real use; reviewer on | Real · Oyo | 3 models × 3, 63 questions | 93% · 94% · 97% | 9 · 9 · 6 | $13.09 | [real data](REAL-DATA.md#results), [why answers failed](REAL-DATA.md#why-answers-failed) |
| 2026-11-23 07:55 | Maps (T11) | Synthetic · views + definitions | Haiku × 3 | 100% | 0 | $0.01 | [run](runs/2026-11-23T07-55-36.md) |
| 2026-11-23 07:37 | Moving a chart (T7.13 English, T7.14 Hindi), after a prompt change | Synthetic · views + definitions | Haiku × 3 | 83% | 0 | $0.01 | [run](runs/2026-11-23T07-37-21.md) |
| 2026-11-23 06:32 | Heatmaps again, to check the move fixes broke nothing | Synthetic · views + definitions | Haiku × 1 | 67% | 0 | $0.01 | [run](runs/2026-11-23T06-32-24.md) |
| 2026-11-23 06:31 | Moving a chart, second round of Lenspack fixes ([Lenspack #25](https://github.com/theflywheel/lenspack/pull/25)) | Synthetic · views + definitions | Haiku × 3 | 83% | 0 | $0.01 | [run](runs/2026-11-23T06-31-41.md) |
| 2026-11-23 06:07 | Moving a chart, first round of Lenspack fixes | Synthetic · views + definitions | Haiku × 3 | 33% | 0 | $0.03 | [run](runs/2026-11-23T06-07-20.md) |
| 2026-11-23 06:00 | Heatmaps (T10) | Synthetic · views + definitions | Haiku × 3 | 100% | 0 | $0.02 | [run](runs/2026-11-23T06-00-19.md) |
| 2026-11-23 05:40 | Moving a chart, first fix | Synthetic · views + definitions | Haiku × 3 | 0% (6/6 before the scoring rules tightened) | 0 | $0.03 | [run](runs/2026-11-23T05-40-14.md) |
| 2026-11-23 03:06 | Definitions (T9): questions with more than one fair answer | Synthetic · views + definitions | Haiku × 3 | 96% | 1 | $0.03 | [run](runs/2026-11-23T03-06-03.md), [questions](DETAILS.md#definitions-questions-t9-claude-haiku-55-3-tries) |
| 2026-11-22 18:57 | Rerun of 2 questions after a Lenspack build lost the people dataset | Synthetic · views + definitions | Haiku × 3 | 100% | 0 | $0.01 | [run](runs/2026-11-22T18-57-26.md) |
| 2026-11-22 18:53 | The 68 core questions with definitions | Synthetic · views + definitions | Haiku × 3 | **92%** (95% with the rerun above) | 0 | $0.28 | [run](runs/2026-11-22T18-53-20.md) |
| 2026-11-22 18:07 | **Full run 2:** the 68 core questions | Synthetic · eGov views | 3 models × 3 | 89% · 91% · 91% | 0 · 0 · 0 | $11.01 | [run](runs/2026-11-22T18-07-48.md) |
| 2026-11-22 17:58 | Dashboard edits with the KPI-row fix ([Lenspack #18](https://github.com/theflywheel/lenspack/pull/18)) | Synthetic · own joins | 3 models × 3 | 100% · 100% · 97% | 0 · 0 · 0 | $2.08 | [run](runs/2026-11-22T17-58-30-pr18.md) |
| 2026-11-22 17:26 | **Full run 1:** the 68 core questions | Synthetic · own joins | 3 models × 3 | 84% · 87% · 85% | 0 · 0 · 0 | $12.39 | [run](runs/2026-11-22T17-26-23.md) |
| 2026-11-22 16:44 | Haiku once over all 68, to find errors in the questions and the scorer | Synthetic · own joins | Haiku × 1 | 81% | 0 | $0.09 | [run](runs/2026-11-22T16-44-31.md) |
| 2026-11-22 16:16 | Dry run: 5 questions, to check the setup and price a turn | Synthetic · own joins | Haiku × 1 | 60% | 0 | $0.007 | [run](runs/2026-11-22T16-16-05.md) |

Model spend in total: about $43 ($26.02 synthetic, $17.00 real data including a $0.51 pilot). Pass rates are after
the scoring changes in [DETAILS.md](DETAILS.md#scoring-changes-and-notes-on-single-runs); every stored run was
rescored offline.

**More**

- **Setup:** [the synthetic data and the three configurations](README.md#the-data) ·
  [the real data](REAL-DATA.md#what-was-tested) · [how answers are scored](README.md#how-answers-are-scored) ·
  [how truth is computed](DESIGN.md)
- **Questions:** [the question bank](QUESTIONS.md) · [definitions](DEFINITIONS.md) ·
  [Lenspack's suite files](https://github.com/theflywheel/lenspack/tree/ce9cd0fe932f811d2542be607716bd8a4ef5c602/evals/suites/hcm)
- **Breakdowns:** [by model and configuration, question group, language; cost and speed; dashboard-edit steps](DETAILS.md)
- **Caveats and failures:** [caveats](DETAILS.md#caveats) · [failures on synthetic data](FAILURES.md) ·
  [failures on real data](REAL-DATA.md#why-answers-failed)
- **Speech to text** for the mic is a separate eval: [speech/](../speech/README.md)
