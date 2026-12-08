### Yinqi (Billy) Zhao

M.S. Statistics student at the University of Washington (B.S. Mathematics, Tsinghua). I work on whether LLM and agent evaluations can be trusted: scorers that match their benchmark, experiments that hold everything fixed except one variable, and claims that ship with the command that reproduces them.

#### Evaluation reliability

- **[ScorerDiff](https://github.com/Billyzhao007/scorerdiff)**: a deterministic Python CLI that replays one fixed prediction set through two scorers and reports per-sample diffs, aggregate deltas and input hashes. CI runs on Python 3.11–3.13.
- **Inspect Evals × InfiniteBench audit**: replayed 9,380 published predictions under the Inspect Evals scorers and the official InfiniteBench rules, and reported three scoring defects: [#2338](https://github.com/UKGovernmentBEIS/inspect_evals/issues/2338) (up to +2.54 pp inflation), [#2343](https://github.com/UKGovernmentBEIS/inspect_evals/issues/2343) (up to −19.43 pp undercount) and [#2379](https://github.com/UKGovernmentBEIS/inspect_evals/issues/2379) (net 50-case Code.Run difference; reproduced by a maintainer and fixed upstream).
- **MASEval reviews**: public technical reviews of retry validation ([PR #66](https://github.com/maseval/MASEval/pull/66#issuecomment-5529029142)) and of a termination-reason API with concurrency concerns ([#18](https://github.com/maseval/MASEval/issues/18#issuecomment-5596292641)).

#### LLM conversation and agent experiments

- **[branching-dialogue](https://github.com/Billyzhao007/branching-dialogue)**: a headless TypeScript library that models multi-turn dialogues as forkable DAGs with ancestor-only context, plus binary-search localization of the first failing turn, with synthetic ground-truth evals.
- **[Conversation-as-Experiment](https://github.com/Billyzhao007/Conversation-as-Experiment)**: the Next.js workbench prototype behind it.
- **AgentCompany user-intervention research**: a benchmark mode for a multi-agent collaboration prototype, with 10 versioned tasks, 5 human-intervention policies, frozen session snapshots, judge/rubric/process scoring and version-delta dashboards ([my branch](https://github.com/ggfffffff/AgentCompany/tree/feature/user-intervention-research) on a collaborator's repo).
