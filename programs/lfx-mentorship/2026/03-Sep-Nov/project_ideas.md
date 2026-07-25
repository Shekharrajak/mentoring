## Template

```
### CNCF Project Name

#### Mentorship project Title

- Description:
- Expected Outcome:
- Recommended Skills:
- Mentor(s):
  - Mentor Name (@mentor_github, mentor@email.addy) - please use the same email address as you use on the LFX Mentorship Platform at https://mentorship.lfx.linuxfoundation.org
- Upstream Issue:

```

## Proposed Project ideas

### Kubeflow

#### Evolve SparkClient into Kubeflow's Unified Data Processing Layer

CNCF - Kubeflow: Evolve SparkClient into Kubeflow's Unified Data Processing Layer (2026 Term 3)

- Description:

  Kubeflow SparkClient (KEP-107) gives Python users a simple way to run Apache Spark on Kubernetes: interactive Spark Connect sessions via `connect()`, batch jobs via `submit_job()`, lifecycle APIs, and a pluggable backend (Kubernetes/Gateway/Livy). The foundation lands this term through GSoC. This program evolves SparkClient into the unified, Pythonic data-processing layer of the Kubeflow SDK, so users go from raw data to trained models through one consistent API, alongside Trainer, Pipelines, Katib, and Model Registry.

  The mentee advances four connected workstreams:

  1. **Production readiness & observability** — surface metrics, events, and structured logs through the client; add debugging tooling and a richer job/session status model for running Spark at scale.
  2. **Kubeflow ecosystem integration** — make SparkClient the SDK's data layer. Flagship deliverable: hand a dataset written by SparkClient to Kubeflow Trainer via a DataFusion-backed cache, with hooks toward Pipelines, Katib, and Model Registry.
  3. **Multi-mode execution** — extend beyond interactive/batch to scheduled (`ScheduledSparkApplication`) and streaming jobs behind one consistent Python API.
  4. **Spark ML experience** — enable end-to-end Spark MLlib workflows (preprocessing, training, evaluation) through SparkClient, registering results to Model Registry.

  Workstreams 1 and 2 are the core deliverables; 3 and 4 build on them and act as stretch goals, so the term produces a coherent, shippable result even if scope tightens.

- Expected Outcome:

  - Observability APIs on SparkClient: job/session metrics, events, and log streaming; an expanded status model; a debugging guide.
  - A working Spark → Trainer data handoff through a DataFusion cache, with a runnable end-to-end example.
  - Scheduled and streaming execution modes added to SparkClient, with tests and docs.
  - A Spark MLlib workflow example wired through SparkClient into Model Registry.
  - KEP-107 updates, unit and integration tests, and user-facing documentation for each capability.

- Recommended Skills: Python, Apache Spark, Kubernetes, distributed data processing, ML workflows; nice-to-have: DataFusion/Arrow, Prometheus/observability tooling
- Technologies: Python, Apache Spark, Spark Connect, PySpark, Spark MLlib, Kubernetes, Spark Operator, Kubeflow SDK, DataFusion, Prometheus
- Mentor(s):
  - Shekhar Rajak (@shekharrajak, rshekhar.prasad@gmail.com)
  - Tariq Hasan ()
  - Sameer Yadav (@Goku2099, <email>)
- Upstream Issue: <todo>
