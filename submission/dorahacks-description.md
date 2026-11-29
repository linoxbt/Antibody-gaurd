# Antibody Guard: an immune system for AI agents, for their money and their memory, running on Reactive Network.

Built by lino / linoxbt for the Reactive Omni Buildathon. Track: Reactive Meets AI.

## The problem

AI agents hold money, pay invoices and remember what they read. One poisoned email, such as “updated bank details, pay this new address today”, can plant a lie in an agent’s memory and make it pay the attacker.

Persistent memory makes attacks persistent. An agent with signing keys can be talked into anything. Antibody Guard keeps payment signing outside the agent and shares what it learns about attackers across vaults, memory and chains.

## How it works

### Payments go through a vault

The agent never signs a payment. It can only propose one to a GuardVault on Base Sepolia or Ethereum Sepolia.

The vault checks every proposal on-chain:
- The payee is registered.
- The label matches the address.
- The payment fits the per-payee cap and daily limit.
- The proposal isn’t a duplicate.

A refusal produces an on-chain event.

### Reactive Network coordinates the response

GuardReactive runs on Reactive Lasna at `0x4d15b3af1a723d158f63f61002577e9a8b998440`. It subscribes to every watched vault and memory on Base Sepolia and Ethereum Sepolia, then acts through callbacks. The reaction loop needs no server, keeper or human intervention.

It enforces these rules:
- An unknown address presented under a trusted payee’s name is quarantined on every watched contract on both chains.
- Three refusals in ten minutes freeze the vault. Only the owner can unfreeze it.
- More than five proposals in two minutes also trigger a freeze.
- A payee change towards a known attacker is vetoed before its timelock ends.
- Scheduled payments run through Reactive’s own CRON and still pass every vault rule.
- Vaults and memories watched later are immunized against every known attacker.

### Memory keeps its source

GuardMemory records a content hash and source on-chain, with the content stored off-chain. When an attacker is learned, everything it planted becomes unusable retroactively. New writes from that source are refused.

This works in both directions. If an owner finds a poisoned source in memory and quarantines it there, GuardReactive blocks it on every vault.

### AI can restrict, but can’t pay

An LLM scores incoming messages. At a score of 80 or more, it reports the sender on-chain through a RiskOracle on Base Sepolia. GuardReactive then quarantines the address everywhere.

The model can only restrict. It never pays and never unfreezes a vault.

## Live results

These results were verified today on public testnets:

- **Payment attack:** An agent proposed payment to a never-seen address labelled as a trusted payee. The vault refused with `UnknownPayee`, and the attacker was quarantined on all 8 watched contracts across Base Sepolia and Ethereum Sepolia. Each reaction took 1 to 4 seconds from refusal to callback.
- **AI detection:** A phishing email scored 98/100. After the on-chain report, its sender was quarantined on all 8 contracts within 25 seconds, with Base Sepolia contracts updated within about 13 seconds.
- **Payee veto:** An owner tried to add a known attacker as a payee. The change was vetoed in 1 second.
- **Automatic freeze:** Three refusals in ten minutes froze the vault. The owner then unfroze it.
- **Scheduled payment:** Reactive’s CRON paid 108 seconds after scheduling, with no agent or server involved.
- **Memory protection:** An attacker’s planted entry became unusable about 13.5 seconds after the email was sent. A source flagged by the owner in memory was blocked on all 9 contracts in 14 seconds.
- **New deployments:** A newly deployed vault and memory started immune to every known attacker.
- **Reactive health check:** Healthy, with 91/91 subscriptions active and 0 reverts.

## Ways to use it

- **Live console:** https://antibody-guard-reactive.netlify.app  
  Inspect vaults, memory, attackers and where each is blocked. Follow every loop from origin → reaction → callback with timings and events. Use the AI scorer, view agent calls in the live Activity feed, or deploy your own vault from your wallet via Reown.
- **Claude custom connector, hosted MCP:** https://antibody-guard-reactive.netlify.app/mcp
- **MCP server on npm:** `npx -y antibody-guard-mcp`  
  Includes 10 read tools, plus action tools with keys.
- **TypeScript SDK:** `npm i antibody-guard`  
  Uses viem and simulates every write first.
- **Public REST API:** `/api/v1`, with OpenAPI 3.1. Check an address, recall a memory, inspect attackers and loops, or score a message.
- **CLI:** `guard`  
  Deploy a vault, set its guardian, watch contracts, manage payees, limits and schedules, propose payments, and score messages.

Install the CLI:

```sh
curl -fsSL https://antibody-guard-reactive.netlify.app/install.sh | bash
```

## Tech stack

- **Contracts:** Solidity, built and tested with Hardhat. GuardReactive, GuardVault, GuardMemory and RiskOracle. Sources verified on Sourcify.
- **Testing:** 81 contract tests plus live tests against deployed contracts.
- **Reactive infrastructure:** Reactive Network Lasna subscriptions, callbacks and CRON, connected to Base Sepolia and Ethereum Sepolia.
- **Service:** TypeScript indexer, API, AI scorer and hosted MCP on Railway.
- **Frontend and integrations:** Netlify, viem, Model Context Protocol and Reown/WalletConnect.
- **Risk model:** Qwen via Fortytwo.

## Hackathon submission

- **Track:** Reactive Meets AI
- **GitHub:** https://github.com/linoxbt/Antibody-gaurd
- **Demo video:** https://antibody-guard-demo.netlify.app/antibody-guard-demo.mp4
- **Demo length:** 2:46
- **Also playable at:** https://antibody-guard-demo.netlify.app

Fooled once. Never twice.
