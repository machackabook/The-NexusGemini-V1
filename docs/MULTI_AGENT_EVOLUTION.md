# Multi-Agent Evolution Contract

## Provider-neutral topology
ChatGPT / Codex / Gemini / local models / tool runtimes are peers behind capability adapters.

## Coordination loop
Intent → Plan → Execute → Observe → Validate → Reflect → Persist

## Requirements
- Model/provider identity is recorded with each generated artifact.
- Tool calls are bounded by explicit capability contracts.
- Generated code is treated as a proposal until tests pass.
- Context and memory are persisted separately from credentials.
- Provider failures degrade to another configured adapter rather than corrupting shared state.

## Target architecture
AI Council ↔ Event Mesh ↔ Memory Fabric ↔ Cartographer ↔ Runtime Kernel.
