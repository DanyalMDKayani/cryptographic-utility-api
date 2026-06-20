# MDKVA EncryptionKit — Cryptographic Utility API

**[mdkva.com/apis/encryptionkit/](https://mdkva.com/apis/encryptionkit/)**

---

## Overview

EncryptionKit is a professional-grade cryptographic utility designed to make client-side payload encryption and data privacy feel natural, lightweight, and completely autonomous. It provides a clean, dependency-free API bridging modern authenticated protocols and classical mathematical ciphers.

## Available Methods

* **`encryptAES(text, secretKey)`** / **`decryptAES(encryptedData, secretKey)`**: Provides authenticated symmetric privacy using hardware-accelerated AES-256-GCM pipelines.
* **`generateRSAKeyPair()`** / **`encryptRSA(text, publicKey)`** / **`decryptRSA(encryptedText, privateKey)`**: Manages asymmetric key generation and secure handshake operations utilizing web-safe JSON Web Key standards.
* **`hashSHA256(text)`** / **`generateHMAC(text, secret)`**: Generates one-way data integrity signatures and secure, keyed message authorization footprints.
* **`encryptShift(text, shift)`** / **`decryptShift(text, shift)`**: Implements historical alphabetic shift transformations using direct synchronous computation vectors.
* **`encryptMonoAlphabetic(text, key)`** / **`decryptMonoAlphabetic(text, key)`**: Maps characters against a pre-scrambled 26-character unique substitution alphabet array.
* **`encryptPlayfair(text, key)`** / **`decryptPlayfair(text, key)`**: Executes polygraphic digram transformations utilizing a keyword-derived $5 \times 5$ structural matrix.
* **`encryptHill(text, key)`** / **`decryptHill(text, key)`**: Conducts polygraphic algebraic matrix multiplication modulo 26 using an invertible $2 \times 2$ key.
* **`encryptVigenere(text, key)`** / **`decryptVigenere(text, key)`**: Applies polyalphabetic cyclic shifting states across a dynamic, repetitive keyword index landscape.
* **`encryptRC4(text, key)`** / **`decryptRC4(hexStr, key)`**: Runs a byte-oriented symmetric stream scheduling state machine executing bitwise exclusive-OR tasks.
* **`encryptBlockFeistel(text, keyNum)`** / **`decryptBlockFeistel(hexStr, keyNum)`**: Processes chunks in strict multi-round block boundaries using a 16-bit integer key network.

## Technical Standards

* **Dependency-Free**: A lightweight utility that operates purely on native primitives without external library bloat or security vulnerabilities.
* **Web & Capacitor Native**: Fully optimized for client-side execution threads inside standard browser runtimes and Android WebView containers.
* **Hardware Accelerated**: Automatically directs advanced production symmetric and asymmetric blocks right onto device-level security modules using `window.crypto.subtle`.
* **Algorithmic Integrity**: Protects text array boundaries and handles underlying array buffers smoothly to ensure processed strings never suffer data corruption.

## Support & Inquiry

For inquiries and feedback, please reach out via:

* Official Site: **[MDKVA.com](https://mdkva.com/)**
* Direct Email: **[Danyal@MDKVA.com](mailto:danyal@mdkva.com)**
* Personal Blog: **[mdkdanyal.com](https://mdkdanyal.com/)**

---

> *"Simplifying Life with Human-Centered Tech."*
> — **Danyal**