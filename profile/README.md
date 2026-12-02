<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/logo-wordmark-dark.svg">
  <img src="assets/logo-wordmark-light.svg" alt="Robotelos" width="260">
</picture>

### Engineering purposeful autonomy.

An open source platform for agents that people talk to.<br>
A durable engine runs the agent, plans the work and keeps it recoverable.<br>
Host it yourself, on premises or in your own cloud.

<br>

[![License: Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-6558D3?style=flat-square)](https://github.com/robotelos/robotelos/blob/main/LICENSE)
[![Go](https://img.shields.io/badge/built%20with-Go-14B8A6?style=flat-square&logo=go&logoColor=white)](https://github.com/robotelos/robotelos)
[![PostgreSQL](https://img.shields.io/badge/state%20in-PostgreSQL-0B1020?style=flat-square&logo=postgresql&logoColor=white)](https://github.com/robotelos/robotelos)
[![Status: in development](https://img.shields.io/badge/status-in%20development-A5B4FC?style=flat-square&labelColor=0B1020)](https://github.com/robotelos/robotelos/blob/main/docs/README.md)

[**The platform**](https://github.com/robotelos/robotelos) ·
[**Documentation**](https://github.com/robotelos/robotelos/blob/main/docs/README.md) ·
[**Architecture**](https://github.com/robotelos/robotelos/blob/main/docs/architecture/README.md) ·
[**Contribute**](https://github.com/robotelos/robotelos/blob/main/CONTRIBUTING.md)

</div>

<br>

## What Robotelos is

Robotelos is a **platform**, not an agent SDK or a library. You describe what an agent can do and how it should behave: its capabilities, instructions and tools. You deploy that definition, and the engine runs it. Nobody scripts the goals. When a person talks to the agent, the platform infers the goal from their messages, plans the tasks and works toward it. Work survives failures and resumes instead of starting over.

The name joins **robotics**, the architectural inspiration, with **telos** (τέλος), the ancient Greek idea of a goal or purpose.

<br>

## What you get

<table>
<tr>
<td width="50%" valign="top">

**Goal driven work**<br>
Goals come from conversations. Goals, tasks, runs, operations and effects are recorded as structured state.

</td>
<td width="50%" valign="top">

**Durable progress**<br>
PostgreSQL holds the execution ledger, so work resumes after a restart. An unclear outcome stays `UNKNOWN` until it is reconciled.

</td>
</tr>
<tr>
<td width="50%" valign="top">

**Connected conversations**<br>
One conversation protocol for real time interaction. Start on one device, continue on another.

</td>
<td width="50%" valign="top">

**Authority you control**<br>
Version-pinned capabilities, exact approvals, and tenant isolation enforced in the database.

</td>
</tr>
<tr>
<td width="50%" valign="top">

**Yours to host**<br>
Apache-2.0. Run it on your infrastructure with your PostgreSQL, identity provider, secret store, models and tools.

</td>
<td width="50%" valign="top">

**Open contracts**<br>
A protobuf Harness contract, a Control API and a conversation protocol. Hosts and transports are replaceable.

</td>
</tr>
</table>

<br>

<div align="center">
  <img src="assets/robotelos-layers.svg" alt="Robotelos in five layers: your infrastructure, the durable engine, goals and tasks, the conversation gateway, and clients" width="560">
</div>

<br>

## Start here

| | |
|---|---|
| **Run it** | The [local stack and deployment guide](https://github.com/robotelos/robotelos/blob/main/deploy/helm/README.md) |
| **Understand it** | The [architecture and glossary](https://github.com/robotelos/robotelos/blob/main/docs/architecture/README.md) and the [product requirements](https://github.com/robotelos/robotelos/blob/main/docs/PRD.md) |
| **Build on it** | The Go SDKs, the command line interface and the MCP server in the [main repository](https://github.com/robotelos/robotelos) |
| **Help out** | The [contribution guide](https://github.com/robotelos/robotelos/blob/main/CONTRIBUTING.md) and the [open issues](https://github.com/robotelos/robotelos/issues) |
| **Report a vulnerability** | [SECURITY.md](https://github.com/robotelos/robotelos/blob/main/SECURITY.md), privately |

<br>

<div align="center">

<sub>Robotelos is under active development. Parts of the platform are prototypes or plans; the documentation says which.</sub>

</div>
