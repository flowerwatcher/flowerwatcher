<div align="center">

# Shinjiro Inoue

**Local AI rigs, RAG & agent harnesses, and Rust/Python tooling.**  
*Turning personal data and specs into working systems.*

<a href="https://github.com/flowerwatcher"><img src="https://img.shields.io/badge/Location-Kanagawa%2C%20Japan-1f2937?style=flat-square" alt="Location"></a>
<a href="https://github.com/flowerwatcher"><img src="https://img.shields.io/badge/Focus-Local%20AI%20%7C%20RAG%20%7C%20MCP-0f766e?style=flat-square" alt="Focus"></a>
<a href="https://github.com/flowerwatcher"><img src="https://img.shields.io/badge/Status-Independent%20Engineering%20Lab-2563eb?style=flat-square" alt="Status"></a>

</div>

## Overview

Independent engineering workspace focused on designing, benchmarking, and operating self-hosted AI infrastructure and reliable personal automation tooling. Every project emphasizes **reproducibility**, **least-privilege security**, and **primary-source verification**.

## Core Focus Areas

| Area | What I Build & Operate |
| :--- | :--- |
| **Local AI Infrastructure** | Multi-GPU Linux workstations (AMD ROCm), local LLM serving stacks, power/thermal tuning, and reproducible benchmarking |
| **MCP & Agent Harnesses** | Read-only-by-default tool connectors (email, search, files, GitHub, web retrieval) behind unified Bearer authentication |
| **RAG & Knowledge Systems** | Hybrid document ingestion, vector indexing pipelines, and automated consistency / quality audits |
| **Systems & Tooling** | Long-running daemons, automation scripts, and data-processing pipelines in Rust, Python, and Node.js |

## Technology Stack

<p>
  <img src="https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white" alt="Rust">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js">
  <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black" alt="Linux">
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker">
  <img src="https://img.shields.io/badge/AMD%20ROCm-ED1C24?style=flat-square&logo=amd&logoColor=white" alt="AMD ROCm">
</p>

## Public Repositories

- **[gmail-reader-site](https://github.com/flowerwatcher/gmail-reader-site)** — Public project site and documentation for read-only Gmail connector integration.

## Principles

- **Least Privilege by Default** — Research and inspection connectors are strictly read-only; credentials stay isolated outside source control.
- **Verify Before Acting** — Hardware, API, and model behavior are validated against live tool outputs and primary documentation rather than assumptions.
- **Clean Architecture** — One responsibility per service, consistent configuration, and reproducible deployments.
