# Command Guide

The OpenSSL command patterns below follow the supplied cryptography lab sheets. `scp` is the one additional transfer command approved for this project.

Replace `receiver` with the account on Machine B and `192.168.1.20` with its reachable IP address.

## A. Machine A — sender

### 1. Generate RSA keys
```bash
openssl genpkey -quiet -algorithm RSA \
  -pkeyopt rsa_keygen_bits:2048 -out private.pem

openssl pkey -in private.pem -pubout -out public.pem
```
`private.pem` is secret and stays on Machine A. `public.pem` is shared for signature verification.

### 2. Prepare the plaintext
```bash
nano confidential.txt
cat confidential.txt
```
A sample is provided in `sender/confidential.txt`.

### 3. Encrypt using AES-256-CBC
```bash
openssl enc -aes-256-cbc -pbkdf2 -salt \
  -in confidential.txt -out confidential.enc
```
Enter a strong password twice. Nothing appears while typing. Share it separately with the receiver through a secure channel.

### 4. Sign the encrypted file
```bash
openssl dgst -sha256 -sign private.pem \
  -out confidential.enc.sig confidential.enc
```
The signature covers the encrypted file, not the plaintext.

### 5. Record its SHA-256 fingerprint
```bash
openssl dgst -sha256 confidential.enc
```
Record the complete output for comparison on Machine B.

### 6. Transfer the public key
```bash
scp public.pem receiver@192.168.1.20:.
```
The receiver must independently authenticate this public key through a trusted channel.

### 7. Transfer ciphertext and signature
```bash
scp confidential.enc confidential.enc.sig \
  receiver@192.168.1.20:.
```
Do not transfer `private.pem` or the AES password.

## B. Machine B — receiver

### 8. Verify the signature BEFORE decryption
```bash
openssl dgst -sha256 -verify public.pem \
  -signature confidential.enc.sig confidential.enc
```
Expected for an unchanged file:
```text
Verified OK
```
If verification fails, do not decrypt or trust the file. Obtain a fresh copy and investigate.

### 9. Decrypt after successful verification
```bash
openssl enc -d -aes-256-cbc -pbkdf2 \
  -in confidential.enc -out received.txt
```
Enter the same AES password through the prompt.

### 10. Inspect the recovered file
```bash
cat received.txt
```

### 11. Calculate the received ciphertext fingerprint
```bash
openssl dgst -sha256 confidential.enc
```
Compare the complete digest with the sender's recorded value.

## C. Security tests

### Test 1 — ciphertext tampering
Make a backup/copy of the received ciphertext before testing. Modify the test copy, then run signature verification against that modified copy and the original signature. Expected:
```text
Verification failure
```
Restore/re-transfer the original ciphertext before proceeding.

### Test 2 — wrong AES password
Try decryption with an intentionally incorrect password, using a test copy and output filename. It should report a decryption error or produce unusable output. CBC padding errors are not a reliable integrity check; signature verification is the integrity/authenticity gate.

### Test 3 — inspect encrypted data
```bash
cat confidential.enc
```
It should not display the original readable report.

## Key-handling checklist
- [ ] Sender private key remains private.
- [ ] Receiver independently authenticates sender public key.
- [ ] AES password is shared separately and securely.
- [ ] Signature is verified before decryption.
- [ ] SHA-256 fingerprints match.
- [ ] No private keys or real passwords are committed to GitHub.
