# Traceable CPUE Workflow: assessment jobs

R code for 8 of the 22 jobs in the
[Traceable CPUE Workflow](https://github.com/kyuhank/cpue-workflow-demo): two
input steps, four Schaefer fits, their comparison and the assessment report. The
coordinator runs each job from a fixed commit of this repository. The inputs come
from the [CPUE jobs](https://github.com/kyuhank/cpue-workflow-cpue); the four
fits feed the [MSE jobs](https://github.com/kyuhank/cpue-workflow-mse).

## Method

Each input step joins one CPUE index (A or B) to the annual South Pacific
albacore catch. Each fit is a Schaefer surplus production model with initial
biomass equal to K and a fixed growth rate r: cases 1 use r = 0.25, cases 2 use
the `growth_rate_2` setting. Only log(K) is estimated, with RTMB and `nlminb`;
catchability q is profiled from the log-index residuals. Each fit checks the
gradient, the bounds on K and that the biomass recurrence balances.

The index comes from one fleet and six strata and is not a validated measure of
stock-wide abundance. The four cases are sensitivities, not an uncertainty
interval, and give no stock advice.

## Run a job

You need R with `jsonlite`, Make and Docker on the host; the pinned image in
`runtime.json` holds the rest.

```sh
make runtime JOB=assessment_a1     # show the image the job uses
make run JOB=assessment_a1 CONTEXT="$PWD/examples/context.json" OUT=/absolute/new-folder
make test                          # adapter and report checks, no Docker needed
```

`examples/context.json` is a small synthetic input that shows the interface. In
the workflow the coordinator writes the context from saved upstream results. See
the [job guide](jobs/README.md) for the context fields and for rendering a report
from a saved result.

## Layout

| Path | Holds |
| --- | --- |
| `R/assessment.R` | the Schaefer model and fit |
| `R/common.R` | input checks and small helpers |
| `jobs/<job>/` | `run.R`, which defines `calculate(context)`, and a short guide |
| `R/adapter.R`, `R/runtime.R`, `scripts/` | reading the context, choosing the image, running in Docker |
| `R/render.R`, `reports/`, `jobs/assessment_report/report.qmd` | report pages from saved results |
| `tests/` | checks of the adapter and the report code |
| `runtime.json` | the pinned image |
| `SOURCE.json` | where the library code came from, and its checksum |

`R/common.R`, `R/adapter.R`, `R/runtime.R`, `R/render.R`, `scripts/`, `tests/`
and `Makefile` are the same in the three analysis repositories. Change them
together.

MIT licence.
