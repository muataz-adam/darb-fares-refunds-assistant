# Architecture

```mermaid
flowchart TD
    A[Rider request] --> B[Input checks and PII masking]
    B --> C[Intent classification]
    B --> X[Blocked response]
    C --> D[Policy retrieval in Chroma]
    C --> E[Structured complaint extraction]
    C --> X
    D --> F[Grounded answer and citations]
    E --> G[Validated trip status tool]
    G --> H[Python refund rules]
    H --> I[Response and optional pending ticket]
    F --> J[Output checks and logging]
    I --> J
    J --> K[Gradio response]
    K --> L[Explicit confirmation]
    L --> M[Official ticket service]
```

The language model handles intent, extraction and policy wording. Python validates trip lookup arguments against the extracted complaint and calculates refund eligibility. Ticket creation is a separate action after user confirmation, not an automatic model decision. Requests with missing details stop before the trip lookup. The diagram omits some error branches for readability.
