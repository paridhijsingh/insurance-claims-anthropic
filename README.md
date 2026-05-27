# Resilient AI Insurance Claims Orchestrator (Anthropic SDK Simulator Framework)

An offline simulation framework structurally matching the Anthropic SDK to design, test, and evaluate resilient asynchronous tool-calling loops, XML-enhanced prompt boundaries, and centralized Pydantic state tracking for free.

This project serves as **Step 2** of an end-to-end modular claims resolution system, proving that complex model-driven multi-turn event loops can be engineered and verified locally without preloading or consuming commercial API credits.

## 🏗️ Architectural Core Design

The framework is built around three highly decoupled engineering layers:

1. **Centralized State Tracking (`schemas.py`)**: Powering structural consistency natively with Pydantic V2. Enforces type boundaries, tracks state properties across tool executions, and maintains local operational retry bounds.
2. **Asynchronous External Utilities (`mock_tools.py`)**: Simulates real-world, high-latency non-blocking network calls to core policy databases, risk profiling clusters, and document parsing APIs featuring deterministic random fault metrics.
3. **Claude Simulation Managed Engine (`agent_orchestrator_anthropic.py`)**: A code-driven `while` execution loop that mimics Claude's multi-turn message payload sequences by evaluating conversation stacks and executing mock background utilities.

## 🔁 XML Prompt Boundaries & Execution Mechanics

Unlike standard JSON-heavy prompt designs, this pipeline implements Anthropic-optimized **XML tags** (`<claim_data>...</claim_data>`) to tightly enclose raw ingest schemas, maximizing structural context parsing bounds for the model.

```text
[Raw JSON Ingest] ──> Instantiate Central SystemState (Pydantic)
                             │
                             ▼
               ┌───────────────────────────┐
               │ Claude Message Simulator  │ <──────────────────────┐
               └───────────────────────────┘                        │
                             │                                      │
               Has a tool_use block been returned?                  │
                        /          \                                │
                    (Yes)          (No)                             │
                      /              \                              │
                     v                v                             │
         ┌──────────────────────┐   ┌─────────────────────────┐     │
         │ Intercept 'tool_use' │   │ Final Text Synthesis    │     │
         │ Execute Async Tool   │   │ Decision Saved to State │     │
         └──────────────────────┘   └─────────────────────────┘     │
                     │                                              │
                     v                                              │
        Pack Payloads into Tool Result Array ───────────────────────┘
```
