```mermaid
sequenceDiagram
    participant A as Attacker (Marvin)
    participant D as Decryption Oracle (Bob's machine)
    
    Note over A: Intercepts target ciphertext C<br/>Wants to find plaintext M<br/>but can't submit C directly

    A->>A: Creates modified ciphertext C'<br/>by mathematically transforming C<br/>(e.g. C' = C × r^e mod N<br/>for some chosen r)
    
    A->>D: Submits C' for decryption
    D->>A: Returns M' = decryption of C'
    
    A->>A: Mathematically reverses the<br/>transformation on M' to recover<br/>original plaintext M<br/>(e.g. M = M' × r^(-1) mod N)

    Note over A: Now has original message M<br/>without ever knowing private key d
```
**Why this works:** Textbook RSA is multiplicative. If you multiply the ciphertext by r^e, the decrypted result is the original message multiplied by r. Divide by r and you have the plaintext.

**Decryption oracle examples:** Login servers, TLS error messages, any system that responds differently to valid vs invalid decryption.
