---
layout: resume
title: Yinon Mitin | DevOps / Site Reliability Engineer
---

# Yinon Mitin

**DevOps / Site Reliability Engineer** · Linux · Networking · VPN Infrastructure · Reliability

Tel Aviv, IL · yinon.mitin@gmail.com · [linkedin.com/in/yinon-mitin](https://www.linkedin.com/in/yinon-mitin/) · [github.com/yinon-mitin](https://github.com/yinon-mitin)

## Summary

DevOps Engineer / SRE with **3.5 years** of commercial Python automation. Built and runs a censorship-resistant VPN platform in closed beta (**30 users, 4 nodes in 3 countries**) and is building Phoenix, its infrastructure-as-code platform, where tested Ansible roles and OpenTofu take bare VPS to hardened, Docker-ready hosts in about 8 minutes. Automated the Magento-to-Shopify migration of a catalog of almost 1,000 products, reducing manual workload by **130x**. Hands-on AWS, Kubernetes, Terraform and Helm.

## Skills

**Operating systems:** Linux (Debian/Ubuntu family, Arch family, RHEL, OpenWrt; systemd, sysctl), Windows (Active Directory), macOS  
**Programming languages:** Python, Bash; Go, C/C++, Swift (written with AI agents)  
**IaC:** Ansible (roles, playbooks, Molecule, ansible-vault, dynamic inventory), Terraform, OpenTofu, SOPS + age  
**Containers and CI/CD:** Git, Docker, Kubernetes (minikube, EKS, Yandex Managed), Helm, GitHub Actions (OIDC), GitLab CI, Jenkins  
**Cloud:** AWS (VPC, EC2, ECS Fargate, ECR, ALB, Lambda, RDS, ElastiCache, S3, IAM, Secrets Manager, CloudWatch), Cloudflare, Yandex Cloud, Hetzner  
**Networking and security:** TCP/UDP, TLS, DNS (Cloudflare, Pi-hole, AdGuard), Nginx, Caddy, UFW and ACLs, VLAN, network segmentation, Trivy, Semgrep  
**VPN and private networking:** WireGuard, NetBird, OpenVPN, Outline, Tailscale, Xray-core, Hysteria 2, Remnawave  
**Observability and reliability:** Prometheus, Grafana, CloudWatch, Uptime Kuma, Restic, backup and restore testing  
**AI-augmented engineering:** Claude Code, Codex; plan first, test-first workflow, review of agent changes, security audits

## Experience

### Independent / Self-employed — Infrastructure Engineer, VPN Platform | Feb 2023 – Present

- Built and run a censorship-resistant VPN platform in closed beta: **30 users**, **4 nodes in 3 countries**, **~500 GiB/month** of traffic.
- Kept the VPN up through state blocks of individual nodes and resources by running redundant nodes and routes.
- Built Phoenix, the pre-launch infrastructure-as-code platform: new hosts go from bare OS to hardened, Docker-ready nodes on the private network in about 8 minutes with 10 tested Ansible roles and OpenTofu.
- Cut new VPN node setup from an estimated 6–8 hours by hand to ~1h by reusing the Phoenix Ansible roles on the live network.
- Kept nodes in service through provider instability, unexpected IP changes and blocklisted CIDR ranges by moving nodes to new providers and tuning health-check alerts and the host network stack.

### Padani Jewelers — E-commerce Systems & Automation Specialist | Oct 2022 – Apr 2026

[Company website](https://padani.com/)

- Reduced manual catalog-preparation workload by **130x** across up to 1,000 SKUs, saving an estimated **80–170 hours** of manual work, with Python parsing, image-processing and validation tools.
- Helped the business launch its new Shopify website **two months ahead of plan** by turning an inconsistent Magento catalog with 4–7 images per item into standardized, validated Shopify import packages.
- Automated adding new products and collections to the online store: scheduled Python scripts on the Shopify API built import-ready packages that kept the catalog schema, formatting and structure.
- Restored head-office VPN (Check Point) and NAS access for several stores and the head office after outages and connection changes; supported users, PCs and printers in a Windows and Active Directory environment.

## Personal Projects

### AWS Minikube WordPress Platform — Terraform · Ansible · Helm · Kubernetes · AWS | 2026

[Project repository](https://github.com/yinon-mitin/aws-minikube-wordpress-platform)

- **Kubernetes platform reproducible from code**: Terraform provisions an isolated AWS VPC and a hardened EC2 host (encrypted storage, IMDSv2, scoped IAM); idempotent Ansible and Helm deploy two-replica WordPress and a MariaDB StatefulSet behind an NGINX Ingress.
- Images mirrored to Amazon ECR with automated pull-secret refresh; Prometheus, Grafana and kube-state-metrics with a provisioned dashboard; verification and cleanup scripts.

### Status Page — Terraform · AWS ECS Fargate · GitHub Actions | 2026

[Project repository](https://github.com/yinon-mitin/Status-Page)

- Bootcamp capstone: **AWS infrastructure and CI/CD** for a fork of the open-source Status-Page (the application is upstream).
- Full AWS lifecycle verified down to zero resources: guarded scripts create, release, restore-test and destroy a Terraform-built two-AZ stack (ALB, ECS Fargate web, worker and scheduler, RDS PostgreSQL and ElastiCache Redis in private subnets, VPC endpoints instead of a NAT gateway, Secrets Manager, CloudWatch); the restore test checks database contents.
- Approval-gated delivery: GitHub Actions runs tests and security scans, publishes immutable images to ECR and deploys to ECS after approval.

### Kubernetes Microservices on Yandex Cloud — Helm · Terraform · GitLab CI | 2025

[Project repository](https://github.com/yinon-mitin/Yandex-Cloud-microservices-demo)

- Deployed **11 microservices** (a fork of Google's Online Boutique) to Yandex Managed Kubernetes from GitLab CI that builds, pushes and deploys, with per-service and umbrella Helm charts and Terraform modules for VPC, IAM and the cluster.

### Phanes — Docker · Caddy · Tailscale · Restic · Make | 2024–present

[Project repository](https://github.com/yinon-mitin/Phanes)

- **About 20 self-hosted services** around Jellyfin rebuilt from the repository with Make targets that validate, pull and start them; immutable images, application state outside Git.
- Reachable only through LAN and Tailscale Caddy gateways; Uptime Kuma monitoring; encrypted Restic backups with **tested restores**, coverage widened whenever a restore came back incomplete.

### QuickPeek — Swift · Quick Look extensions · Homebrew

[Project repository](https://github.com/yinon-mitin/QuickPeek)

- Replaced over **300 MB** of separate macOS preview utilities with one **3 MB** native app that previews videos, archives, folders, SQLite databases, source code, Markdown, Android and iOS apps, torrents and more; shipped through GitHub Releases and a Homebrew tap with CI and release automation.

### Flight Above Head — C/C++ · ESP32 · GitHub Actions

[Project repository](https://github.com/yinon-mitin/flight-above-head)

- Runs unattended 24/7: LED room display of overhead flights, rocket alerts and weather on an ESP32 (chosen after trying a Raspberry Pi), keeping last-good data on API failures with bounded retry backoff and reset diagnostics; hardware built by hand, CI builds the firmware.

### ForgeFF — Swift · SwiftUI · FFmpeg · GitHub Actions

[Project repository](https://github.com/yinon-mitin/ForgeFF)

- Native macOS batch media converter: SwiftUI front end to FFmpeg with presets, a batch queue, external audio and subtitle tracks, HDR-to-SDR tone mapping through Apple VideoToolbox or FFmpeg, and a CLI for scripted conversions.
- macOS CI on every push and pull request; tag-driven releases publish a ZIP with a SHA-256 checksum that the built-in updater verifies, with the bundle identifier, before installing.

## Education

### DevOps Bootcamp — Nitzanim, Atid | 2026

- Certificate; capstone: Status Page. Hands-on Linux (including RHEL on a live system) and Windows administration (including Active Directory), networking, AWS, Kubernetes (minikube, Amazon EKS), Helm, Terraform, Ansible, CI/CD with GitHub Actions and Jenkins, monitoring and backups.

### Software Engineering — Yandex University | 2017–2020

### Information Technology & Engineering — LIT — Lyceum of Information Technologies | 2017–2020

- Specialized lyceum with an in-depth IT, engineering and programming curriculum; high school certificate.

## Languages

English — C1 · Russian — Native · Hebrew — elementary (A2), actively improving
