```mermaid
flowchart LR
    subgraph Encryption
        SK1[Shared Secret Key] --> PRNG1[PRNG / Random Sequence Generator]
        PRNG1 --> KS1[Keystream]
        PT[Plaintext Stream] --> XOR1[XOR]
        KS1 --> XOR1
        XOR1 --> CT[Ciphertext Stream]
    end

    CT -->|transmitted| CT2[Ciphertext Stream]

    subgraph Decryption
        SK2[Same Shared Secret Key] --> PRNG2[PRNG / Random Sequence Generator]
        PRNG2 --> KS2[Same Keystream]
        CT2 --> XOR2[XOR]
        KS2 --> XOR2
        XOR2 --> PT2[Plaintext Stream]
    end
```
Both sides share the same secret key. The PRNG expands it into an identical keystream. Encryption XORs plaintext with keystream. Decryption XORs ciphertext with the same keystream to recover plaintext.
