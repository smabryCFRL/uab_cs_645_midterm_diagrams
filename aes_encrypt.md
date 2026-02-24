```mermaid
flowchart TD
    PT[128-bit Plaintext arranged as 4x4 byte grid] --> ARK0[Add Round Key 0: XOR with initial round key]
    KEY[128/192/256-bit Key] --> KE[Key Expansion: generates 11/13/15 round keys]
    KE --> |Round Key 0| ARK0

    ARK0 --> R1[Round 1]
    KE --> |Round Key 1| R1

    subgraph Each Round 1-9
        SB[1. SubBytes: swap each byte via S-box lookup]
        SB --> SR[2. ShiftRows: slide rows left by 0/1/2/3 positions]
        SR --> MC[3. MixColumns: matrix multiply each column in GF 2^8]
        MC --> ARK[4. AddRoundKey: XOR grid with round key]
    end

    R1 --> DOTS[... Rounds 2-9 ...]

    DOTS --> R10[Final Round 10: SubBytes -> ShiftRows -> AddRoundKey]
    KE --> |Round Key 10| R10

    R10 --> CT[128-bit Ciphertext]
```

**Structure:** Substitution-permutation network (not Feistel). Data is a 4x4 byte grid called the "state." Each round transforms the grid through 4 steps. The final round skips MixColumns. Round counts: AES-128 = 10, AES-192 = 12, AES-256 = 14. Decryption is everything in reverse with inverse operations.
