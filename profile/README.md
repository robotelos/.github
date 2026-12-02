<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/logo-wordmark-dark.svg">
  <img src="assets/logo-wordmark-light.svg" alt="Robotelos" width="260">
</picture>

### Engineering purposeful autonomy.

An open source platform for agents that people talk to.<br>
Self-host it, on premises or in your own cloud.

<br>

[![License: Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-6558D3?style=flat-square)](https://github.com/robotelos/robotelos/blob/main/LICENSE)
[![Built with Go](https://img.shields.io/badge/built%20with-Go-14B8A6?style=flat-square&logo=go&logoColor=white)](https://github.com/robotelos/robotelos)
[![Status: in development](https://img.shields.io/badge/status-in%20development-A5B4FC?style=flat-square&labelColor=0B1020)](https://github.com/robotelos/robotelos/blob/main/docs/README.md)

[**Website**](https://robotelos.dev) ·
[**The platform**](https://github.com/robotelos/robotelos) ·
[**Documentation**](https://github.com/robotelos/robotelos/blob/main/docs/README.md) ·
[**Contribute**](https://github.com/robotelos/robotelos/blob/main/CONTRIBUTING.md)

</div>

<br>

## A platform, not an SDK

Robotelos is an open source **platform**, not an agent SDK or a library. At its core is a **durable engine** that executes agent definitions, the way a workflow engine executes workflow definitions. A definition describes what an agent can do and how it should behave: its capabilities, instructions and tools. You deploy it, and the engine runs it.

Nobody scripts the goals. When a person talks to the agent, the platform infers the goal from their messages, plans the tasks and works toward it. Work survives failures and resumes instead of starting over.

**The current focus is conversational AI:** agents that people talk to through the interfaces they already use, with the platform keeping those conversations live and the work behind them recoverable.

Because the platform owns execution, agent code stays small. You don't write retry loops, state persistence or a chat backend.

## Two parts

- The **Control Plane** manages accounts, agents, releases, fleets and deployments.
- The **Data Plane** handles execution and conversations.

## What the platform provides

- **Goal driven work.** Goals come from conversations. The system plans tasks and records goals, tasks, runs, operations, capabilities and effects as structured state.
- **Durable progress.** PostgreSQL stores the execution ledger and dispatch intent, so work resumes after a process restart. External effects have stable identities, and an unclear outcome stays `UNKNOWN` until it is reconciled.
- **Connected conversations.** The Robotelos Conversation Protocol supports real time interaction. A person can start on one device and continue on another.
- **Authority you control.** Capabilities are pinned to a version, approvals name the exact effect, and tenants are isolated in the database.
- **Kubernetes fleet management.** An operator and a fleet agent reconcile desired state for connected clusters. The Control Plane never connects into a cluster, so clusters can sit behind a firewall.

## Open source, and yours to host

Robotelos is Apache-2.0 software. You can run the whole platform yourself, and an enterprise can host it on its own infrastructure, on premises or in a private cloud, without a vendor-operated service in the path.

- **Your infrastructure.** Go services on PostgreSQL, an OpenID Connect identity provider and Kubernetes.
- **Your data.** Accounts, agents, conversations and the execution ledger stay in your databases.
- **Your credentials.** Secrets are references; values go through a one-time intake into your secret store.
- **Your models and tools.** Model providers and MCP servers are registered per account.
- **No lock-in.** The Harness contract, the Control API and the conversation protocol are open, and execution hosts and transports are replaceable.

## The name

It joins **robotics**, the architectural inspiration, with **telos** (τέλος), the ancient Greek idea of a goal or purpose. Robotics and game development have long used goal management, hierarchical task planning, behavior trees and durable execution to act reliably. Robotelos applies those ideas to AI systems that pursue a goal, adjust when circumstances change, recover after a failure and follow through. Intelligence is a capability. Purpose gives it direction.

## Start here

- [The platform repository](https://github.com/robotelos/robotelos)
- [Documentation index](https://github.com/robotelos/robotelos/blob/main/docs/README.md): what is built, what is planned
- [Architecture and glossary](https://github.com/robotelos/robotelos/blob/main/docs/architecture/README.md)
- [Contribution guide](https://github.com/robotelos/robotelos/blob/main/CONTRIBUTING.md) and [open issues](https://github.com/robotelos/robotelos/issues)
- [Reporting a vulnerability](https://github.com/robotelos/robotelos/blob/main/SECURITY.md)

<div align="center">

<sub>Robotelos is under active development. Parts of the platform are prototypes or plans; the documentation says which.</sub>

</div>
