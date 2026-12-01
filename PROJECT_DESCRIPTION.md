# SQL Injection Classification Using Synthetic Data: Program Description

**Diana Gonzalez, COSC 3364 Principles of Cybersecurity**

This program tests whether synthetic attack data is good enough to train a cybersecurity classifier. It is a reusable Python pipeline written as six documented Jupyter notebooks. Together they:

1. **Configure** the experiment in one validated config cell: classes, samples per class, random seed, LLM host and model, paths and model search space.
2. **Generate** SQL-injection payloads for five techniques (union-based, error-based, boolean-based blind, time-based blind and out-of-band) with Llama 3 running locally through Ollama. Prompts are framed as defensive IDS dataset creation. The generator handles refusals, invalid output and retries, and can resume an interrupted run.
3. **Label** every sample with deterministic, priority-ordered regex signature rules based on standard SQL-injection definitions (OWASP, PortSwigger, sqlmap), so the LLM never decides the class. Samples whose rule label disagrees with the requested class are dropped and reported.
4. **Preprocess** the data: normalisation, exact and near-duplicate removal, and removal of any synthetic sample that also appears in the real test set (prevents leakage).
5. **Audit** the real dataset's labels against these rules. Union- and time-based labels agree, while error-based and out-of-band labels rarely contain their defining signatures. This is reported as a finding.
6. **Train XGBoost** on 98 interpretable lexical features plus character n-gram TF-IDF, fit on synthetic training data only, with seeded random-search tuning on a separate synthetic validation set.
7. **Evaluate** on the independently collected Multi-Class SQLi dataset (38,307 real payloads) and on its rule-consistent subset. Metrics are per-class precision, recall and F1, macro-F1, accuracy and confusion matrices.

All settings live in one place, so the same code works on similar problems with different values. Invalid configuration, missing files, missing earlier steps and an unreachable Ollama server all produce clear error messages.
