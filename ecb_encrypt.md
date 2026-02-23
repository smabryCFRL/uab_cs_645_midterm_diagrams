```mermaid
flowchart TD
    subgraph ECB Encryption
        P1[Plaintext Block 1] --> E1[AES Encrypt]
        K1[Key] --> E1
        E1 --> C1[Ciphertext Block 1]

        P2[Plaintext Block 2] --> E2[AES Encrypt]
        K2[Key] --> E2
        E2 --> C2[Ciphertext Block 2]

        P3[Plaintext Block 3] --> E3[AES Encrypt]
        K3[Key] --> E3
        E3 --> C3[Ciphertext Block 3]
    end
```
