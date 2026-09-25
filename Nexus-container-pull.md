┌────────────────────────────────────────────────────────┐

│             CLEAN NEXUS (INTERNAL SECURE ZONE)         │

│  ┌─────────────────┐             ┌──────────────────┐  │

│  │  Docker Proxy   │ ──────────> │  Docker Hosted   │  │

│  │ (Local Cache)   │ (If Cache)  │(Verified Assets) │  │

│  └────────┬────────┘             └────────▲─────────┘  │

└───────────┼───────────────────────────────┼────────────┘

            │                               │

            │ (1) Cache MISS                │ (6) Push Verified Image

            ▼                               │     + Trivy Attestation

┌───────────────────────────────────────────┼────────────┐

│         THE MIDDLE SECURE ZONE            │            │

│                                           │            │

│  ┌──────────────────────────────────────┐ │            │

│  │     Intermediary Gateway Proxy       │ │            │
│  │   (Pure Pass-Through Network Bridge) │ │            │
│  └────────────────┬─────────────────────┘ │            │
│                   │                       │            │
│                   │      ┌────────────────┴──────────────────┐ 
│                   │      │  Gitea Action / Webhook Listener  │
│                   │      │   (Invoked ONLY by Edge Webhook)  │  
│                   │      └────────────────▲──────────────────┘  
└───────────────────┼───────────────────────┼────────────┘
                    │ (2) Forwarded HTTP    │
                    │     Pull              │ (4) Webhook:
                    ▼                       │     Asset CREATED
┌───────────────────────────────────────────┼────────────┐
│              DIRTY NEXUS (THE EDGE GATE)  │            │
│  ┌─────────────────┐                      │            │
│  │  Docker Proxy   │ ─────────────────────┘            │
│  │ (Fetches        │ (3) Download Layer Ingestion      │
│  │  Upstream)      │                                   │
│  └─────────────────┘                                   │
└──────────┼─────────────────────────────────────────────┘
           |
           ▼

       Dirty Web container repo.