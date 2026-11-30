# Secure File Transfer System

**Level:** Intermediate | **Role:** Network Security Engineer

This project protects a file before sending it between two Linux machines.

## Security layers
- AES-256-CBC + PBKDF2 + salt: file confidentiality.
- RSA-2048 digital signature with SHA-256: verifies the encrypted file was not changed and was signed by the holder of the sender's private key.
- SHA-256: file fingerprint comparison.
- SCP over SSH: encrypted network transfer.

> Important: AES-CBC does not authenticate ciphertext by itself. Verify the RSA signature successfully **before** decrypting. Share the AES password separately over a secure channel. Authenticate the sender's public key independently; receiving it alongside the file does not prove whose key it is.

## Lab setup
Use two Linux machines/VMs that can reach each other.

| Machine | Role | Example |
|---|---|---|
| A | Sender | `192.168.1.10` |
| B | Receiver | `192.168.1.20` |

Replace the example IP and `receiver` username in commands with your actual values. OpenSSL must be available on both machines. Machine B must have an SSH server running and reachable. The exact SSH installation/startup command varies by Linux distribution and is outside the cryptographic lab-sheet command set.

## Workflow
1. Generate sender RSA private/public keys.
2. Create the confidential file.
3. Encrypt using AES-256-CBC and PBKDF2.
4. Sign the encrypted file with the sender private key.
5. Record its SHA-256 fingerprint.
6. Transfer public key, ciphertext and signature using SCP.
7. Receiver authenticates the public key independently.
8. Receiver verifies the signature before decrypting.
9. Receiver decrypts using the separately shared AES password.
10. Compare SHA-256 fingerprints.

## Expected results
- Valid signature: `Verified OK`
- Modified ciphertext: `Verification failure`
- Correct AES password: original plaintext recovered
- Same unchanged ciphertext: matching SHA-256 digests

## Safety
Never transfer or publish `private.pem`. Never send the AES password in the same transfer as the ciphertext. Do not publish real confidential documents or credentials. SCP's SSH encryption protects the transfer session; it does not replace file-level encryption or digital signatures.

## Portfolio evidence
See `evidence/README.txt`. Interview preparation is in `INTERVIEW_QA.md`.
