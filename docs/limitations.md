# Limitations and What I Would Do Differently


## 1. Encrypting data directly with a public-key algorithm

Public-key algorithms are designed for small values such as keys, not for whole records. Real systems use **envelope (hybrid) encryption**:

1. Generate a random one-time key for each record.
2. Encrypt the record with a fast, authenticated symmetric cipher (for example AES-256-GCM).
3. Encrypt (wrap) that one-time key for each authorized reader using public-key methods.

This also makes granting and revoking access much cleaner: you add or remove a wrapped key without re-encrypting the whole record.

## 2. Unclear key custody

If the server performs decryption using a patient's key, then the server must be trusted, and "patient-controlled" is only partly true. A stronger design keeps private keys with the patient (or in a protected key service) so that approval produces a key for the doctor and the server never sees plaintext.

## 3. Not quantum-resistant

The public-key algorithm used can be broken by a sufficiently large quantum computer. Medical data stays sensitive for decades, which makes it a prime target for "harvest now, decrypt later." A redesign should use standardized post-quantum algorithms, ideally in a hybrid mode with a classical one.

## 4. Evaluation was limited

A formal security review, usability study, and performance benchmarks were not completed. Claims about security should be read as design intent, not verified results.

## 5. Single point of trust for logging and administration

Administrators and the logging system sit inside the trusted boundary. Tamper-evident logs and separation of duties would reduce that risk.

## 6. Emergency access

A real system needs a well-defined break-glass process with strong justification, time limits, and prominent after-the-fact review.

## 7. Authentication

Password-only login is not enough for healthcare. Multi-factor authentication is a baseline requirement for a real deployment.

## 8. Not a compliance claim

This project considered the intent of regulations such as HIPAA and GDPR in its design. It has not been assessed against them and should not be described as compliant.
