---
title: OpenBao
description: Open-source fork of HashiCorp Vault — a secrets manager with KV, PKI and ACME engines.
tags:
  - glossary
---

[OpenBao](https://openbao.org) is an open-source secrets manager, forked from HashiCorp Vault (MPL-2.0) after Vault's license change. It stores and centrally manages secrets and certificates, with a KV secrets engine, a PKI/ACME secrets engine, and barrier-encrypted Raft storage. In this setup it [auto-unseals through a hardware HSM](/security/openbao-and-a-budget-hsm).
