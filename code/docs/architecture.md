# Architecture

```mermaid
flowchart LR
    E[Invoice event] --> O[LLM orchestrator selects specialists]
    O --> R[Vendor and duplicate risk]
    O --> D[PO and delivery]
    O --> T[GST]
    O --> P[Price if PO exists]
    O --> A[Agreement if available]
    DB[(Read-only SQLite)] --> R & D & T & P
    DOC[AP policy and signed documents] --> R & D & T & P & A
    R & D & T & P & A --> V[Check model output against policy and retry]
    V --> X[Reason precedence and citations]
    X --> S[Mock ERP and hold outbox]
    O & V --> TR[Trace and model call logs]
```

The five policy specialists are separated so each sees only the evidence relevant to its role. All writes are local mock files. Injected text from a record cannot authorize a payment.
