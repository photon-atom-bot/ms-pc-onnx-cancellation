---
name: ms-pc-onnx-cancellation
description: Maintain this repository’s ONNX GenAI cancellation validator consumer and its pinned upstream workflow. Use when editing the consumer workflow or documentation, reviewing pin changes, or interpreting validation evidence.
---

# Microsoft PC Management ONNX cancellation consumer

This repository is a thin consumer of an upstream reusable validation suite, not the implementation under test. Its README describes validator ID `onnx-cancellation`: with a real ONNX model configured, the upstream check expects `OperationCanceledException` when the cancellation token is already canceled before streaming enumeration. Treat this as the documented intent, not proof of current behavior or test success.

## Workflow

1. Read the current README and the relevant file under `.github/workflows/` before editing. Confirm the workflow’s actual triggers, called suite, validator ID, and revision pins rather than assuming they have not changed.
2. Keep changes within this consumer: preserve the single-validator scope, and do not copy or modify upstream implementation or tests here. If intentionally upgrading the upstream suite/source revision, update the related pins together and document the change.
3. Match verification to the request:
   - For syntax-only or documentation changes, use syntax/static checks (for example, YAML validation if an appropriate checker is available) and inspect the diff. Do not imply runtime, model, or hardware validation.
   - Run the model-backed upstream test only when explicitly requested and its documented prerequisites are met. The README notes that `OPENCLAW_ONNX_GENAI_MODEL` must point to an accessible real model and a compatible ONNX GenAI runtime is required; without the model the check can return early without testing cancellation. Follow the README’s documented command and filter rather than inventing a local test target.
   - For benchmark or performance requests, avoid expensive model loads, inference, or other hardware-affecting workloads unless explicitly asked; agree on resource scope before running them. Do not infer performance results from the cancellation check.
4. Report the files and pins changed, the exact static or test commands run and their outcomes, and any skipped checks or prerequisites. Distinguish a successful workflow/configuration check from a model-backed cancellation result; surface upstream failures or limitations rather than hiding or attributing them to this consumer without evidence.

## Scope boundaries

Do not add package manifests or helper scripts for this skill’s work. Do not claim that this repository implements the ONNX generator, proves cancellation in every streaming state, or validates hardware/runtime compatibility unless direct, current evidence supports that claim.
