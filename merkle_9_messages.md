```mermaid
flowchart BT
    M1[M1] --> H1[H1]
    M2[M2] --> H2[H2]
    M3[M3] --> H3[H3]
    M4[M4] --> H4[H4]
    M5[M5] --> H5[H5]
    M6[M6] --> H6[H6]
    M7[M7] --> H7[H7]
    M8[M8] --> H8[H8]
    M9[M9] --> H9[H9]

    H1 --> H12[H12]
    H2 --> H12
    H3 --> H34[H34]
    H4 --> H34
    H5 --> H56[H56]
    H6 --> H56
    H7 --> H78[H78]
    H8 --> H78
    H9 --> H99[H99 = Hash H9+H9]
    H9 --> H99

    H12 --> H1234[H1234]
    H34 --> H1234
    H56 --> H5678[H5678]
    H78 --> H5678
    H99 --> H99up[Promoted to next level]

    H1234 --> HLEFT[Hash H1234+H5678]
    H5678 --> HLEFT
    H99up --> HRIGHT[H99 promoted again]

    HLEFT --> ROOT[Root Hash]
    HRIGHT --> ROOT
```
The 9th message has no pair, so it's either paired with itself or promoted up levels until it can pair. First 8 messages form a balanced tree. The 9th bubbles up the right side until it merges at the root.
