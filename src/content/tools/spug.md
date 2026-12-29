---
name: "Spug"
tagline: "Run SSH tasks on groups of Linux servers from a browser."
description: "Spug is a self-hosted dashboard for running commands, scheduling jobs, and deploying applications over SSH. It shows output by host so you can retry just the machines that failed."
category: "infra-devops"
tags: ["ssh", "servers", "automation", "deployment", "monitoring"]
models: ["self-hosted"]
license: "AGPL-3.0"
openSource: true
pricing: "free"
platforms: ["Docker", "Linux", "Web"]
website: "https://ops.spug.cc/en/"
repo: "https://github.com/openspug/spug"
docs: "https://ops.spug.cc/en/docs/install-docker/"
alternativeTo: []
added: 2026-12-29
---

Before a deployment, you might want to check disk space across a group of servers. Spug runs the check over SSH without installing an agent on each machine. If one host is offline, you can retry it from the same open session when it returns and keep the other results in view.

The dashboard also includes a browser terminal, file transfers, deployment pipelines, scheduled tasks, configuration management, monitoring, and alerts. The interface is available in English and Simplified Chinese.

**Good to know**
- You can export the host inventory as an XLSX spreadsheet. The SSH password column is left blank.
- Spug stores host private keys without application-level encryption. Use disposable hosts and keys for evaluation.
