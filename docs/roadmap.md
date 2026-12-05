# Roadmap: A Post-Quantum-Ready Redesign

Planned improvements, ordered by impact. This is a plan, not completed work.

## Phase 1: Fix the fundamentals

- Replace direct encryption with **envelope encryption** (authenticated symmetric cipher + wrapped keys).
- Define **per-recipient key wrapping** so approval and revocation are cheap and clear.
- Clarify **key custody** so the server cannot read plaintext.
- Add multi-factor authentication.

## Phase 2: Post-quantum protection

- Use standardized post-quantum key establishment (ML-KEM) in a **hybrid** mode with a classical algorithm.
- Use standardized post-quantum signatures (ML-DSA) to sign audit log entries.
- Build only on audited, maintained cryptographic libraries. **Never implement the algorithms myself.**
- Design for **crypto-agility** so algorithms can be swapped through configuration.

## Phase 3: Measure it

- Benchmark classical vs. hybrid post-quantum approaches: key and message sizes, latency, and storage overhead on realistic record sizes.
- Test how larger keys and signatures affect storage fields and API limits.
- Publish the method and the results, including the unflattering ones.

## Phase 4: Fit the healthcare ecosystem

- Align data exchange with FHIR.
- Add an emergency-access workflow with review.
- Write a clearer threat model and, ideally, get an independent review.

## Related project

A scanner that helps teams find quantum-vulnerable cryptography and size-assumption breakage in Python code.
