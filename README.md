# CasePilot AI

Dual-mode customer enquiry triage and response-drafting workflow built on **Flowise**, supporting **E-commerce**, **FinTech**, and **B2B SaaS** across both a **Form** input and an **AI Chat** interface. All generated replies are staged strictly for **human review** (no auto-send).

> **Presentation Mode:** This repository is documented with screenshots, demo media, and the exported Flowise workflow JSON—no live public deployment URL is hosted.

## Architecture

```text
Input (Form / AI Chat)
  -> Custom Function 0 (Industry Config injection)
  -> Discovery Agent (Data extraction)
  -> Classification & Priority Agents (Enforced uppercase priority levels)
  -> Response Draft Agent (Human-review-only JSON draft)
  -> Report Formatter
Supported Industries & ID Labels
Industry	ID Label	Primary Routing Target
E-commerce	Order ID	Order / Fulfillment Support
FinTech	Reference ID	Fraud & Risk (with escalation rules)
B2B SaaS	Account / Ticket ID	Technical Support / Escalations
Safety & Compliance Guardrails
•	No customer-contact leakage: Never exposes the customer's own phone number or email as the company support hotline; falls back to email reply or [Support Hotline].
•	PCI / credential protection: Never requests full card numbers, CVV, PINs, OTPs, or passwords.
•	Anti-hallucination & human-in-the-loop: Does not invent policies, refund approvals, payment statuses, or timelines; outputs drafts solely for human review.
•	Deduplication & formatting parity: Avoids asking for details already supplied in the enquiry, enforces uppercase priority (URGENT, etc.), and applies consistent industry-specific ID labels and header formatting across both Form and Chat modes.
Repository Contents
casepilot-flowise-deployment/
├── README.md
├── .gitignore
├── Dockerfile
├── flowise/
│   └── casepilot-ai-chatflow.json
└── assets/
    ├── demo-video-link.txt        # Walkthrough video reference
    ├── architecture-flow.png      # Flowise canvas & config overview
    ├── ecommerce-triage.png       # E-commerce triage run
    ├── fintech-urgent-reply.png   # FinTech (FT-55210) urgent triage run
    └── saas-routing.png           # B2B SaaS routing run

Demo Media & Screenshots
Walkthrough Video: https://drive.google.com/file/d/1RbcWsI_oUrNtdVwVpmEm2GhDb-q9psVO/view?usp=sharing 


