# Ikhsan Noor Rosyidin

**Platform Engineer**  
Tangerang Selatan, Indonesia  
[ikhsan.rosyidin@gmail.com](mailto:ikhsan.rosyidin@gmail.com) | [linkedin.com/in/essanpupil](https://linkedin.com/in/essanpupil) | [github.com/essanpupil](https://github.com/essanpupil)

---

# Professional Summary

**Platform Engineer** with 13+ years of experience spanning infrastructure architecture, software engineering, and cybersecurity. Proven track record of designing fault-tolerant ecosystems and accelerating developer velocity via IaC and GitOps automation. Adept at managing cloud based and onpremise production infrastructure, modernizing legacy architectures, and implementing unified observability to support high-traffic platforms. Driving continuous improvement through SRE culture, incident management, and blameless post-mortems.

# Technical Skills

* **Cloud & Infrastructure:** AWS (EKS, EC2, CloudFront), GCP (GCE, GKE, Cloud Run, VPC, Cloud IAM, Dataflow, Pub/Sub), On-Premise (K3s, Ubuntu/Red Hat Linux)
* **Automation & CI/CD:** Jenkins, GitHub Actions, GitLab CI, AWS CodePipeline, ArgoCD, SonarQube
* **IaC & Orchestration:** Terraform, Terragrunt, Ansible, Helm, Docker, Kubernetes
* **Observability:** Datadog, Prometheus, Grafana, Loki, Tempo, ELK Stack
* **Security & Governance:** AWS Security Hub, Amazon GuardDuty, GCP Cloud Armor, HashiCorp Vault, Bitnami Sealed Secrets, Enterprise Firewalls (Palo Alto, F5), AlienVault SIEM, AWS IAM
* **Web Servers & Edge:** Nginx, Apache, AWS WAF, GCP Cloud Armor, Akamai CDN, Varnish Cache
* **Databases & Storage:** PostgreSQL, Pgcat, MongoDB, Redis, MySQL, Longhorn, S3 / Cloud Storage
* **Software Engineering & Scripting:** Python (Django, Flask), PHP, Shell/Bash

# Professional Experience

## **Ailytics (ailytics.ai) | Senior DevOps Engineer**

August 2025 – March 2026 | Singapore, Remote

* **Reliability:** Engineered highly available deployments across AWS EKS and on-premise K3s environments to support scalable AI workloads and computer vision APIs. Authored Terraform and Ansible to orchestrate K3s across bare-metal client servers and architected distributed block storage via Longhorn.
* **Operational Excellence:** Built a cloud-native observability stack (Prometheus, Grafana, Loki, Tempo) to accelerate MTTR. Refactored legacy Helm charts and implemented ArgoCD for GitOps delivery, cutting deployment times by \~40%.
* **Performance Efficiency:** Accelerated content delivery via AWS CloudFront and optimized PostgreSQL performance using Pgcat connection poolers to ensure reliability at scale under high-concurrency traffic.
* **Security:** Bypassed strict client firewalls via ngrok secure tunnels and configured inter-node NAT. Managed encrypted secrets with Bitnami Sealed Secrets.

## **Traveloka Indonesia (traveloka.com) | Site Reliability Engineer**
July 2020 – August 2025 | Jakarta, On-site

* **Cost Optimization (FinOps):** Led AWS FinOps initiatives, cutting monthly compute costs by \~30% through scalable infrastructure utilizing EC2 Spot Instances and Auto Scaling Groups (ASG).
* **Operational Excellence:** Modernized IaC by implementing Terragrunt across 50+ Terraform modules. Built CI/CD pipelines via AWS CodeBuild and GitHub Actions, integrating SonarQube for continuous code quality inspection. Installed and configured UiPath RPA tools on Windows Server, leveraging PowerShell and Task Scheduler to orchestrate workflows.
* **Reliability:** Managed 24/7 on-call rotations for critical services in strict adherence to incident management processes. Executed blameless post-mortem activities to drive continuous systemic improvement. Designed Disaster Recovery plans and implemented Datadog for real-time monitoring.
* **Security:** Enforced strict security perimeters utilizing AWS WAF, Amazon GuardDuty, and AWS Security Hub for continuous threat detection. Strictly defined AWS IAM roles to guarantee least-privilege access across 100+ multi-tenant accounts.

## **Vidio Dot Com (vidio.com) | DevOps Engineer**
July 2019 – July 2020 | Jakarta, On-site

* **Cost Optimization:** Migrated large-scale infrastructure from AWS to GCP, reducing billing by \~30% via rightsized workloads and GCP preemptible instances.
* **Cloud Architecture & Security:** Executed massive infrastructure scaling from AWS to GCP, designing fault-tolerant architectures utilizing Google Compute Engine preemptible instances. Architected GCP networking utilizing VPC and Cloud IAM for strict access control, and enforced Google Cloud Armor WAF policies to protect public-facing endpoints.
* **Performance Efficiency:** Managed Akamai CDN, Varnish Cache, and Nginx reverse proxies for high-availability video streaming exceeding 200,000 RPS, debugging and tuning performance bottlenecks under massive load.
* **Operational Excellence:** Automated provisioning with Jenkins and Ansible. Upgraded core Apache Airflow data pipelines to Python 3\.
* **Reliability:** Integrated metrics to Datadog and logs to a centralized ELK stack for full-stack visibility. Facilitated major incident root cause analysis and blameless post-mortems, drastically reducing MTTR and avoiding recurring outages.

## **Aplikasi Pesan Indonesia \- BBM | DevOps Engineer**
November 2018 – July 2019 | Jakarta, On-site

* **Performance Efficiency:** Engineered highly scalable data restoration pipelines via Jenkins, Python, and GCP Dataflow to process continuous Pub/Sub live messaging and Parquet files into Elasticsearch.
* **Infrastructure:** Automated server provisioning using Ansible across GCP Virtual Machines to stabilize a high-throughput messaging ecosystem.
* **Observability & Reliability:** Managed ELK/Datadog monitoring for massive Elasticsearch clusters. Authored comprehensive design docs and critical runbooks, participated in 24/7 on-call rotations, and executed blameless post-mortems.

## **Jublia (jublia.com) | Software Engineer**
February 2018 – November 2018 | Singapore, Remote

* **Software Architecture:** Engineered a custom Python dispatcher for dynamic URL mapping to Flask micro-applications. Modernized and maintained monolithic PHP web applications, eventually executing a phased migration to Flask and a core Python 2 to Python 3 upgrade.
* **Data Integration:** Architected automated, two-way data synchronization pipelines in Python to ensure real-time data integrity between Google Spreadsheets and MySQL databases.
* **Testing:** Authored unittest suites and automated browser tests, enforcing logic through GitLab CI pipelines.
* **Mentorship:** Mentored engineers on Python and CI/CD best practices to improve the long-term health of the system.

## **Lewatmana Pandu Lalulintas (lewatmana.com) | Software Engineer**
March 2015 – September 2017 | Jakarta, On-site

* **Operational Excellence:** Authored pytest and Selenium browser tests, executed via GitLab CI. Automated background processes with Bash and standardized local workflows with Vagrant.
* **Database Scalability:** Resolved critical PostgreSQL maximum row limitations by changing to another field type and synchronizing the ORM table declaration, ensuring continuous traffic data ingestion without downtime.
* **Data Ingestion & ETL:** Architected Python data ingestion pipelines to automate the bulk import of legacy .xls files directly into PostgreSQL, dynamically resolving inconsistent file encodings and regional localization formats.
* Update Django application to handle multiple different timezone and handle daylight saving time.
* Configure server and django application log monitoring using nagios with plugin check_log.

## **Noosc Global (noosc.co.id) | Security Analyst**
November 2012 – October 2014 | Jakarta, On-site

* **Security:** Monitored and maintained AlienVault Open Source SIEM. Integrated logs from security and network appliances such as Snort and F5 Firewalls into the SIEM ecosystem for threat detection analysis.
* **Operational Excellence:** Configured enterprise security tooling to enforce strict client security policies and regulatory compliance.

# Education

**Universitas Darma Persada, Jakarta** Bachelor of Informatics Engineering | *2009 \- 2015*
