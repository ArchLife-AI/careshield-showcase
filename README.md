# CareShield — Indic Voice-First Clinic Front-Desk Operator

> **Showcase repository.** Documentation and diagrams only. The runtime is private; see [Block 5](#5-quickstart-stack--license).

## 1. Positioning & Scope Boundary

CareShield is a voice-first front-desk operator for Indian outpatient and dental clinics. It answers inbound calls in Indic and code-switched speech, books and reschedules appointments, and routes follow-ups, so clinics stop losing patient demand to missed calls. Built for **Build for Bharat 2026, Track 1 — Merchant Growth AI**.

**Scope boundary (non-clinical):** CareShield performs **administrative front-desk automation only**. It does not diagnose, triage symptoms, prescribe, interpret reports, or provide clinical decision support. Anything clinical is refused and handed to clinic staff.

## 2. Problem & Domain Stakes

Clinic front desks lose inbound patient demand in predictable ways, and generic voice bots fail in each of them:

- **Missed calls at peak hours.** Staff are busy with in-clinic patients, so calls go unanswered and the patient calls a competitor. A bot that only takes messages does not recover the booking.
- **Indic code-switching.** Callers mix Hindi, English and regional languages mid-sentence ("kal evening ka slot milega?"). ASR and intent models tuned on monolingual or Western-accent data misrecognise names, dates and times, which are the fields that matter for booking.
- **Appointment and triage routing.** A front-desk call is a mix of safe administrative requests (timings, pricing, slots) and sensitive ones (symptoms, emergencies). A generic LLM bot tends to answer both fluently, including hallucinated medical advice. A clinic needs a deterministic boundary between the two, plus a human handoff.
- **Follow-up drop-off.** Manual CRM and WhatsApp confirmations are inconsistent, so booked patients are not reliably confirmed or reminded.

## 3. System Architecture

```mermaid
flowchart LR
    A["Telephony / Audio Input<br/>(Indic, code-switched)"] --> B["Indic ASR<br/>(+ VAD)"]
    B --> C["Clinical Front-Desk Intent<br/>& Guardrails"]
    C -->|"Appointment, timings,<br/>pricing, follow-up"| D["Clinic Slot / CRM Action"]
    C -->|"Symptoms, emergency,<br/>medical advice"| E["Deterministic Refusal<br/>& Human Handoff"]
    D --> F["Indic TTS Response<br/>(+ WhatsApp confirmation)"]
    E --> F
```

The guardrail stage is a routing decision, not a free-form answer: administrative intents proceed to slot/CRM actions, and clinical or emergency cues take a fixed refusal-and-handoff path.

**[Embed 60-Second Demo Video / Architecture Walkthrough Here]**

## 4. AI System Card (NIST AI RMF aligned)

Organised loosely around the NIST AI RMF functions (Govern, Map, Measure, Manage). This is a self-assessment, not a certification.

| Dimension | Specification |
| :--- | :--- |
| **Intended Use** | Administrative front-desk automation for Indian clinics: appointment scheduling and rescheduling, clinic timings, standard service intake, and follow-up routing. |
| **Out-of-Scope Boundary** | **Strictly non-clinical.** No diagnosis, symptom triage, prescribing, lab-report interpretation, or clinical decision support. |
| **Data Provenance** | Synthetic and de-identified front-desk call flows only. No real patient PHI, clinic call logs, or credentials are published in this repository. |
| **Refusal & Failure Policy** | Symptom, emergency, or other clinical cues trigger deterministic refusal and handoff to clinic staff. When speech or intent is not understood with confidence, the intended behaviour is to ask again or hand off, not to guess. |
| **Evaluation Method** | No benchmark or accuracy figures are published here, and none should be inferred. Intended method: scripted synthetic call scenarios, checked for correct intent routing, correct booking fields, and refusal on every clinical or emergency scenario. *Status of results: not published / unverified in this repository.* |

## 5. Quickstart, Stack & License

**How to read this showcase.** There is nothing to install or run: the runtime is private. Read in order: Block 1 (scope), Block 2 (why generic bots fail), Block 3 (pipeline diagram and walkthrough slot), Block 4 (System Card). For access to the runtime or a live demo, contact the repository owners.

**Stack (as documented here).** Telephony/audio input, Indic ASR with VAD, a front-desk intent and guardrail router, clinic slot/CRM actions, Indic TTS, and WhatsApp confirmation. Specific vendors, models and versions are intentionally not listed in this showcase.

**License.** `SPDX-License-Identifier: MIT` applies to the documentation and diagrams in this repository only. The core CareShield runtime code is private and is not covered by this license. See [LICENSE](LICENSE) and [NOTICE](NOTICE).
