```mermaid
flowchart TD
    subgraph CTR Encryption
        CTR1[Counter 0] --> E1[AES Encrypt]
        K1[Key] --> E1
        E1 --> X1[XOR]
        P1[Plaintext Block 1] --> X1
        X1 --> C1[Ciphertext Block 1]

        CTR2[Counter 1] --> E2[AES Encrypt]
        K2[Key] --> E2
        E2 --> X2[XOR]
        P2[Plaintext Block 2] --> X2
        X2 --> C2[Ciphertext Block 2]

        CTR3[Counter 2] --> E3[AES Encrypt]
        K3[Key] --> E3
        E3 --> X3[XOR]
        P3[Plaintext Block 3] --> X3
        X3 --> C3[Ciphertext Block 3]
    end
```
