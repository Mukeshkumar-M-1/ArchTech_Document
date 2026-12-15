# Driver Team Flowchart

```mermaid
flowchart TD
    inputs["Work Order (IWO), Customer Requirements (CR), Technical Specifications (TS)"]
    hrs["HRS"]
    syrs["SyRS"]
    fpga["FPGA"]
    team["Driver Team"]

    inputs --> hrs
    inputs --> syrs
    inputs --> fpga
    hrs <--> syrs
    syrs --> fpga

    syrs --> team
    team -.-> hrs
    team -.-> syrs
    team -.-> fpga

    team -->|Requirements analysis| drs["DRS"]
    drs --> ddd["DDD"]
    drs --> frs["FRS"]
    ddd --> frs
    frs --> fdd["FDD"]

    ddd --> code["Code"]
    fdd --> code

    drs -.-> srr["SRR"]
    ddd -.-> srr
    frs -.-> srr
    fdd -.-> srr
    code -.-> srr

    code --> testing["Testing"]
    testing --> dl["DL"]
    testing --> dum["DUM"]
    testing --> cmo["CMO Release"]
    cmo --> bundle["VDD and Bundle Preparation"]
    bundle --> srn["Release Notes (SRN)"]
```

The dotted Driver Team links represent the shared lines around HRS, SyRS, and FPGA in the sketch. Dotted arrows to SRR show which documents and code are included in the review.
