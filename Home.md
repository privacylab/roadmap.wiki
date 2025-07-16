```mermaid
flowchart TD

1[Secure Comms]
1 ---> mp
    subgraph mp[Metadata Privacy]
    paddingk
    timing
    sender/receiver    
    end
1 ---> 1b[Quantum Encryption]
1 --> 1c[Group e2e comms]
1c --> 1ca[re-keying / large group efficiencies past MLS]

```

```mermaid
flowchart TD

2[Decentralized Identity]
2 --> 2a[Key / Identity Recovery]
2 ---> 2b[Sybil Protection / Multiple issuers]
2 --> 2c[Attestations / ZK]
```

```mermaid
flowchart TD

3[Trusted Compute]
3 --> 3a[FHE / remove trust in hardware]
3 --> 3b[Deployment / interaction + validation primitives]
3 ---> 3c[Indistingushability Obfuscation]
```