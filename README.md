# Langfuse Trace & Eval Regression Gate (Steinn Labs Concept)

> **Prototype note:** I was looking at Steinn Labs' AI Evaluation Engineer role around Python harnesses and Langfuse observability, and realized prompt or model updates can pass average accuracy while silently regressing JSON schema validity or latency on tricky traces. So I built this trace regression gate on sample data to show how release checks fit in. Would love to hear what you think!

An unofficial concept prototype by **Khushboo Malik** for **Steinn Labs**.

## What it does
- Compares baseline vs candidate prompt releases across golden Langfuse trace slices (`Multi-turn Tool Call`, `Edge-Case Empty Context`, `Code Diff Citation`, `Long Context`).
- Catches slice-level F1 drops and JSON schema regressions that get masked by aggregate mean scores.
- Displays side-by-side baseline vs candidate outputs, cost per trace, and P95 latency SLA status.

## Live Demo
https://khushboo-malik.github.io/steinnlabs-langfuse-eval-drift-gate/
