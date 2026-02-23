```mermaid
flowchart BT
    M1[M1] --> H1[H1 = Hash M1]
    M2[M2] --> H2[H2 = Hash M2]
    M3[M3] --> H3[H3 = Hash M3]
    M4[M4] --> H4[H4 = Hash M4]
    M5[M5] --> H5[H5 = Hash M5]
    M6[M6] --> H6[H6 = Hash M6]
    M7[M7] --> H7[H7 = Hash M7]
    M8[M8] --> H8[H8 = Hash M8]

    H1 --> H12[H12 = Hash H1+H2]
    H2 --> H12
    H3 --> H34[H34 = Hash H3+H4]
    H4 --> H34
    H5 --> H56[H56 = Hash H5+H6]
    H6 --> H56
    H7 --> H78[H78 = Hash H7+H8]
    H8 --> H78

    H12 --> H1234[H1234 = Hash H12+H34]
    H34 --> H1234
    H56 --> H5678[H5678 = Hash H56+H78]
    H78 --> H5678

    H1234 --> ROOT[Root Hash = Hash H1234+H5678]
    H5678 --> ROOT
```
4 levels: 8 leaf hashes → 4 pair hashes → 2 pair hashes → 1 root hash
