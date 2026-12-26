# Cancelamento de geração ONNX GenAI

Dedicated Microsoft PC Management validator consumer. This repository invokes exactly one validation from the upstream reusable suite; it does not duplicate the source implementation.

- **Validator ID:** `onnx-cancellation`
- **Purpose:** Checar a observação do CancellationToken por streaming ONNX GenAI com modelo real.
- **What it checks:** Com modelo ONNX real configurado, espera OperationCanceledException para token cancelado antes da enumeração.
- **Suite:** [pinned upstream reusable workflow](https://github.com/alexandrepedrosaai/Windows-AGI-Mesh/blob/797d19f43d102209b4a4409535e5d1bc229c5aec/.github/workflows/microsoft-pc-management-validation-suite.yml)
- **Pinned source revision:** `797d19f43d102209b4a4409535e5d1bc229c5aec`

## Upstream implementation

- [`Microsoft-PC-Management/Agent-Management/OpenClawNET-Zenith/src/OpenClaw.Llm.Onnx/OnnxGenAiKvCacheGenerator.cs`](https://github.com/alexandrepedrosaai/Windows-AGI-Mesh/blob/797d19f43d102209b4a4409535e5d1bc229c5aec/Microsoft-PC-Management/Agent-Management/OpenClawNET-Zenith/src/OpenClaw.Llm.Onnx/OnnxGenAiKvCacheGenerator.cs)
- [`Microsoft-PC-Management/Agent-Management/OpenClawNET-Zenith/src/OpenClaw.Llm.Extended/Generation/IKvCachedTextGenerator.cs`](https://github.com/alexandrepedrosaai/Windows-AGI-Mesh/blob/797d19f43d102209b4a4409535e5d1bc229c5aec/Microsoft-PC-Management/Agent-Management/OpenClawNET-Zenith/src/OpenClaw.Llm.Extended/Generation/IKvCachedTextGenerator.cs)

## Test evidence

- [`Microsoft-PC-Management/Agent-Management/OpenClawNET-Zenith/tests/OpenClaw.LLM.Tests/OnnxGenAiKvCacheIntegrationTests.cs`](https://github.com/alexandrepedrosaai/Windows-AGI-Mesh/blob/797d19f43d102209b4a4409535e5d1bc229c5aec/Microsoft-PC-Management/Agent-Management/OpenClawNET-Zenith/tests/OpenClaw.LLM.Tests/OnnxGenAiKvCacheIntegrationTests.cs)

## Invocation

On push to `main`, pull requests to `main`, or manual dispatch, `.github/workflows/validate-upstream.yml` calls the upstream suite with `validator_id: onnx-cancellation` and the pinned SHA above. Update both pins together when intentionally upgrading the suite/source revision.

The upstream validator command is:

```text
cd Microsoft-PC-Management/Agent-Management/OpenClawNET-Zenith && OPENCLAW_ONNX_GENAI_MODEL=/caminho/para/modelo-onnx dotnet test tests/OpenClaw.LLM.Tests/OpenClaw.Llm.Tests.csproj --filter 'FullyQualifiedName~GenerateAsync_WithRealModel_ObservesCancellation'
```

## Limitations

- Sem modelo em OPENCLAW_ONNX_GENAI_MODEL, retorna cedo sem testar cancelamento.
- Requer runtime ONNX GenAI compatível e diretório de modelo acessível.
- O csproj da suíte não tem referência explícita ao projeto Onnx e há sintaxe inválida em InferenceTests.cs; ambos podem impedir compilação.

This consumer reports upstream validation results; it does not patch or conceal failures in the source repository.
