---
type: Concept
title: Background and Foundations for ML in Production
description: MLOps Part 1 — why a model in a notebook is only the beginning, how production ML differs from traditional software/DevOps, the system-level concerns (latency/throughput, drift, feedback loops, reproducibility), and the end-to-end ML system lifecycle.
resource: raw/mlops/background-and-foundations-for-ml-in-production.html
tags: [mlops, llmops, production-ml, devops, drift, reproducibility, feedback-loops]
timestamp: 2026-11-29T00:00:00Z
---

## Contents

- [Introduction](#introduction)
- [Why MLOps matters](#why-mlops-matters)
- [MLOps vs. DevOps and traditional software](#mlops-vs-devops-and-traditional-software)
  - [Experimental vs. deterministic development](#experimental-vs-deterministic-development)
  - [Testing complexity](#testing-complexity)
  - [Deployment and updates](#deployment-and-updates)
  - [Production performance degradation](#production-performance-degradation)
  - [Lifecycle complexity](#lifecycle-complexity)
  - [Key differences at a glance](#key-differences-at-a-glance)
- [System-level concerns in production ML](#system-level-concerns-in-production-ml)
  - [Latency and throughput](#latency-and-throughput)
  - [Data and concept drift](#data-and-concept-drift)
  - [Feedback loops](#feedback-loops)
  - [Reproducibility](#reproducibility)
- [The machine learning system lifecycle](#the-machine-learning-system-lifecycle)
- [Why this series leans theoretical](#why-this-series-leans-theoretical)
- [Source](#source)

## Introduction

Training a model and checking its inference output is the easy part. The real work — making it reliable, in front of real users, for months or years — starts after that.

**MLOps (Machine Learning Operations)** is what that work is called: integrating ML models into real software systems, at the intersection of ML, software engineering, DevOps, and data engineering. The goal is to reliably ship ML-driven features (recommenders, fraud detectors, voice assistants, ...) to users at scale — and keep them working.

The key realization MLOps starts from: **the model is a small part of the system.**

![Hidden Technical Debt in Machine Learning Systems](https://storage.ghost.io/c/3f/df/3fdf6ed2-17ac-4b12-a693-8078bd13e748/content/images/2025/07/image-99-1.png)
*The "ML Code" box is small; everything around it — configuration, data collection, feature extraction, data verification, resource management, analysis tools, process management, serving infra, monitoring — is what actually makes up a production ML system. (This is the diagram from Sculley et al.'s "Hidden Technical Debt in Machine Learning Systems," Google, 2015 — caption inferred from context, not transcribed from the image itself.)*

![A conceptual ML system in production depicting the share of ML model codes in the complete project](https://storage.ghost.io/c/3f/df/3fdf6ed2-17ac-4b12-a693-8078bd13e748/content/images/2025/07/image-89.png)

Real deployments need a lot of "glue" around the model: data pipelines, feature engineering, serving infrastructure, UIs, monitoring. MLOps is the discipline that manages that glue with proper software-engineering and DevOps rigor, so all these pieces work together reliably.

> This is the first part of an MLOps/LLMOps crash course. Each part explains concepts, gives examples, diagrams, and (later) implementations. This part lays the foundation: what MLOps is, why it matters, and the ML lifecycle.

## Why MLOps matters

A model's quality is not static after deployment. The real world keeps moving: user behavior shifts, adversaries adapt, and data a model has never seen starts arriving. Without operations discipline, an accurate model can silently become unreliable — or harmful.

Production ML has to run continuously (often 24/7), handle evolving data, and still meet latency/throughput/quality bars. Get this wrong and stale or broken models linger in production, quietly making bad calls — flawed financial decisions, bad content recommendations, and so on.

Before mature MLOps, teams handled this with manual, brittle processes:

![Manual tracking systems—Sheets, Docs, etc., which get difficult to manage quickly](https://storage.ghost.io/c/3f/df/3fdf6ed2-17ac-4b12-a693-8078bd13e748/content/images/2025/07/image-101.png)

- **Slow time to market** — weeks/months to deploy a new model due to ad-hoc processes and manual hand-offs between data scientists and engineers.
- **Fragile pipelines** — manual steps that break easily.
- **Scaling issues** — no automation to absorb growing data/model complexity.

> The term *MLOps* traces back to a 2015 Google paper, **"Hidden Technical Debt in Machine Learning Systems"** (the diagram above is from it) — it showed how fast ML systems accumulate maintenance debt (entangled code, data dependencies, feedback loops) if left unmanaged.

MLOps is "DevOps for ML, but more nuanced" — practices, tools, and team processes for building, deploying, and maintaining ML models in production reliably: data-scientist/engineer collaboration, pipeline automation, and software best practices (testing, version control, CI) applied to ML.

## MLOps vs. DevOps and traditional software

ML production is an extension of traditional software engineering, but with real structural differences:

### Experimental vs. deterministic development

Traditional software is written deterministically. ML development is experimental and data-driven: you try algorithms, features, and hyperparameters until something works. Code can be bug-free and the model can *still* not be accurate enough to ship.

![Experimental iterations in ML systems aren't just limited to code](https://storage.ghost.io/c/3f/df/3fdf6ed2-17ac-4b12-a693-8078bd13e748/content/images/2025/07/image-100.png)

This adds a new burden: tracking experiments, handling stochastic results (random seeds, etc.), and versioning **data and models**, not just code — something DevOps doesn't cover by default.

### Testing complexity

Beyond unit/integration tests, ML needs data-quality validation and trained-model performance checks (e.g., accuracy on a hold-out set above a threshold, no data leakage).

> **Data leakage** — information from outside the training set (often from the future, or otherwise unavailable at prediction time) leaking into training, producing overly optimistic metrics that don't hold up in the real world. Guard against it by using only data that would genuinely have been available at prediction time, especially for sequential/time-sensitive data.

There's also **training/serving skew**: the data distribution a model sees in production must match what it was trained on (feature distributions etc.) — this needs ongoing validation and monitoring, not a one-time check.

### Deployment and updates

A traditional deploy is pushing code through staging to production. In ML, a "new version" usually means *retraining* with new data/parameters — a multi-step pipeline, not a binary push.

> **Continuous Training (CT)** — the system triggers retraining automatically when new data arrives or performance degrades, closing the loop between data and deployment. MLOps extends CI/CD with this.

### Production performance degradation

In software, performance problems are usually code/infra inefficiencies. In ML, the *code* can be perfectly efficient and the model's **predictive** performance still degrades — because of data drift or concept drift (see below). So ML monitoring has to cover model quality over time, not just uptime: prediction accuracy, output distribution, drift metrics, with alerts when they stray from expected ranges.

### Lifecycle complexity

Traditional software's lifecycle is mostly linear. An ML system's lifecycle is fully cyclical — after deployment you loop back to data collection and model improvement, often driven by user interactions that generate new labeled data (a feedback loop).

![ChatGPT's "which response do you prefer?" prompt](https://storage.ghost.io/c/3f/df/3fdf6ed2-17ac-4b12-a693-8078bd13e748/content/images/2026/01/https-3a-2f-2fsubstack-post-media-s3-amazonaws-com-2fpublic-2fimages-2f578cc71c-3ca4-4e49-8a25-428f48c7f11a_680x570-3.png)
*That's not just UI feedback — it's human-preference training data. OpenAI uses exactly this signal for preference fine-tuning (caption inferred from the surrounding text, not transcribed).*

Handling this loop means supporting logging predictions, collecting outcomes, updating datasets, and triggering retraining — the **ML flywheel / data flywheel**. Martin Fowler's **Continuous Delivery for Machine Learning (CD4ML)** is one well-known framing of this cycle:

![Continuous Delivery for Machine Learning (Source: martinfowler.com)](https://storage.ghost.io/c/3f/df/3fdf6ed2-17ac-4b12-a693-8078bd13e748/content/images/2025/07/image-91.png)

In short: **MLOps ≈ DevOps + data + models.** Shipping an ML feature isn't a one-off handoff; it's an ongoing, cross-domain process.

### Key differences at a glance

| | Traditional software | ML / MLOps |
|---|---|---|
| Primary artifacts | Code binaries | Code + trained model artifacts + data pipelines |
| Versioning units | Code (git) | Code **and** data **and** models |
| Failure modes | Bugs | Bugs **and** gradual model-quality decay |
| Testing | Functional correctness, performance | + data validation, model evaluation, bias/fairness checks |
| Monitoring | Service health (latency, errors, CPU/memory) | + model predictions (distribution shifts, real-world accuracy via ground-truth checks) |

## System-level concerns in production ML

### Latency and throughput

- **Latency** — time from input to prediction/response.
- **Throughput** — predictions/requests handled per unit time (e.g., QPS).

Often as important as accuracy, sometimes more. An autocompletion model is useless if it's slower than the user's own typing. Amazon found **every 100ms of extra latency cost 1% in sales**. Throughput matters at volume — e.g., a fraud model scoring thousands of transactions/sec; too slow and it becomes the bottleneck.

```mermaid
flowchart TD
    req["Incoming request"] --> choice{"Latency budget strict?"}
    choice -->|"yes — e.g. live recommendation, fraud check"| online["Online inference\n(request/response microservice,\nlow per-request overhead)"]
    choice -->|"no — e.g. nightly digest, offline scoring"| batch["Batch inference\n(process in bulk, offline,\noptimize for throughput not latency)"]
    online --> opt["Speed levers:\nsmaller/quantized/distilled model,\nfaster hardware, more instances,\nresponse caching"]
    batch --> opt
```

> One query at a time: higher latency ⇒ lower throughput. Batched queries: higher latency can sometimes mean *higher* throughput (you're trading per-item speed for batch efficiency).

### Data and concept drift

- **Data drift** — the input distribution changes (e.g., an image model trained on summer photos now gets winter photos).
- **Concept drift** — the input→output *relationship* changes even if inputs look the same (e.g., what signaled "churn" before the pandemic doesn't signal it the same way after).

![A visual analogy for data vs. concept drift (Source: kDimensions)](https://storage.ghost.io/c/3f/df/3fdf6ed2-17ac-4b12-a693-8078bd13e748/content/images/2025/07/image-96.png)

![Data drift](https://storage.ghost.io/c/3f/df/3fdf6ed2-17ac-4b12-a693-8078bd13e748/content/images/2025/07/image-94.png)
![Concept drift](https://storage.ghost.io/c/3f/df/3fdf6ed2-17ac-4b12-a693-8078bd13e748/content/images/2025/07/image-97.png)

Undetected drift means predictions quietly go wrong — minor (slightly worse recommendations) or major (a drifted medical-diagnostic model). Regulated industries often mandate drift monitoring as part of model risk management.

```mermaid
flowchart TD
    A["Monitor input/output\ndistributions in production"] --> B{"Drift beyond\nthreshold (PSI, K-S test, ...)?"}
    B -->|"no"| A
    B -->|"yes"| C{"Severity / domain risk?"}
    C -->|"low"| D["Alert + schedule retraining\n(periodic retrain)"]
    C -->|"high / safety-critical"| E["Fallback to simpler model\nor human-in-the-loop review"]
    D --> F["Retrain on latest data"]
    F --> A
    E --> A
```

Handling drift: monitor feature/output distributions, set alert thresholds, retrain periodically, consider online learning (careful — noisy short-term fluctuations can make it worse), and keep a human-in-the-loop fallback for critical systems. Not all drift is equal: feature drift may not hurt if the model generalizes; label/concept drift usually does. Drift can be sudden (regime change) or gradual.

### Feedback loops

Some ML systems influence their own future training data. A model's output shapes user behavior, which generates the data the *next* version trains on.

```mermaid
flowchart LR
    M["Model recommends\nmostly type-A content"] --> U["Users only see\n(and click) type A"]
    U --> D["Collected data skews\ntoward type A"]
    D --> T["Next model trained\non skewed data"]
    T -->|"reinforces"| M
```

A recommender that over-shows one content type never learns whether users would've liked other types — they never saw them (selection bias). The loop self-reinforces, and quality can stagnate or degrade even while "training" continues. The same dynamic shows up with human-preference data: if every shown response is subpar, users still have to pick a "preferred" one, and that forced choice becomes a training signal the model reads as positive reinforcement.

Managing it:
- **Explore-exploit trade-off** — inject some randomness/novelty instead of always exploiting the current best guess, to gather unbiased data about alternatives.
- **Debias training data** — counterfactual analysis / causal inference to correct for the fact that training data was collected under a prior model's own policy.
- **Simulate before deploying** — simulations or A/B tests to catch feedback-loop effects before a full rollout.

This borders on causal ML / RL territory — the practical takeaway is: when a model's output shapes its own future inputs, monitor secondary signals too (content diversity shown, input distribution over time), not just headline accuracy.

### Reproducibility

Being able to reliably recreate a model/pipeline's results — same accuracy on retrain, same prediction for the same input later.

![Collaboration issues due to lack of reproducibility](https://storage.ghost.io/c/3f/df/3fdf6ed2-17ac-4b12-a693-8078bd13e748/content/images/2025/07/image-93.png)

Matters for:
- **Debugging** — tracing the cause when (not if) something breaks.
- **Dev/prod consistency** — a notebook on your laptop vs. a server in production can behave differently if environments differ.
- **Collaboration** — a team can't build on results that can't be shared and replicated.

![Situation if we do not version control data](https://storage.ghost.io/c/3f/df/3fdf6ed2-17ac-4b12-a693-8078bd13e748/content/images/2025/07/image-92.png)

Achieving it:
- **Version control everything** — code, data, *and* model artifacts, so any production model traces back to "trained with commit X, dataset version Y, seed Z."
- **Containerization** — pin the environment (OS, libraries) with Docker etc., so retraining months later doesn't silently diverge due to a library bump.
- **Tests for data and models** — e.g. a data pipeline test checks the same output on a fixed sample input; a model test trains on a small known dataset and checks for the expected metric. A previously-passing test failing tells you something changed.

Bit-for-bit reproducibility can be unnecessarily strict — usually you care about reproducing *performance/behavior within tolerance*. But at minimum, rerunning a whole pipeline should give comparable results, or you don't have control over the system.

## The machine learning system lifecycle

A useful way to think about shipping an ML model: an end-to-end, **cyclical** lifecycle, not a one-shot pipeline.

![Simplified ML project lifecycle](https://storage.ghost.io/c/3f/df/3fdf6ed2-17ac-4b12-a693-8078bd13e748/content/images/2025/07/mlcycle.svg)

```mermaid
flowchart TD
    scope["Project scoping\n(is ML the right fit? define success criteria)"] --> ingest["Data ingestion & collection"]
    ingest --> prep["Data prep (ETL) &\nfeature engineering"]
    prep --> train["Model training &\nexperimentation"]
    train --> eval["Model evaluation &\nvalidation"]
    eval --> deploy["Deployment\n(API service, embedded app, edge)"]
    deploy --> monitor["Monitoring & observability\n(latency, throughput, errors,\ninput drift, prediction accuracy)"]
    monitor --> maintain["Maintenance &\ncontinuous improvement"]
    maintain -.->|"loop back"| ingest
    maintain -.->|"loop back"| train
```

Stages, briefly:
1. **Project scoping** — confirm ML is actually the right tool, define success criteria, before any modeling.
2. **Data ingestion & collection** — logs, databases, APIs, sensors, user feedback.
3. **Data prep (ETL) & feature engineering** — clean, handle missing values, normalize, join sources, engineer features → a curated training dataset.
4. **Model training & experimentation** — iterate on algorithms/architectures/hyperparameters, track what performs best against the success criteria.
5. **Model evaluation & validation** — hold-out testing, checks for overfitting/bias, sometimes a live trial with real users.
6. **Deployment** — expose via API, embed in an app, or push to edge devices; stand up the inference infrastructure.
7. **Monitoring & observability** — operational metrics (latency, throughput, errors) *and* predictive performance (input distribution vs. training, estimated error rate, drift signals).
8. **Maintenance & continuous improvement** — act on monitoring: collect new examples for failure modes, retrain, adjust features, or redesign — looping back into data/modeling.

In a mature setup, this loop is partially or fully automated — the **ML flywheel**. Martin Fowler's CD4ML (shown earlier, under *Lifecycle complexity*) is another common framing of the same cyclical idea: develop → test → deploy → monitor → back to develop.

## Why this series leans theoretical

Tooling in MLOps/LLMOps varies a lot by stack and use case — what fits one team's setup won't fit another's. What stays consistent is the **theory**: the concerns above (drift, feedback loops, reproducibility, the lifecycle) apply regardless of which tools you pick. This crash course will include hands-on implementation, but leans on these fundamentals as the backbone, since they're what transfers when tools inevitably change.

Planned ahead in the series: a deeper dive into the ML lifecycle, real-world case studies, hands-on tooling for versioning/reproducibility, monitoring for performance, LLMOps-specific considerations, and end-to-end projects.

## Source

- Avi Chawla, ["Background and Foundations for ML in Production"](https://www.dailydoseofds.com/mlops-crash-course-part-1/) — MLOps Part 1, *Daily Dose of Data Science*, Jul 2025 (updated Jan 2026). Full page saved as-is at `raw/mlops/background-and-foundations-for-ml-in-production.html`.
- Sculley et al., ["Hidden Technical Debt in Machine Learning Systems"](https://papers.nips.cc/paper_files/paper/2015/hash/86df7dcfd896fcaf2674f757a2463eba-Abstract.html), NeurIPS 2015 — origin of the "ML code is a small box" framing referenced in the article.
- Martin Fowler, ["Continuous Delivery for Machine Learning"](https://martinfowler.com/articles/cd4ml.html) — the CD4ML framing of the ML lifecycle.

*Note: embedded images above are hotlinked from the source article's own CDN (`storage.ghost.io`), not re-hosted — that domain was unreachable from this environment's network policy, same as with the earlier PMAE note, so captions on a few images are inferred from the surrounding article text rather than read off the image directly (flagged inline where that's the case).*
