# CareShield — Indic Voice-First Clinic Front-Desk Operator

> **Showcase Repository:** Core runtime source code for **CareShield** (Build for Bharat 2026, Track 1 — Merchant Growth AI) is maintained in a private repository (`ArchLife-AI/careshield`). This public showcase documents the system architecture, voice pipeline, and operational safety boundaries.

## Operational Problem

High-volume Indian outpatient and dental clinics lose a significant share of inbound patient demand at the front desk: missed calls during peak clinic hours, multilingual/code-switched Indic queries (Hindi-English / regional phrasing), inconsistent slot booking, and manual CRM/WhatsApp follow-up drop-offs. Generic voice bots fail in clinical environments because they hallucinate medical advice, mishandle accents/code-switching, or lack deterministic escalation rules.

## System Architecture

```mermaid
flowchart LR
    A["Inbound Patient Call (Indic / Code-Switched)"] --> B["Indic ASR & VAD"]
    B --> C["Front-Desk Intent & Safety Router"]
    C -->|"Appointment / Pricing / Timings"| D["Clinic Slot & CRM Actions"]
    C -->|"Clinical Emergency / Medical Advice"| E["Deterministic Refusal & Human Escalation"]
    D --> F["Indic TTS Response + WhatsApp Confirmation"]
    E --> F
```

## AI System Card (NIST AI RMF Aligned)

| Dimension | Specification |
| :--- | :--- |
| **Intended Use** | Administrative front-desk automation for Indian clinics (appointment scheduling, rescheduling, clinic timings, standard service intake, and follow-up routing). |
| **Out-of-Scope Boundary** | **Strictly non-clinical.** Does not diagnose symptoms, prescribe medication, interpret lab reports, or act as clinical decision support. |
| **Data Provenance** | Evaluated on synthetic and de-identified front-desk call flows; zero real patient PHI is committed to repositories. |
| **Refusal & Escalation Policy** | Any symptom triage, emergency cue, or out-of-policy clinical query triggers deterministic refusal and immediate handoff to clinic staff. |
| **Operational Grounding** | Informed by multi-clinic Indian dental funnel and telephony/CRM operations across 500–650+ clinic workflows. |

## Demo & Architecture Walkthrough

*[Add 60-second demo video link or screenshots here]*

## License

Documentation and architecture diagrams in this showcase repository are shared under MIT; core CareShield runtime code remains private.
