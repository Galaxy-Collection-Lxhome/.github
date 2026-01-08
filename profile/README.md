# 🌌 Galaxy-Collection-Lxhome

> Opinionated **Ansible Galaxy Collections** for system bootstrapping, services, Kubernetes, and security —  
> designed for **lxhome** but reusable anywhere.

<p align="center">
  <img src="https://img.shields.io/badge/IaC-Ansible-red?style=flat-square&logo=ansible" />
  <img src="https://img.shields.io/badge/Automation-First-blue?style=flat-square" />
  <img src="https://img.shields.io/badge/Scope-System%20→%20Kubernetes%20→%20Security-purple?style=flat-square" />
  <img src="https://img.shields.io/badge/Status-Active-success?style=flat-square" />
</p>

---

## 📖 Overview

**Galaxy-Collection-Lxhome** is a structured repository of **:contentReference[oaicite:0]{index=0} Galaxy collections** used to provision, configure, and secure infrastructure across the **lxhome** homelab ecosystem.

The goal of this repository is to provide:

- 🧱 **Reusable, composable collections**
- 🔁 **Idempotent & reproducible infrastructure**
- 🔐 **Security by default**
- ⚙️ **Production-grade patterns for homelabs**

Although built for **lxhome**, these collections are **generic and reusable** across:
- Homelabs
- Self-hosted platforms
- Bare metal
- VMs
- Cloud instances

---

## 🧠 Philosophy

> *Infrastructure should be versioned, reproducible, and automated.*

- No snowflake servers ❌
- Everything is code ✔
- Declarative > imperative
- Secure defaults over convenience
- Abstractions where they make sense

Think of these collections as **constructors for infrastructure** —  
you don’t reinvent the setup, you **instantiate it**.

---

## 📦 Collections Structure

```txt
galaxy-collection-lxhome/
├── system/        # Base OS configuration & hardening
├── services/      # Core infrastructure services
├── kubernetes/    # k3s / cluster-related roles
├── security/      # Security, hardening & compliance
├── networking/    # Proxies, firewalls, DNS
├── monitoring/    # Metrics, logging, observability
└── common/        # Shared roles, vars & utilities
