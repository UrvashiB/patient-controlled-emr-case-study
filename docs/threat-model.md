# Threat Model

A short, honest threat model written after the fact. It helps explain both what the design protects and where it falls short.

## What is being protected

- Patient medical history, diagnoses, allergies, and medications
- Patient identity and contact details
- Integrity of clinical records
- Records of who accessed what

## Who might attack

| Actor | Goal |
|---|---|
| External attacker | Steal data from the database or intercept traffic |
| Curious insider (e.g., staff member) | View records without a legitimate need |
| Compromised account | Abuse a valid doctor or nurse login |
| Malicious or careless administrator | Read or alter data outside their role |

## What the design is meant to do

| Threat | Intended mitigation |
|---|---|
| Database theft | Sensitive fields stored encrypted |
| Unauthorized viewing | Patient consent plus role-based access control |
| Hidden access | Audit trail of requests and views |
| Tampering with history | Patients cannot edit clinical entries; changes only via authorized providers |

## Assumptions

- Users keep their credentials safe.
- The application server is trusted. **This is the weakest assumption**: if the server can decrypt data on a patient's behalf, a compromised server can expose data. See [Limitations](limitations.md).

## Out of scope

- Denial of service
- Physical security
- Formal compliance certification
- Network-level attacks beyond standard transport security

## Gaps I would close in a redesign

- Remove the server from the trust boundary for decryption.
- Add multi-factor authentication.
- Protect audit logs against tampering.
- Plan for quantum-resistant algorithms (see [Roadmap](roadmap.md)).
