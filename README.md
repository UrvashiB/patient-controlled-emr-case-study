# Patient-Controlled Access to Encrypted Medical Records: A Case Study

> **Documentation only.** This repository describes the design, trade-offs, and lessons from my MS project in Computer Science. The source code is not published.

![Status](https://img.shields.io/badge/type-case%20study-blue)
![Code](https://img.shields.io/badge/source%20code-not%20published-lightgrey)

## The problem

In many electronic medical record (EMR) systems, patients have little say over who views their data. Providers often get broad access by default, and patients may not know who looked at what. That raises privacy concerns, especially for sensitive information such as mental health or genetic data, and it weakens trust between patients and providers.

I wanted to explore a different model: **the patient decides who can see their record, and the data stays encrypted at rest.**

## The idea in one paragraph

A doctor who needs a patient's records submits an access request. The patient reviews it and approves or denies it. Sensitive fields are stored encrypted, every action is logged, and each role (patient, doctor, nurse, administrator) sees only what its job requires.

## How it works

1. A **nurse** enrolls a patient and enters their initial details.
2. Sensitive fields (history, allergies, diagnoses) are **encrypted before storage**.
3. A **doctor** sees a list of assigned patients and requests access to a specific record.
4. The **patient** gets the request, reviews it, and approves or denies.
5. Only after approval can the record be viewed by that doctor.
6. Requests, approvals, and access events are **recorded in an audit trail**.

Patients can read their full record but cannot edit clinical entries. Changes go through authorized providers so the history stays trustworthy.

## Roles

| Role | Can do | Cannot do |
|---|---|---|
| Patient | View own record, update contact details, approve or deny access requests | Edit clinical history |
| Doctor | View assigned patient list, request access, view approved records | See records without approval |
| Nurse | Enroll patients and enter initial data | Approve their own access requests |
| Admin | Manage accounts and system settings |  |

## Tech stack

- **Frontend:** Angular, HTML, CSS, JavaScript
- **Backend:** Node.js and Express with REST APIs
- **Database:** MongoDB
- **Security building blocks:** public-key encryption, role-based access control, audit logging

## Documentation

| Document | What it covers |
|---|---|
| [Architecture](docs/architecture.md) | Layers, data flow, and components |
| [Threat model](docs/threat-model.md) | What I protected, from whom, and what I assumed |
| [Design decisions](docs/design-decisions.md) | Choices I made and the trade-offs |
| [Limitations](docs/limitations.md) | What I would do differently today |
| [Roadmap](docs/roadmap.md) | A post-quantum-ready redesign |

## What I learned

- **Usability decides whether security gets used.** A consent flow that slows down a clinician in an emergency will be worked around. Emergency access needs a deliberate design, not an afterthought.
- **Encryption is only as good as key management.** Choosing an algorithm is the easy part. Deciding who holds which key, and who can decrypt when, determines whether the privacy promise is real.
- **Standards matter.** Healthcare data exchange relies on standards such as FHIR, and security has to fit them instead of fighting them.

## Limitations, honestly

This was an academic project. In hindsight, several things need a stronger design, described in detail in [Limitations](docs/limitations.md):

- Data should be protected with hybrid encryption (a symmetric cipher for the data, public-key encryption to wrap keys), not by encrypting records directly with a public-key algorithm.
- Key custody needs a clearer model so the server never has to see plaintext.
- The public-key algorithm used is not quantum-resistant.
- A formal security evaluation and performance benchmarks were not completed. 

## What's next

I am studying post-quantum cryptography and plan to redesign this idea with modern building blocks. See the [Roadmap](docs/roadmap.md). I am also working on a tool to help teams find quantum-vulnerable cryptography in Python code. 

## Reference

Full project report: **Cryptography in healthcare - Secure medical records**, Urvashi Babbar, MS Project, Department of Computer Science, California State University, Sacramento, Fall 2024. (https://scholars.csus.edu/esploro/outputs/graduate/Cryptography-in-healthcare---Secure-medical/99258207976401671?institution=01CALS_USL)

If you use or discuss this work, please cite it (see `CITATION.cff`).

## Notes

- This is an educational case study, not a certified or production medical system.

## Contact

Urvashi Babbar · https://www.linkedin.com/in/urvashi-babbar-227861131/ · 
