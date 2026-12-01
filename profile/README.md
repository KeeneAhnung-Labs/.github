# KeeneAhnung Labs 🐻

### Keene Ahnung. Guter Code.

**Berlin-born. Open-source by conviction. Engineering without the corporate theater.**

We build security, infrastructure, and developer tools with a focus on transparency, maintainability, and solid engineering.

Serious about the code. Not so serious about ourselves.

**Trust the code. Not the name.**

## Post-quantum: ML-KEM, hybrid

ML-KEM is the right choice, and we chose it from the first commit. It is the NIST
standard (FIPS 203), and the usual recommendation, which Germany's BSI also makes,
is to combine it with a classical algorithm ("hybrid") rather than replace RSA or
ECC outright. Some of the products already have part of this in place.

Where the products stand: KryptXberg has the ML-KEM-768 primitive (gated, off by
default) and the hybrid profiles defined; KryptoKumpel declares the hybrid profiles;
OpenSchild reserves the hybrid X25519+ML-KEM-768 upgrade; PostFritze is classical
for now. Each README says exactly which part is in place.

## The KeeneAhnung Labs ecosystem

| | Product | Role |
|---|---|---|
| ⛰️ | **KryptXberg** | Shared cryptographic foundation |
| 🚪 | **KryptoKumpel** | Cryptographic gateway and protocol integrations |
| 🛡️ | **OpenSchild** | Secure communications and collaboration |
| 📮 | **PostFritze** | Open-source mail infrastructure |
| 🏭 | **Werk030** | Software factory: agents do the work, people approve |
