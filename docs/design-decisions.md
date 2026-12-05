# Design Decisions

Each entry: the choice, why, and what it cost.

## 1. Patient-controlled consent

- **Why:** Give patients visibility and authority over their own data.
- **Trade-off:** Adds friction. Emergencies need a separate, tightly audited path.

## 2. Encrypting sensitive fields before storage

- **Why:** A stolen database should not reveal readable records.
- **Trade-off:** Encrypted fields are hard to search or sort, and key handling becomes the central problem.

## 3. Public-key encryption for patient data

- **Why:** It maps naturally to "the patient's key controls access," and it avoids secretly sharing a key between parties.
- **Trade-off:** Public-key algorithms are slow and limited in the size of data they can handle, and the algorithm I chose is not quantum-resistant. Today I would use hybrid encryption: a fast symmetric cipher for the data and public-key methods only to protect the keys.

## 4. Role-based access control

- **Why:** Simple to reason about and matches how clinics are organized.
- **Trade-off:** Roles are coarse. Finer-grained rules (per record section, per time window) would be better.

## 5. Read-only clinical history for patients

- **Why:** Preserves the integrity of what clinicians documented.
- **Trade-off:** Patients cannot correct mistakes directly. A request-a-correction workflow would help.

## 6. Audit logging

- **Why:** Accountability and security monitoring.
- **Trade-off:** Logs must themselves be protected, or they can be altered.

## 7. A common web stack

- **Why:** Fast to build, widely understood, easy to demo.
- **Trade-off:** Production healthcare systems need stricter hardening, testing, and operational controls.
