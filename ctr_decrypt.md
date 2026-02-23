```mermaid
flowchart TD
    subgraph CTR Decryption
        CTR1[Counter 0] --> E1[AES Encrypt]
        K1[Key] --> E1
        E1 --> X1[XOR]
        C1[Ciphertext Block 1] --> X1
        X1 --> P1[Plaintext Block 1]

        CTR2[Counter 1] --> E2[AES Encrypt]
        K2[Key] --> E2
        E2 --> X2[XOR]
        C2[Ciphertext Block 2] --> X2
        X2 --> P2[Plaintext Block 2]

        CTR3[Counter 2] --> E3[AES Encrypt]
        K3[Key] --> E3
        E3 --> X3[XOR]
        C3[Ciphertext Block 3] --> X3
        X3 --> P3[Plaintext Block 3]
    end
```
Note: CTR decryption also uses AES **Encrypt** on the counter, NOT AES Decrypt. The XOR operation is its own inverse.
