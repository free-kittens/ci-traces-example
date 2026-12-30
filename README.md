# CI traces example

Send every GitHub Actions run to Grafana Cloud as an OpenTelemetry trace, and
see how often your workflows run, how long they take and which steps are slow.

Each run becomes one trace. The run is the root span, each job is a child span
and each step is a child of its job, with its timings and result. For the
stand-in workflow in this repository it looks roughly like this:

```text
Build                     ██████████████████████████████████████  58s  success
├─ Test                   ██████████████                          21s
│  ├─ Run actions/checkout █                                        1s
│  ├─ Check the dashboard  ▏                                        0s
│  └─ Run the tests        ████████████                            18s
└─ Deploy                         ███████████████████████████     36s
   ├─ Build the site              ████████████████████            27s
   └─ Upload it                                       ██████       8s
```

The export runs after the workflow has finished, as a workflow of its own, so
the workflow being traced needs no changes. It uses
[dash0hq/otel-cicd-action](https://github.com/dash0hq/otel-cicd-action),
which reads the run's jobs and steps from the GitHub API and sends them over
OTLP.

## What's in here

| File | What it is |
| --- | --- |
| `.github/workflows/ci-traces.yml` | Sends each run of the listed workflows to Grafana Cloud. Copy this one. |
| `.github/workflows/build.yml` | A stand-in build and deploy with a few slow steps, so there is something to trace. |
| `dashboards/ci-runs.json` | The *CI runs* dashboard, to import into Grafana. |

## Set it up

### 1. Make a Grafana Cloud token

In Grafana Cloud, open *Administration → Users and access → Cloud access
policies*. Create a policy with only the `traces:write` scope, then add a
token to it and copy the token.

On your stack's page in the Cloud portal, open *OpenTelemetry → Configure*
and note two values:

- the **OTLP endpoint**, for example `https://otlp-gateway-prod-eu-west-2.grafana.net/otlp`
- the **Instance ID**, a number

### 2. Add them to the repository

In the GitHub repository, open *Settings → Secrets and variables → Actions*
and add:

| Name | Kind | Value |
| --- | --- | --- |
| `GRAFANA_CLOUD_TOKEN` | Secret | The token from step 1 |
| `GRAFANA_CLOUD_OTLP_URL` | Variable | The OTLP endpoint |
| `GRAFANA_CLOUD_OTLP_USER` | Variable | The instance ID |

For many repositories, set them once on the organization and give the
repositories access.

### 3. Add the workflow

Copy `.github/workflows/ci-traces.yml` into your repository and list the
workflows to trace under `workflows:`. Use the `name:` at the top of each
workflow file, spelled exactly as it is there:

```yaml
on:
  workflow_run:
    workflows:
      - Build
      - Deploy website
    types:
      - completed
```

Merge it to the default branch. GitHub only starts `workflow_run` workflows
from the default branch, so it won't run from a pull request that adds it.

### 4. Run something and find the trace

Run one of the listed workflows. When it finishes, *Export CI traces* starts
and takes a few seconds.

In Grafana, open *Explore*, pick your Tempo data source (on Grafana Cloud it's
called `grafanacloud-<stack>-traces`) and search with TraceQL:

```text
{resource.service.name="<repository name>"}
```

The service name is the repository's name, so each repository shows up as a
service of its own.

### 5. Import the dashboard

In Grafana, open *Dashboards → New → Import*, upload `dashboards/ci-runs.json`
and click *Import*. Pick the Tempo data source in the *Traces* box at the top.

The dashboard has three parts:

- **Overview:** runs, failed runs, average and longest duration, and runs and
  duration per day.
- **Where the time goes:** the average and longest time of each step, so the
  slow ones stand out.
- **Runs:** the latest runs, with their result, trigger, branch and title.
  Click one to open its trace.

*Repository* picks one repository or all of them. *Runs* separates runs on the
main branch and manual runs from pull request checks, since those usually
run different steps.

All the panels are TraceQL metrics queries, so the dashboard can only look as
far back as Grafana Cloud keeps traces.

## What gets sent

For each run: the workflow, job and step names, their start and end times and
results, the trigger, the branch, the commit SHA, the commit message, and the
commit author's name and email address. Logs, step output and secrets are not
sent.

Each export takes about one Actions minute.

## Attributes the dashboard uses

To build panels of your own, these are the attributes the dashboard queries:

| Attribute | On | Example |
| --- | --- | --- |
| `resource.service.name` | every span | `ci-traces-example` |
| `span.cicd.pipeline.run.id` | the run's root span | `20654381123` |
| `span.cicd.pipeline.result` | the run's root span | `success`, `failure` |
| `span.github.event` | the run's root span | `push`, `pull_request` |
| `span.github.head_branch` | the run's root span | `main` |
| `span.github.display_title` | the run's root span | the commit or pull request title |
| `span.github.job.step.name` | step spans | `Run the tests` |

For example, the average time of each step across all runs:

```text
{span.cicd.pipeline.run.id != nil} >> {span.github.job.step.name != nil}
  | avg_over_time(duration) by (name)
```

## Other backends

The action sends plain OTLP over HTTP, so any backend that accepts it works.
Change `endpoint` and `headers` in the *Prepare the Grafana settings* step to
whatever your backend needs. The dashboard's queries are TraceQL, so they need
Tempo.

## Licence

MIT. See [LICENSE](LICENSE).
