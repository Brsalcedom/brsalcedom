<div align="center">

<a href="https://github.com/brsalcedom">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=700&size=24&duration=3000&pause=1000&color=3FB950&center=true&vCenter=true&multiline=true&width=720&height=100&lines=brsalcedom%40homelab%3A~%24+whoami;Bryan+Salcedo+%E2%80%94+DevOps+%26+Platform+Engineer+%E2%98%81%EF%B8%8F;Golden+paths+%C2%B7+GitOps+%C2%B7+IaC+%C2%B7+Kubernetes+%E2%98%B8%EF%B8%8F" alt="brsalcedom@homelab:~$ whoami" />
</a>

<br/>

<a href="https://www.linkedin.com/in/bryan-salcedo-montt/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&labelColor=0D1117" alt="LinkedIn"/></a>
<a href="https://docs.cervant.net/"><img src="https://img.shields.io/badge/Homelab_Docs-F38020?style=for-the-badge&logo=astro&logoColor=white&labelColor=0D1117" alt="Homelab Docs"/></a>
<a href="https://blog.cervant.net/"><img src="https://img.shields.io/badge/DevOps_Blog-2F81F7?style=for-the-badge&logo=hashnode&logoColor=white&labelColor=0D1117" alt="DevOps Blog"/></a>
<a href="https://brsalcedom.github.io/"><img src="https://img.shields.io/badge/Pentesting_Blog-3FB950?style=for-the-badge&logo=hackthebox&logoColor=white&labelColor=0D1117" alt="Pentesting Blog"/></a>
<a href="https://links.cervant.net/"><img src="https://img.shields.io/badge/links.cervant.net-8B949E?style=for-the-badge&logo=linktree&logoColor=white&labelColor=0D1117" alt="Links"/></a>

</div>

---

## `~/about.yaml`

```yaml
name: Bryan Salcedo
role: DevOps · Platform Engineer · CloudOps
mission: Turn infrastructure into self-service products — declarative, secure and reproducible
building:
  - An Internal Developer Platform with Backstage, CNOE and ArgoCD
  - Self-service infrastructure on AWS with Service Catalog
  - Ephemeral GitHub Actions runners on Proxmox and Kubernetes
next_stop: AWS Community Builders — Dev Tools (CI/CD, GitOps, EKS)
certifications:
  - AWS Certified Solutions Architect – Professional
  - GitHub Actions
  - GitHub Administration
  - eWPT — Web Application Penetration Tester (INE, 2023)
  - eJPT — Junior Penetration Tester (INE, 2021)
side_quest: Pentesting & bug bounty
motto: "If it's not in Git, it doesn't exist."
```

---

## 🧭 `cat ROADMAP.md`

- [x] **Hyperion** — stable K3s platform, bootstrapped by OpenTofu and run by ArgoCD
- [x] **Platform services** — secrets (Infisical), SSO (Pocket ID), private registry (zot), observability (Prometheus, Grafana, Loki)
- [x] **Supply chain** — container images gated by Trivy, with SBOM and SLSA provenance
- [ ] **Cronos** — experimental twin cluster to evaluate the alternative for every area
- [ ] **Ephemeral runners** — one job per runner, on Proxmox and on Kubernetes
- [ ] **Internal Developer Platform** — Backstage + CNOE + ArgoCD: software templates, golden paths and self-service
- [ ] **AWS self-service** — infrastructure products for teams with AWS Service Catalog
- [ ] **Homelab Resume Challenge** — the Cloud Resume Challenge, self-hosted

---

## ☸️ `kubectl config get-contexts`

