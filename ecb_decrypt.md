```mermaid
flowchart TD
    subgraph ECB Decryption
        C1[Ciphertext Block 1] --> D1[AES Decrypt]
        K1[Key] --> D1
        D1 --> P1[Plaintext Block 1]

        C2[Ciphertext Block 2] --> D2[AES Decrypt]
        K2[Key] --> D2
        D2 --> P2[Plaintext Block 2]

        C3[Ciphertext Block 3] --> D3[AES Decrypt]
        K3[Key] --> D3
        D3 --> P3[Plaintext Block 3]
    end
```
