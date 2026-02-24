```mermaid
flowchart TD
    PT[64-bit Plaintext] --> IP[Initial Permutation]
    KEY[56-bit Key] --> KG[Key Schedule]
    
    IP --> R1[Round 1: Split in half. Right half scrambled with sub-key, XORed with left. Old right becomes new left.]
    KG --> |Sub-key K1| R1
    
    R1 --> R2[Round 2]
    KG --> |Sub-key K2| R2
    
    R2 --> R3[Round 3]
    KG --> |Sub-key K3| R3
    
    R3 --> DOTS[... Rounds 4-15 ...]
    
    DOTS --> R16[Round 16]
    KG --> |Sub-key K16| R16
    
    R16 --> FP[Inverse Initial Permutation]
    FP --> CT[64-bit Ciphertext]
```

**Structure:** Feistel network. Each of 16 rounds splits the block in half — right half gets scrambled with that round's 48-bit sub-key and XORed with the left half, then halves swap. Decryption is the same process with sub-keys in reverse order (K16 first, K1 last).