Two K3s clusters with deliberately different stacks: **Hyperion** runs the apps I rely on every day, **Cronos** is where I compare alternatives without risking them. Both are declared in [homelab-iac](https://github.com/brsalcedom/homelab-iac): OpenTofu bootstraps the platform, GitOps takes over, and every change lands through a pull request.

<div align="center">

| | ☸️ **Hyperion** | 🧪 **Cronos** |
|---|---|---|
| **Purpose** | Stable platform for everyday apps | Lab to evaluate alternatives |
| **Status** | 🟢 `RUNNING` | 🟡 `PLANNED` |
| **GitOps** | ArgoCD (app-of-apps) + Image Updater | FluxCD |
| **Networking** | Cilium eBPF, no kube-proxy | Flannel |
| **Ingress** | Gateway API (Cilium) | NGINX Gateway Fabric |
| **LoadBalancer** | K3s ServiceLB | kube-vip |
| **Secrets** | Infisical operator | OpenBao + External Secrets |
| **Policy** | Kyverno | OPA Gatekeeper |
| **Storage** | Rook + Ceph 🔜 | Longhorn |
| **Observability** | Prometheus · Grafana · Loki · Alloy | Prometheus · Grafana · Loki |
| **Also running** | cert-manager · Pocket ID · zot | — |

<sub>2× Dell OptiPlex 3000 Micro (Proxmox VE cluster) · TrueNAS SCALE (ZFS, NFS, SMB) · UniFi network with VLAN segmentation · Cloudflare DNS, WAF, Access & Tunnel</sub>

</div>

<details>
<summary><b>How the layers fit together</b></summary>

```text
┌──────────────────────────────────────────────────────────────────┐
│ Apps on Hyperion            ArgoCD ← kubernetes/applications/    │
├──────────────────────────────────────────────────────────────────┤
│ K3s platform                OpenTofu                             │
│ Cilium · Gateway API · cert-manager · ArgoCD                     │
├──────────────────────────────────────────────────────────────────┤
│ Guests                      OpenTofu                             │
│ VMs (K3s node, agents) · LXC (core, apps, auth, runner, DNS)     │
├──────────────────────────────────────────────────────────────────┤
│ Proxmox VE                  manual bootstrap (user, role, token) │
└──────────────────────────────────────────────────────────────────┘
   state: Cloudflare R2 · DNS + certificates: Cloudflare
   secrets: Bitwarden Secrets Manager → Infisical
```

Full docs at **[docs.cervant.net](https://docs.cervant.net/)**.

</details>

---

## 🌟 `featured_projects`

<div align="center">

### 📰 [noticias.enlanube.dev](https://noticias.enlanube.dev)

<a href="https://github.com/enlanube-dev/noticias">
  <img width="800" src="https://raw.githubusercontent.com/enlanube-dev/noticias/master/docs/diagrams/architecture.png" alt="noticias architecture" />
</a>

<br/>

Cloud news in Spanish: official AWS announcements translated and summarized every hour, always linked to the source. **100% serverless on AWS.**
<br/>
<em>EventBridge Scheduler → Lambda → DynamoDB Streams · LLM summaries with an automatic fidelity check · S3 + CloudFront · OpenTofu with plan, approval and apply · GitHub OIDC, no long-lived keys</em>

<br/><br/>

<a href="https://noticias.enlanube.dev"><img src="https://img.shields.io/badge/noticias.enlanube.dev-FF9900?style=for-the-badge&labelColor=0D1117" alt="Site"/></a>
<a href="https://github.com/enlanube-dev/noticias"><img src="https://img.shields.io/badge/source-enlanube--dev%2Fnoticias-8B949E?style=for-the-badge&logo=github&labelColor=0D1117" alt="Source"/></a>
<a href="https://github.com/enlanube-dev/noticias/actions/workflows/infra.yml"><img src="https://github.com/enlanube-dev/noticias/actions/workflows/infra.yml/badge.svg?branch=master" alt="infra"/></a>

<br/><br/>

### 🏠 [homelab-iac](https://github.com/brsalcedom/homelab-iac)

My platform as code: Proxmox guests, the Hyperion cluster and its apps, Pi-hole records and CI on a self-hosted runner, with encrypted OpenTofu plans and state on Cloudflare R2.
<br/>
<em>OpenTofu · ArgoCD · Cilium · Gateway API · GitHub Actions · documented with Diátaxis at <a href="https://docs.cervant.net/">docs.cervant.net</a></em>

<br/><br/>

| More projects | Description | Stack |
|---|---|---|
| [**container-images**](https://github.com/brsalcedom/container-images) | Multi-arch images on Docker Hub and GHCR, published only if they pass a Trivy CVE gate. SBOM, SLSA provenance and per-image releases | Docker · Trivy · release-please |
| [**tf-modules**](https://github.com/brsalcedom/tf-modules) | Reusable Terraform / OpenTofu modules for Proxmox VMs and LXC containers | HCL |
| [**rshellz**](https://github.com/brsalcedom/rshellz) | Reverse shell payload generator for pentesting and CTFs | Bash |
| [**dotfiles**](https://github.com/brsalcedom/dotfiles) | My Arch Linux desktop configuration | Shell |

</div>

---

## 🧰 `stack.yaml`

<div align="center">

### Cloud
<img src="https://img.shields.io/badge/AWS-FF9900?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Amazon_EKS-FF9900?style=for-the-badge"/>
<img src="https://img.shields.io/badge/AWS_Lambda-FF9900?style=for-the-badge"/>
<img src="https://img.shields.io/badge/DynamoDB-4053D6?style=for-the-badge"/>
<img src="https://img.shields.io/badge/CloudFront-8C4FFF?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Google_Cloud-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white"/>
<img src="https://img.shields.io/badge/Cloudflare-F38020?style=for-the-badge&logo=cloudflare&logoColor=white"/>

### Platform, IaC & GitOps
<img src="https://img.shields.io/badge/OpenTofu-FFDA18?style=for-the-badge&logo=opentofu&logoColor=black"/>
<img src="https://img.shields.io/badge/Terraform-844FBA?style=for-the-badge&logo=terraform&logoColor=white"/>
<img src="https://img.shields.io/badge/Packer-02A8EF?style=for-the-badge&logo=packer&logoColor=white"/>
<img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white"/>
<img src="https://img.shields.io/badge/ArgoCD-EF7B4D?style=for-the-badge&logo=argo&logoColor=white"/>
<img src="https://img.shields.io/badge/FluxCD-5468FF?style=for-the-badge&logo=flux&logoColor=white"/>
<img src="https://img.shields.io/badge/Helm-0F1689?style=for-the-badge&logo=helm&logoColor=white"/>
<img src="https://img.shields.io/badge/Kustomize-326CE5?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Renovate-1A1F6C?style=for-the-badge&logo=renovate&logoColor=white"/>

### Kubernetes & Infra
<img src="https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white"/>
<img src="https://img.shields.io/badge/K3s-FFC61C?style=for-the-badge&logo=k3s&logoColor=black"/>
<img src="https://img.shields.io/badge/Cilium-F8C517?style=for-the-badge&logo=cilium&logoColor=black"/>
<img src="https://img.shields.io/badge/Proxmox-E57000?style=for-the-badge&logo=proxmox&logoColor=white"/>
<img src="https://img.shields.io/badge/TrueNAS-0095D5?style=for-the-badge&logo=truenas&logoColor=white"/>
<img src="https://img.shields.io/badge/UniFi-1F6FEB?style=for-the-badge&logo=ubiquiti&logoColor=white"/>
<img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white"/>
<img src="https://img.shields.io/badge/Rocky_Linux-10B981?style=for-the-badge&logo=rockylinux&logoColor=white"/>
<img src="https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white"/>
<img src="https://img.shields.io/badge/Pi--hole-96060C?style=for-the-badge&logo=pihole&logoColor=white"/>

### Observability & Security
<img src="https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white"/>
<img src="https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white"/>
<img src="https://img.shields.io/badge/Kyverno-1A73E8?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Trivy-1904DA?style=for-the-badge&logo=trivy&logoColor=white"/>
<img src="https://img.shields.io/badge/OpenBao-2B2B2B?style=for-the-badge&logo=openbao&logoColor=white"/>
<img src="https://img.shields.io/badge/Bitwarden-175DDC?style=for-the-badge&logo=bitwarden&logoColor=white"/>
<img src="https://img.shields.io/badge/Authentik-FD4B2D?style=for-the-badge&logo=authentik&logoColor=white"/>

### Scripting
<img src="https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white"/>
<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
<img src="https://img.shields.io/badge/PowerShell-5391FE?style=for-the-badge"/>

</div>

---

## ✍️ `cat ~/blogs.md`

- 📚 **[docs.cervant.net](https://docs.cervant.net/)** — Homelab wiki: tutorials, how-tos, reference and architecture decisions (Diátaxis, with `llms.txt` for agents).
- 🛠️ **[blog.cervant.net](https://blog.cervant.net/)** — DevOps, homelab guides, infrastructure automation, self-hosting, IoT and electronics.
- 📓 **[brsalcedom.github.io](https://brsalcedom.github.io/)** — Pentesting, security research, bug bounty writeups and network assessments.

---

<div align="center">

<sub>🔁 Built with GitOps, secured with healthy paranoia, and documented so future me doesn't suffer.</sub>

</div>
