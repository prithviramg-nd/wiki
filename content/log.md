---
type: Log
title: Log
description: Append-only record of ingests, edits, and lint passes.
tags: [log]
---

- 2026-08-16 — Wiki scaffolded (OKF structure + Quartz frontend). Created stub for [[computer-vision/first-principles|First Principles of Computer Vision]], pending source content.
- 2026-08-16 — Ingested "First Principles of Computer Vision" from Notion via the Notion MCP: [[computer-vision/image-processing|Image Processing]], [[computer-vision/image-formation|Image Formation]], [[computer-vision/camera-calibration|Camera Calibration]], [[computer-vision/optical-flow|Optical Flow]]. 28 diagram images downloaded alongside the text.
- 2026-08-16 — Added [[computer-vision/principal-masked-autoencoder|PMAE — Principal Masked Autoencoder]] from a shared substack link; the substack domain was blocked by this environment's network egress policy, so the note is reconstructed from the underlying paper (arXiv:2502.06314) instead of the blog post directly.
- 2026-08-16 — Rewrote [[computer-vision/principal-masked-autoencoder|PMAE]] with formulas (PCA, MAE/PMAE objectives), the full results table, and a pipeline flowchart, read directly from the arXiv PDF — first note under the new formulas/tables/diagrams writing standard in `CLAUDE.md`.
- 2026-08-22 — Added [[ai-agents/open-knowledge-format|OKF — Open Knowledge Format]], the wiki's first `ai-agents` topic, from a shared Medium article; kept the context-assembly/OKF-vs-MCP-vs-RAG substance and dropped the article's VPS/Hermes affiliate install walkthrough. Raw source saved to `raw/ai-agents/google-okf-hermes-gbrain.md`.
- 2026-11-17 — Added the wiki's first `interviewing` topic from a Netradyne "Best Interviewing Techniques" training, initially split across 6 pages (question techniques, KSA model, BEI vs traditional, STAR model, unconscious bias, BEI sample questions).
- 2026-11-17 — Per feedback that the whole training session should be one page, merged all 6 `interviewing` pages into a single [[interviewing/effective-interview-techniques|Effective Interview Techniques]] note (numbered sections instead of separate files, cross-links replaced with in-page `§` references) and deleted the originals.
- 2026-11-29 — Added the wiki's first `mlops` topic, [[mlops/background-and-foundations|Background and Foundations for ML in Production]] (MLOps Part 1), from a Daily Dose of Data Science article shared as an HTML page. Images hotlinked from the source (its `storage.ghost.io` CDN was unreachable from this environment, same restriction as the earlier PMAE substack note, so a few image captions are inferred from surrounding text rather than read off the image). Added 4 new mermaid diagrams (online/batch routing, drift-response flow, feedback-loop reinforcement, ML lifecycle) for concepts the article only described in prose. Raw source saved to `raw/mlops/background-and-foundations-for-ml-in-production.html`.
