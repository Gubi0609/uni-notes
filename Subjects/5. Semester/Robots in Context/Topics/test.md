#flashcards/test

pølse::```mermaid
flowchart LR
    M[map publisher] -->|/map| S[robot_sim]
    M -->|/map| P[particle_filter]
    T[teleop] -->|/cmd_vel| S
    S -->|/odom, /scan| P
    S -.->|/ground_truth/odom, error measurement only| P
    P -->|map to odom, /pf/...| R[RViz]
```