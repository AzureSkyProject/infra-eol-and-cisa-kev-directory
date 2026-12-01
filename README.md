# Top 36 Enterprise Infrastructure Software EOL & CISA KEV Reference Directory

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Tracked Products](https://img.shields.io/badge/Products-36-0ea5e9.svg)](#complete-36-product-infrastructure-eol--cisa-kev-directory)
[![Release Cycles](https://img.shields.io/badge/Release%20Cycles-190-10b981.svg)](data/infrastructure-eol-cycles.csv)
[![CISA KEV Baseline](https://img.shields.io/badge/CISA%20KEV%20Baseline-19%20CVEs-dc2626.svg)](data/cisa-kev-baseline.csv)

An open, machine-readable **JSON & CSV** reference directory of **36 mission-critical enterprise infrastructure software products** spanning **190 release cycles** across **10 infrastructure categories**, paired with a curated **19-CVE CISA Known Exploited Vulnerabilities (KEV)** baseline. Curated for **Platform Engineering, SRE, Security Operations, vCISOs, and GRC** teams preparing for external audits.

- **Free Live Stack EOL & CISA KEV Checker (no signup)**: [https://tlprojectlab.xyz/lifecyclebeacon/](https://tlprojectlab.xyz/lifecyclebeacon/)
- **Interactive Web Directory (search & filter all 36 products)**: [https://tlprojectlab.xyz/lifecyclebeacon/directory/](https://tlprojectlab.xyz/lifecyclebeacon/directory/)
- **24/7 Cloud Cron Web Console & Compliance Packets**: [https://tlprojectlab.xyz/lifecyclebeacon/app/](https://tlprojectlab.xyz/lifecyclebeacon/app/)
- **Sister Open Dataset (Top 30 Cloud/SaaS SLAs, Status Feeds, AI Policies & Subprocessors)**: [AzureSkyProject/saas-sla-and-ai-policy-directory](https://github.com/AzureSkyProject/saas-sla-and-ai-policy-directory)

---

## Why Track Infrastructure EOL & CISA KEV for Audits?

Modern GRC platforms (such as Vanta and Drata) automate cloud IAM and endpoint checks, but auditors still scrutinize production databases, operating systems, Kubernetes clusters, hypervisors, edge firewalls, and language runtimes against three core compliance controls:

| Framework & Control | Audit Requirement | What This Dataset Helps You Verify |
| :--- | :--- | :--- |
| **SOC 2 Type II — CC7.1** | Detect and remediate infrastructure configuration and vulnerability exposures that could compromise security objectives. | Identifies production software cycles past vendor End-of-Life (no longer receiving security patches) and maps concrete upgrade targets. |
| **ISO/IEC 27001:2022 — Annex A 8.8** | Management of technical vulnerabilities: obtain timely information about technical vulnerabilities and take appropriate risk-treatment measures. | Cross-references software branches against official vendor support end dates and CISA KEV ransomware-exploited CVEs. |
| **CIS Controls v8 — Safeguard 2.2** | Ensure authorized software is currently supported by the vendor—or formally document approved compensating controls and retirement timelines. | Provides normalized product slugs, cycle-level EOL dates, official vendor lifecycle policies, and CSV exports ready for asset registers. |

---

## Machine-Readable Datasets

All datasets are UTF-8 encoded, MIT licensed, and generated directly from the authoritative LifecycleBeacon engine baseline (snapshot date: `2026-12-01`).

| File | Format | Records | Description & Best Use |
| :--- | :---: | :---: | :--- |
| [`data/infrastructure-eol-directory.json`](./data/infrastructure-eol-directory.json) | JSON | 36 products (190 cycles · 19 KEVs) | Complete structured schema with metadata, vendor aliases, reference legacy cycle, latest supported cycle, recommended upgrade paths, full embedded `cycles[]` arrays, `cisaKevBaseline[]`, and 1-click live audit deep links. |
| [`data/infrastructure-eol-directory.csv`](./data/infrastructure-eol-directory.csv) | CSV (UTF-8) | 36 rows | 1-to-1 flat mirror of all 36 tracked products for immediate import into Excel, Google Sheets, Vanta, or Drata custom asset registers. |
| [`data/infrastructure-eol-cycles.csv`](./data/infrastructure-eol-cycles.csv) | CSV (UTF-8) | 190 rows | Flattened `slug@cycle` lookup table (one row per release branch with `release_date`, `support_end_date`, `eol_date`, LTS flag, and matched KEV CVEs) ideal for `XLOOKUP` / `VLOOKUP` in spreadsheets and CI/CD policy checks. |
| [`data/cisa-kev-baseline.csv`](./data/cisa-kev-baseline.csv) | CSV (UTF-8) | 19 rows | Curated infrastructure CISA KEV entries with ransomware campaign indicators, affected cycles, and fixed-in-patch versions. |

### Quick Usage Examples

**Query EOL dates with `jq`:**

```bash
# List all products with Known Ransomware CISA KEV exposure history
jq -r '.products[] | select(.knownRansomwareKev == true) | "\(.slug) (\(.category)) -> \(.cisaKevBaselineCves | join(", "))"' \
  data/infrastructure-eol-directory.json

# Inspect every tracked cycle and EOL date for PostgreSQL
jq -r '.products[] | select(.slug == "postgresql") | .cycles[] | "\(.cycle)\t\(.eolDate)\t\(.status)"' \
  data/infrastructure-eol-directory.json
```

**Import into Excel / Google Sheets / Vanta / Drata:**

- Import [`data/infrastructure-eol-directory.csv`](./data/infrastructure-eol-directory.csv) for an executive stack catalog across all 36 core infrastructure technologies.
- Import [`data/infrastructure-eol-cycles.csv`](./data/infrastructure-eol-cycles.csv) as a reference sheet and join your asset inventory on `stack_key` (`<slug>@<cycle>`, e.g., `postgresql@13`, `ubuntu@20.04`, `fortios@7.0`) to flag EOL assets automatically.

---

## Coverage Breakdown by Infrastructure Category

| Category | Products | Tracked Cycles | KEV-Targeted Products | Included Products |
| :--- | :---: | :---: | :---: | :--- |
| **Databases** | 5 | 32 | 2 | PostgreSQL, MySQL, MariaDB, MongoDB, Redis |
| **Operating Systems** | 5 | 21 | 4 | Ubuntu Linux, Debian Linux, Red Hat Enterprise Linux, Rocky Linux, Windows Server |
| **Containers & Cloud** | 5 | 31 | 1 | Amazon EKS, Google Kubernetes Engine (GKE), Azure Kubernetes Service (AKS), Kubernetes, Docker Engine |
| **Virtualization & Edge** | 1 | 4 | 1 | VMware ESXi |
| **Network & Firewalls** | 2 | 11 | 2 | Fortinet FortiOS, Palo Alto PAN-OS |
| **Languages & Runtimes** | 7 | 37 | 1 | Node.js, Python, PHP, Java / OpenJDK, .NET, Go, Ruby |
| **Web & Proxy** | 3 | 11 | 2 | NGINX Open Source, Apache HTTP Server, Apache Tomcat |
| **DevOps & IaC** | 4 | 22 | 3 | HashiCorp Terraform, GitLab Self-Managed, Jenkins LTS, Grafana |
| **Messaging & Search** | 3 | 14 | 1 | RabbitMQ, Apache Kafka, Elasticsearch |
| **Security & Crypto** | 1 | 7 | 0 | OpenSSL |
| **Total** | **36** | **190** | **17** (10 Ransomware) | **100% mapped to SOC 2 CC7.1, ISO 27001 A.8.8 & CIS v8 2.2** |

---

## Complete 36-Product Infrastructure EOL & CISA KEV Directory

Click any **Audit** link to run an instant, zero-signup live check (combining live `endoflife.date` API v1 data, live CISA KEV feeds, Vanta/Drata CSV export, and SHA-256 cryptographic proof) on [LifecycleBeacon](https://tlprojectlab.xyz/lifecyclebeacon/).

| Product | Slug | Category | Reference Cycle & EOL | Recommended Upgrade Target | Cycles | CISA KEV Exposure | Official Policy & Live Audit |
| :--- | :--- | :--- | :--- | :--- | :---: | :--- | :--- |
| **PostgreSQL** | `postgresql` | Databases | `13` · 2025-11-13 (EOL) | PostgreSQL 17 (17.2) or 16 (16.6) *(EOL 2029-11-08)* | 9 | KEV (CVE-2019-9193) | [Policy](https://www.postgresql.org/support/versioning/) · [Audit `postgresql@13`](https://tlprojectlab.xyz/lifecyclebeacon/?stack=postgresql@13#checker) |
| **MySQL** | `mysql` | Databases | `8.0` · 2026-04-30 (EOL) | MySQL 8.4 LTS (8.4.3) *(EOL 2032-04-30)* | 5 | None in baseline | [Policy](https://www.oracle.com/us/support/library/lifetime-support-technology-069183.pdf) · [Audit `mysql@8.0`](https://tlprojectlab.xyz/lifecyclebeacon/?stack=mysql@8.0#checker) |
| **MariaDB** | `mariadb` | Databases | `10.6` · 2026-07-06 (EOL) | MariaDB 11.4 LTS (11.4.4) *(EOL 2029-05-29)* | 6 | None in baseline | [Policy](https://mariadb.org/about/#maintenance-policy) · [Audit `mariadb@10.6`](https://tlprojectlab.xyz/lifecyclebeacon/?stack=mariadb@10.6#checker) |
| **MongoDB** | `mongodb` | Databases | `6.0` · 2025-07-31 (EOL) | MongoDB 8.0 (8.0.3) or 7.0 (7.0.15) *(EOL 2029-10-31)* | 6 | None in baseline | [Policy](https://www.mongodb.com/legal/support-policy/lifecycles) · [Audit `mongodb@6.0`](https://tlprojectlab.xyz/lifecyclebeacon/?stack=mongodb@6.0#checker) |
| **Redis** | `redis` | Databases | `6.2` · 2024-08-31 (EOL) | Redis 7.4 (7.4.1) or 7.2 (7.2.6) *(EOL 2028-07-31)* | 6 | KEV (CVE-2022-0543) | [Policy](https://redis.io/docs/latest/operate/rs/release-notes/support-policy/) · [Audit `redis@6.2`](https://tlprojectlab.xyz/lifecyclebeacon/?stack=redis@6.2#checker) |
| **Ubuntu Linux** | `ubuntu` | Operating Systems | `20.04` · 2025-05-31 (EOL) | Ubuntu 24.04 LTS or 22.04 LTS *(EOL 2029-05-31)* | 5 | KEV · Ransomware (CVE-2024-1086) | [Policy](https://ubuntu.com/about/release-cycle) · [Audit `ubuntu@20.04`](https://tlprojectlab.xyz/lifecyclebeacon/?stack=ubuntu@20.04#checker) |
| **Debian Linux** | `debian` | Operating Systems | `11` · 2026-08-31 (EOL) | Debian 12 (Bookworm, 12.8) *(EOL 2028-06-30)* | 4 | KEV · Ransomware (CVE-2024-1086) | [Policy](https://wiki.debian.org/LTS) · [Audit `debian@11`](https://tlprojectlab.xyz/lifecyclebeacon/?stack=debian@11#checker) |
| **Red Hat Enterprise Linux** | `rhel` | Operating Systems | `7` · 2024-06-30 (EOL) | RHEL 9 (9.5) *(EOL 2032-05-31)* | 4 | KEV · Ransomware (CVE-2024-1086) | [Policy](https://access.redhat.com/support/policy/updates/errata) · [Audit `rhel@7`](https://tlprojectlab.xyz/lifecyclebeacon/?stack=rhel@7#checker) |
| **Rocky Linux** | `rocky-linux` | Operating Systems | `8` · 2029-05-31 (SUPPORTED) | Rocky Linux 9 (9.5) *(EOL 2032-05-31)* | 2 | None in baseline | [Policy](https://wiki.rockylinux.org/rocky/version/) · [Audit `rocky-linux@8`](https://tlprojectlab.xyz/lifecyclebeacon/?stack=rocky-linux@8#checker) |
| **Windows Server** | `windows-server` | Operating Systems | `2016` · 2027-01-12 (APPROACHING_EOL_90D) | Windows Server 2022 LTSC or 2025 LTSC *(EOL 2034-11-14)* | 6 | KEV · Ransomware (CVE-2020-1472) | [Policy](https://learn.microsoft.com/en-us/lifecycle/products/windows-server-2022) · [Audit `windows-server@2016`](https://tlprojectlab.xyz/lifecyclebeacon/?stack=windows-server@2016#checker) |
| **Amazon EKS** | `amazon-eks` | Containers & Cloud | `1.28` · 2025-11-26 (EOL) | Amazon EKS 1.31 *(EOL 2027-11-26)* | 7 | None in baseline | [Policy](https://docs.aws.amazon.com/eks/latest/userguide/kubernetes-versions.html) · [Audit `amazon-eks@1.28`](https://tlprojectlab.xyz/lifecyclebeacon/?stack=amazon-eks@1.28#checker) |
| **Google Kubernetes Engine (GKE)** | `google-kubernetes-engine` | Containers & Cloud | `1.28` · 2025-12-04 (EOL) | GKE 1.31 Regular/Stable Channel *(EOL 2027-10-22)* | 6 | None in baseline | [Policy](https://cloud.google.com/kubernetes-engine/docs/release-schedule) · [Audit `google-kubernetes-engine@1.28`](https://tlprojectlab.xyz/lifecyclebeacon/?stack=google-kubernetes-engine@1.28#checker) |
| **Azure Kubernetes Service (AKS)** | `azure-kubernetes-service` | Containers & Cloud | `1.28` · 2025-11-30 (EOL) | AKS 1.31 LTS *(EOL 2027-11-30)* | 6 | None in baseline | [Policy](https://learn.microsoft.com/en-us/azure/aks/supported-kubernetes-versions) · [Audit `azure-kubernetes-service@1.28`](https://tlprojectlab.xyz/lifecyclebeacon/?stack=azure-kubernetes-service@1.28#checker) |
| **Kubernetes** | `kubernetes` | Containers & Cloud | `1.29` · 2025-02-28 (EOL) | Kubernetes 1.31 / 1.32 *(EOL 2027-06-28)* | 7 | None in baseline | [Policy](https://kubernetes.io/releases/) · [Audit `kubernetes@1.29`](https://tlprojectlab.xyz/lifecyclebeacon/?stack=kubernetes@1.29#checker) |
| **VMware ESXi** | `esxi` | Virtualization & Edge | `7.0` · 2025-10-02 (EOL) | VMware ESXi 8.0 Update 3b *(EOL 2029-10-11)* | 4 | KEV · Ransomware (CVE-2024-37085, CVE-2021-21974) | [Policy](https://lifecycle.vmware.com/) · [Audit `esxi@7.0`](https://tlprojectlab.xyz/lifecyclebeacon/?stack=esxi@7.0#checker) |
| **Fortinet FortiOS** | `fortios` | Network & Firewalls | `7.0` · 2025-09-30 (EOL) | FortiOS 7.4.6 LTS or 7.6.1 *(EOL 2029-01-25)* | 5 | KEV · Ransomware (CVE-2024-21762, CVE-2023-27997, CVE-2022-40684) | [Policy](https://support.fortinet.com/Information/ProductLifeCycle.aspx) · [Audit `fortios@7.0`](https://tlprojectlab.xyz/lifecyclebeacon/?stack=fortios@7.0#checker) |
| **Palo Alto PAN-OS** | `pan-os` | Network & Firewalls | `10.2` · 2026-02-27 (EOL) | PAN-OS 11.1.5 or 11.2.4 *(EOL 2028-05-01)* | 6 | KEV · Ransomware (CVE-2024-3400, CVE-2024-0012) | [Policy](https://www.paloaltonetworks.com/services/support/end-of-life-announcements/end-of-life-summary) · [Audit `pan-os@10.2`](https://tlprojectlab.xyz/lifecyclebeacon/?stack=pan-os@10.2#checker) |
| **Node.js** | `nodejs` | Languages & Runtimes | `20` · 2026-04-30 (EOL) | Node.js 22 LTS (22.12.0) *(EOL 2027-04-30)* | 5 | None in baseline | [Policy](https://github.com/nodejs/release#release-schedule) · [Audit `nodejs@20`](https://tlprojectlab.xyz/lifecyclebeacon/?stack=nodejs@20#checker) |
| **Python** | `python` | Languages & Runtimes | `3.10` · 2026-10-31 (EOL) | Python 3.12 (3.12.8) or 3.13 (3.13.1) *(EOL 2029-10-31)* | 7 | None in baseline | [Policy](https://devguide.python.org/versions/) · [Audit `python@3.10`](https://tlprojectlab.xyz/lifecyclebeacon/?stack=python@3.10#checker) |
| **PHP** | `php` | Languages & Runtimes | `8.1` · 2025-12-31 (EOL) | PHP 8.3 (8.3.15) or 8.4 (8.4.2) *(EOL 2028-12-31)* | 6 | KEV · Ransomware (CVE-2024-4577) | [Policy](https://www.php.net/supported-versions.php) · [Audit `php@8.1`](https://tlprojectlab.xyz/lifecyclebeacon/?stack=php@8.1#checker) |
| **Java / OpenJDK** | `java` | Languages & Runtimes | `11` · 2026-09-30 (EOL) | Java 21 LTS (21.0.5) *(EOL 2031-09-30)* | 4 | None in baseline | [Policy](https://www.oracle.com/java/technologies/java-se-support-roadmap.html) · [Audit `java@11`](https://tlprojectlab.xyz/lifecyclebeacon/?stack=java@11#checker) |
| **.NET** | `dotnet` | Languages & Runtimes | `8.0` · 2026-11-10 (EOL) | .NET 10.0 LTS (10.0.1) *(EOL 2028-11-14)* | 6 | None in baseline | [Policy](https://dotnet.microsoft.com/en-us/platform/support/policy/dotnet-core) · [Audit `dotnet@8.0`](https://tlprojectlab.xyz/lifecyclebeacon/?stack=dotnet@8.0#checker) |
| **Go** | `go` | Languages & Runtimes | `1.22` · 2025-02-11 (EOL) | Go 1.23 (1.23.4) *(EOL 2027-02-15)* | 4 | None in baseline | [Policy](https://go.dev/doc/devel/release#policy) · [Audit `go@1.22`](https://tlprojectlab.xyz/lifecyclebeacon/?stack=go@1.22#checker) |
| **Ruby** | `ruby` | Languages & Runtimes | `3.2` · 2026-03-31 (EOL) | Ruby 3.3 (3.3.6) *(EOL 2027-03-31)* | 5 | None in baseline | [Policy](https://www.ruby-lang.org/en/downloads/branches/) · [Audit `ruby@3.2`](https://tlprojectlab.xyz/lifecyclebeacon/?stack=ruby@3.2#checker) |
| **NGINX Open Source** | `nginx` | Web & Proxy | `1.24` · 2024-04-23 (EOL) | NGINX 1.26 Stable (1.26.2) *(EOL 2027-04-30)* | 4 | None in baseline | [Policy](https://nginx.org/en/download.html) · [Audit `nginx@1.24`](https://tlprojectlab.xyz/lifecyclebeacon/?stack=nginx@1.24#checker) |
| **Apache HTTP Server** | `apache` | Web & Proxy | `2.2` · 2017-07-11 (EOL) | Apache HTTP Server 2.4.62+ *(EOL 2029-12-31)* | 2 | KEV · Ransomware (CVE-2021-41773) | [Policy](https://httpd.apache.org/) · [Audit `apache@2.2`](https://tlprojectlab.xyz/lifecyclebeacon/?stack=apache@2.2#checker) |
| **Docker Engine** | `docker-engine` | Containers & Cloud | `24.0` · 2024-04-30 (EOL) | Docker Engine 27.4 (27.4.0) *(EOL 2027-06-30)* | 5 | KEV (CVE-2024-21626) | [Policy](https://docs.docker.com/engine/release-notes/) · [Audit `docker-engine@24.0`](https://tlprojectlab.xyz/lifecyclebeacon/?stack=docker-engine@24.0#checker) |
| **HashiCorp Terraform** | `terraform` | DevOps & IaC | `1.8` · 2026-04-30 (EOL) | Terraform 1.9 / 1.10 (1.10.2) *(EOL 2027-11-30)* | 6 | None in baseline | [Policy](https://support.hashicorp.com/hc/en-us/articles/360021185113-Product-versions-and-end-of-life-EOL-policy) · [Audit `terraform@1.8`](https://tlprojectlab.xyz/lifecyclebeacon/?stack=terraform@1.8#checker) |
| **RabbitMQ** | `rabbitmq` | Messaging & Search | `3.12` · 2024-12-31 (EOL) | RabbitMQ 4.0 (4.0.4) or 3.13 (3.13.7) *(EOL 2027-12-31)* | 5 | None in baseline | [Policy](https://www.rabbitmq.com/release-information) · [Audit `rabbitmq@3.12`](https://tlprojectlab.xyz/lifecyclebeacon/?stack=rabbitmq@3.12#checker) |
| **Apache Kafka** | `kafka` | Messaging & Search | `3.7` · 2025-03-31 (EOL) | Apache Kafka 3.8 / 3.9 *(EOL 2027-11-05)* | 6 | KEV (CVE-2023-25194) | [Policy](https://kafka.apache.org/downloads) · [Audit `kafka@3.7`](https://tlprojectlab.xyz/lifecyclebeacon/?stack=kafka@3.7#checker) |
| **Elasticsearch** | `elasticsearch` | Messaging & Search | `7` · 2026-01-31 (EOL) | Elasticsearch 8.16+ *(EOL 2028-06-30)* | 3 | None in baseline | [Policy](https://www.elastic.co/support/eol) · [Audit `elasticsearch@7`](https://tlprojectlab.xyz/lifecyclebeacon/?stack=elasticsearch@7#checker) |
| **OpenSSL** | `openssl` | Security & Crypto | `1.1.1` · 2023-09-11 (EOL) | OpenSSL 3.0 LTS (3.0.15) or 3.4 (3.4.0) *(EOL 2027-10-22)* | 7 | None in baseline | [Policy](https://openssl-library.org/policies/releasestrat/) · [Audit `openssl@1.1.1`](https://tlprojectlab.xyz/lifecyclebeacon/?stack=openssl@1.1.1#checker) |
| **GitLab Self-Managed** | `gitlab` | DevOps & IaC | `16.11` · 2024-07-18 (EOL) | GitLab 17.6 (17.6.2) *(EOL 2027-05-21)* | 6 | KEV (CVE-2023-7028) | [Policy](https://docs.gitlab.com/ee/policy/maintenance.html) · [Audit `gitlab@16.11`](https://tlprojectlab.xyz/lifecyclebeacon/?stack=gitlab@16.11#checker) |
| **Jenkins LTS** | `jenkins` | DevOps & IaC | `2.426` · 2024-11-13 (EOL) | Jenkins 2.479.2 LTS *(EOL 2027-10-30)* | 5 | KEV · Ransomware (CVE-2024-23897) | [Policy](https://www.jenkins.io/download/lts/) · [Audit `jenkins@2.426`](https://tlprojectlab.xyz/lifecyclebeacon/?stack=jenkins@2.426#checker) |
| **Grafana** | `grafana` | DevOps & IaC | `10.4` · 2025-06-30 (EOL) | Grafana 11.4 (11.4.0) *(EOL 2027-06-03)* | 5 | KEV (CVE-2021-43798) | [Policy](https://grafana.com/docs/grafana/latest/upgrade-guide/) · [Audit `grafana@10.4`](https://tlprojectlab.xyz/lifecyclebeacon/?stack=grafana@10.4#checker) |
| **Apache Tomcat** | `tomcat` | Web & Proxy | `8.5` · 2024-03-31 (EOL) | Apache Tomcat 10.1 (10.1.34) or 9.0 (9.0.98) *(EOL 2028-09-30)* | 5 | KEV (CVE-2020-1938) | [Policy](https://tomcat.apache.org/whichversion.html) · [Audit `tomcat@8.5`](https://tlprojectlab.xyz/lifecyclebeacon/?stack=tomcat@8.5#checker) |

---

## Curated CISA KEV Infrastructure Baseline (19 High-Impact CVEs)

High-priority infrastructure vulnerabilities included in the deterministic offline fallback baseline (merged with the live [CISA KEV JSON feed](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) during live audits):

| CVE ID | Vendor & Product | Slugs | Affected Cycles | Ransomware Use | Date Added | Summary |
| :--- | :--- | :--- | :--- | :---: | :---: | :--- |
| `CVE-2024-21762` | Fortinet — FortiOS | `fortios` | `6.4`, `7.0`, `7.2`, `7.4` | **Known** | 2024-02-09 | Unauthenticated SSL VPN out-of-bounds write allowing remote code execution. |
| `CVE-2023-27997` | Fortinet — FortiOS | `fortios` | `6.4`, `7.0`, `7.2` | **Known** | 2023-06-13 | Heap-based buffer overflow in SSL-VPN pre-authentication. |
| `CVE-2022-40684` | Fortinet — FortiOS | `fortios` | `7.0`, `7.2` | **Known** | 2022-10-11 | Administrative interface authentication bypass exploited by ransomware operators. |
| `CVE-2024-3400` | Palo Alto Networks — PAN-OS | `pan-os` | `10.2`, `11.0`, `11.1` | **Known** | 2024-04-12 | GlobalProtect command injection allowing unauthenticated root RCE. |
| `CVE-2024-0012` | Palo Alto Networks — PAN-OS | `pan-os` | `10.1`, `10.2`, `11.0`, `11.1`, `11.2` | **Known** | 2024-11-18 | Management interface authentication bypass chained for root privilege escalation. |
| `CVE-2024-37085` | VMware — ESXi | `esxi` | `7.0`, `8.0` | **Known** | 2024-07-30 | Active Directory group authentication bypass actively exploited in ESXi ransomware incidents. |
| `CVE-2021-21974` | VMware — ESXi | `esxi` | `6.5`, `6.7`, `7.0` | **Known** | 2021-11-03 | OpenSLP heap overflow exploited by ESXiArgs ransomware campaigns. |
| `CVE-2020-1472` | Microsoft — Windows Server | `windows-server` | `2012`, `2012-r2`, `2016`, `2019` | **Known** | 2021-11-03 | Netlogon cryptographic flaw allowing domain controller takeover. |
| `CVE-2024-1086` | Linux — Kernel (Ubuntu / Debian / RHEL) | `ubuntu`, `debian`, `rhel` | `18.04`, `20.04`, `9`, `10`, `11`, `7` | **Known** | 2024-05-30 | Local privilege escalation in nf_tables exploited in ransomware post-exploitation. |
| `CVE-2019-9193` | PostgreSQL — PostgreSQL | `postgresql` | `9.6`, `10`, `11` | Unknown | 2022-03-25 | Superuser COPY PROGRAM execution abused across legacy unhardened PostgreSQL deployments. |
| `CVE-2021-41773` | Apache — HTTP Server | `apache` | `2.2`, `2.4` | **Known** | 2021-11-03 | Path traversal and file disclosure in unpatched Apache HTTP Server. |
| `CVE-2020-1938` | Apache — Tomcat | `tomcat` | `8.5`, `9.0` | Unknown | 2022-03-03 | AJP connector file read and inclusion vulnerability on legacy Tomcat cycles. |
| `CVE-2023-7028` | GitLab — GitLab | `gitlab` | `16.0`, `16.11` | Unknown | 2024-05-01 | Password reset email delivery to unverified address enabling account takeover. |
| `CVE-2024-23897` | Jenkins — Jenkins | `jenkins` | `2.387`, `2.426` | **Known** | 2024-08-19 | args4j CLI parser allows unauthenticated reading of arbitrary controller files. |
| `CVE-2021-43798` | Grafana — Grafana | `grafana` | `8.5` | Unknown | 2022-01-18 | Plugin assets directory traversal allowing arbitrary file disclosure. |
| `CVE-2024-4577` | PHP — PHP | `php` | `7.4`, `8.0`, `8.1`, `8.2`, `8.3` | **Known** | 2024-06-12 | PHP-CGI argument injection exploited by TellYouThePass ransomware. |
| `CVE-2022-0543` | Debian — Redis | `redis` | `5.0`, `6.0` | Unknown | 2022-03-28 | Lua sandbox escape enabling remote code execution on legacy Redis deployments. |
| `CVE-2024-21626` | LinuxFoundation — runc (Docker Engine) | `docker-engine` | `20.10`, `23.0`, `24.0` | Unknown | 2024-02-09 | Container breakout via leaked internal file descriptor in older Docker/runc builds. |
| `CVE-2023-25194` | Apache — Kafka | `kafka` | `2.8`, `3.4` | Unknown | 2023-06-16 | JNDI injection via SASL JAAS JndiLoginModule in Kafka Connect. |

---

## Automated 24/7 EOL & CISA KEV Monitoring (Web Console & Google Sheets™)

Need continuous automated tracking across your production stack—without manual CSV maintenance?

- **Free Live Multi-Asset Stack Checker (up to 10 assets/check, no signup)**: [https://tlprojectlab.xyz/lifecyclebeacon/](https://tlprojectlab.xyz/lifecyclebeacon/)
- **Interactive Top 36 EOL & KEV Web Directory**: [https://tlprojectlab.xyz/lifecyclebeacon/directory/](https://tlprojectlab.xyz/lifecyclebeacon/directory/)
- **24/7 Web Console (Cloudflare Cron every 6h/24h, Slack/Discord/Teams alerts, compensating-control risk exception ledger, Vanta/Drata CSV & white-label printable SOC 2 / ISO 27001 / CIS 2.2 compliance packets)**: [https://tlprojectlab.xyz/lifecyclebeacon/app/](https://tlprojectlab.xyz/lifecyclebeacon/app/)
- **LifecycleBeacon for Google Sheets™**: Zero-CASA Google Sheets Editor Add-on (free tier for up to 5 assets forever, scaling up to 500 assets with preserved compensating-control sign-offs).

---

## Related Open Datasets from TLProject Lab

- **[saas-sla-and-ai-policy-directory](https://github.com/AzureSkyProject/saas-sla-and-ai-policy-directory)** — Open MIT JSON & Markdown directory of Top 30 Cloud & B2B SaaS public status feeds, SLA uptime targets, service credit claim windows, AI-training policies, and subprocessor registries.

---

*Disclaimer: Software end-of-life dates, upgrade recommendations, and CISA KEV summaries are compiled from official vendor lifecycle policies, endoflife.date, and CISA KEV for informational and engineering reference only. They do not constitute a formal CPA SOC 2 attestation opinion, ISO 27001 certification sign-off, or legal advice. Always confirm extended support entitlements (such as Ubuntu Pro ESM, RHEL ELS, or AWS EKS Extended Support) against your active vendor agreements.*

Maintained by **[TLProject Lab](https://tlprojectlab.xyz/)** (`hello@tlprojectlab.xyz`) · MIT License.
