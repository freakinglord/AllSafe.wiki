# How It Works

Your accounts are AES-256-GCM encrypted and hidden inside an ordinary PNG image using LSB steganography. To anyone who doesn't know the image is a safe, it looks like a normal picture.

```
Your accounts (JSON)
        │
        ▼
  AES-256-GCM encryption  ◄──  Master password  ──►  PBKDF2-SHA256 key derivation
        │
        ▼
  Encrypted blob
        │
        ▼
  LSB steganography  ──►  Each bit written to the least-significant bit of R/G/B channels
        │
        ▼
  Ordinary-looking PNG  (your safe)
```

**Opening a safe** reverses the process: extract LSBs → decrypt blob → parse JSON accounts.

## Security properties

| Layer | Mechanism | Purpose |
|---|---|---|
| Encryption | AES-256-GCM | Confidentiality + integrity (wrong password = auth tag failure, not garbled data) |
| Key derivation | PBKDF2-SHA256, 100 000 iterations | Brute-force resistance |
| Steganography | 1-bit LSB per R/G/B channel | Obscurity — the safe looks like a photo |
| Salt & nonce | 16-byte salt, 12-byte nonce (random per save) | Prevents rainbow tables and nonce reuse |

A 1000×1000 PNG can hide ~375 KB of encrypted data (3 bits per pixel × 1 M pixels ÷ 8).

> **Note:** Steganography adds obscurity, not cryptographic security. The actual protection comes from AES-256-GCM. Keep your master password strong.
