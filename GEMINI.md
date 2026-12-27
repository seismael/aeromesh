# AeroMesh: Gemini & Antigravity Instructions

> Canonical repository instructions are maintained in [AGENTS.md](AGENTS.md) and [.agents/AGENTS.md](.agents/AGENTS.md).

## Core Mandates
1. **Product Boundary**: AeroMesh is a versioned configuration and approved-release layer on LangChain Deep Agents and LangGraph (`presentation -> services -> infrastructure -> domain`). Unsupported capabilities fail closed.
2. **Zero-Chatter & Complete Delivery**: Emit no conversational filler or preambles. Implement all required schema validations, service logic, and regression tests completely without placeholders or workarounds.
3. **Mutation Exactness (RFC-0018)**: Immediately before editing an existing file, read the exact target line range on disk and use its verbatim bytes as the replacement anchor. Write new files once; never write-then-edit.
4. **Verification Gate**: Run `pytest packages/aero/tests -q` before claiming completion and report exact verification results.
