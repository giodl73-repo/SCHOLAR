# SCHOLAR revision workflow acceptance

SCHOLAR supports research revision through simulated review. Its
[setup skill](.claude/skills/setup/SKILL.md) uses the installed `panel`
plugin identity. The local [fixture generator](tests/create-mock-monorepo.sh)
provides an offline exercise for inspecting the revision artifacts.

| Requirement | Fixture and steps | Expected outcome | Observed outcome and evidence |
| --- | --- | --- | --- |
| One useful task | Generate the mock monorepo in a fresh directory. Open the cookie-science chip-distribution synthesis and revision plan. | The plan identifies its source findings and manuscript targets. | The generator wrote 15 manuscripts across three modules. Findings P1.1, P1.2, and P2.1 appear in both records. The plan names the existing `sections/01-introduction.tex` target. |
| One failure and recovery | Run the generator with `--unknown`, then retry with `--path` pointing to a fresh directory. | The invalid invocation exits nonzero, and the corrected invocation generates the fixture. | The invalid invocation reported `Unknown option: --unknown` and exited 1. The corrected invocation exited 0. |

From the repository root in Bash, run:

    bash -n tests/create-mock-monorepo.sh
    bash tests/create-mock-monorepo.sh --unknown
    bash tests/create-mock-monorepo.sh --path /path/to/disposable-scholar-fixture

Compare the generated files with the [tracked revision-plan fixture](tests/fixtures/mock-monorepo/cookie-science/panel-chip-distribution/REVISION-PLAN.md)
and its [synthesis](tests/fixtures/mock-monorepo/cookie-science/panel-chip-distribution/reviews/SYNTHESIS.md).

Tested revision: `83fa105af195d68cf3b60f44d8941ba9733242b3`.
Reviewer and review date: Automated portfolio verification, December 2026.
Environment: Windows with Git Bash.
Decision and open evidence: Fixture generation, input rejection and
recovery, and finding-to-section trace passed. Plugin execution in Claude
Code and manuscript compilation remain separate checks.
