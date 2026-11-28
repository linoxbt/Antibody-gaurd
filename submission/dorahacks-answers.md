# DoraHacks build submission: answers (each within the form's 960-character limit)

## Track

Reactive Meets AI

## Deployed contract addresses, and which network

Network: Reactive Lasna (testnet), with Base Sepolia and Ethereum Sepolia.

Reactive Lasna
GuardReactive: 0x4d15b3af1a723d158f63f61002577e9a8b998440
Registrar: 0x840c15CDEcee420Daa3E76AdCf9736eEcd93E270

Base Sepolia
RiskOracle: 0xe067e2b0a06d6019442ec8371ee2ad407b2d322e
GuardVault: 0x114E6c7E2cD7FEeeC8D75912CF762F1FC45dC7d2
GuardVault: 0x93E156d2617881e52d58F7a5B1930eE68a1b0fAb
GuardVault: 0xB1E9467bd841CFddb906c31239e1019E8e7D7017
GuardVault: 0xB81e6E017035fDCF61fc0Ea8C7C83ee217355767
GuardVault: 0x1116777Bffec95218219bEdDceEf7b1385F95c9C
GuardVault: 0xB10969fF2075d4869d1AC08D0A7ED48B94FEC496
GuardMemory: 0xD4638E87D66E2543f305b5189318506C562e5Ef6
GuardMemory: 0x49048bf79fAE8a1E27930De4B38B0E0D03a2b152

Ethereum Sepolia
GuardVault: 0xB30CCDdd31c4e14186801D74eA45a905B7305D4b

All verified on Sourcify.

## Transaction hashes showing the full loop, from origin event to callback

All loops with explorer links: https://antibody-guard-reactive.netlify.app/app/loops

1) Unknown recipient: vault refuses, attacker quarantined (2 s)
Origin, Base Sepolia: 0xd376f5b025227f8b5d81a2bf0292df5f2408e21cc408d4c06e64e2f8a42fb35e
Reaction, Lasna: 0x424f7c597cf5e32914f0ed9232539887118e4902f95b1ec086f0b3253d1b529a
Callback, Base Sepolia: 0x9539876a8b707b137bce96925ef912e9b2e05baea93d9be0efe622acf8c82923

2) Same attacker, cross-chain (5 s)
Reaction, Lasna: 0x51b7634770d8424bc484df1e1adbe8b02af9ac3657c2512bd74b27c05d05700e
Callback, Ethereum Sepolia: 0x357484aa62ed4b5b7db745146a711415d3e62f225db41af6c5177eb6279272d2

3) AI risk report, sender quarantined (2 s)
Origin, Base Sepolia: 0x4a7506eb2070a6e43ca34d0e25de86a4c4f97f622c7118422132ca651b7150c0
Reaction, Lasna: 0x85d8a7cfbd5aa4fc23e5377af9f19ffe1fb32cbf60ae3c495d8ae0ddd39e3e51
Callback, Base Sepolia: 0x8d8635a41e95de4932562622f9ec21490d7ceea113a86affecf1b89c7ac3b3a6

## Full-loop latency, and how it was measured

Measured on-chain, from the origin transaction's block timestamp to the callback transaction's block timestamp, for every loop. The Guard service indexes Base Sepolia, Ethereum Sepolia and Lasna and links each Decision event on Lasna to its origin and its callback, so every number is public at https://antibody-guard-reactive.netlify.app/app/loops

Across 85 loops:
- Base Sepolia: median 2 s, 90% within 4 s.
- Ethereum Sepolia: median 7.5 s (12-second blocks).

End to end, live: an agent's refused payment to a never-seen address was quarantined on all 8 watched contracts within 9.5 s of sending the transaction. A phishing email went from scoring (98/100) to an on-chain report to quarantine on all 8 contracts in 25 s.

## The hardest part of building with Reactive

1. Keeping the reactive contract funded. Every lesson fans out into one callback per watched contract, and a newly watched contract is immunized with every lesson, so one attacker cost about 0.2 lREACT in a live test. I had to learn the difference between the contract's reserves on the system contract and its own balance, and top it up with depositTo.

2. Making callbacks safe. Each vault and memory accepts calls only through the callback proxy from its own GuardReactive, and the AI can only restrict. Getting that right across chains, without anything able to pay or unfreeze, took the most design work.

3. Proving the loops. Showing origin, reaction and callback with real timings meant indexing three chains with very different block times (Base Sepolia makes 5 blocks a second, Ethereum Sepolia one every 12 s) and linking each Decision on Lasna to both ends.
