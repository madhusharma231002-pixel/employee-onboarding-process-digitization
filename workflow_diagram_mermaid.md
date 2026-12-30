```mermaid
flowchart TD
 A[Offer accepted] --> B[HR creates onboarding case]
 B --> C[Manager confirms role and start plan]
 C --> D[IT provisions device and access]
 D --> E[HR collects and verifies documents]
 E --> F[Employee completes induction]
 F --> G[HR closes case and reports]
 B --> H{Required information complete?}
 H -- No --> I[Assign owner and reminder]
 D --> J{Ready by Day 1?}
 J -- No --> K[Escalate to IT queue]
 I --> E
 K --> F
```