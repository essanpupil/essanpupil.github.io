# Ikhsan Noor Rosyidin

**Platform Engineer  
Tangerang Selatan, Indonesia  
[ikhsan.rosyidin@gmail.com]() | [linkedin.com/in/essanpupil](https://linkedin.com/in/essanpupil) | [github.com/essanpupil](https://github.com/essanpupil)**

## Professional Summary

Over 13 years of cross-functional experience spanning infrastructure architecture, software engineering, and cybersecurity.
Proven track record of greenfield engineering, designing fault-tolerant, multi-cloud (AWS, GCP), and on-premise ecosystems from scratch.
Leveraging a strong software engineering background to build Internal Developer Platforms (IDP) and deliver code-heavy, scalable Infrastructure as Code (IaC) solutions that drive developer self-service and accelerate engineering velocity.
Adept at enforcing rigorous security automation and implementing self-service Business Continuity Planning (BCP) across high-traffic, multi-tenant global environments.

## Technical Skills

* **Cloud & On-Premise Infrastructure:** AWS (EKS, ECS, EC2, Lambda, DynamoDB, S3, VPC, IAM), GCP (Compute Engine, GKE, Dataflow), Bare-metal/On-Premise (Ubuntu/Linux Servers).
* **Content Delivery & Caching:** AWS CloudFront, Akamai CDN, Google CDN, Varnish Cache.
* **Networking & Edge Security:** AWS WAF, GCP Cloud Armor, ngrok.
* **Containerization & Orchestration:** Kubernetes (AWS EKS, K3s), Helm, Docker.
* **Infrastructure as Code & Configuration:** Terraform, CloudFormation, Terragrunt, Ansible.
* **Reliability Engineering:** Incident Management, SLOs, SLIs, Error Budgets, Chaos Engineering (AWS FIS), Disaster Recovery (DR), High Availability Architecture, SLA Management, Opsgenie.
* **Continuous Integration & Delivery (CI/CD):** Spinnaker, ArgoCD (GitOps), GitHub Actions, GitLab CI, AWS CodePipeline, AWS CodeBuild, Jenkins.
* **Workflow Automation & RPA:** Apache Airflow, UiPath, Automated Testing (Selenium/WebDriver, pytest, unittest), Cronjobs.
* **Observability & Monitoring:** Datadog, CloudWatch, AWS X-Ray, Prometheus, Grafana, Loki, Tempo, ELK Stack, Nagios, Cacti.
* **Security & Governance:** Cloud IAM, Bitnami Sealed Secrets, AWS WAF, GCP Cloud Armor, AlienVault OSSIM.
* **Software Engineering & Backend:** Django, Flask, Ruby on Rails.
* **Scripting:** Python, Bash, SQL.
* **Databases & Storage:** PostgreSQL, MySQL, Pgcat, SkyTools, Longhorn, AWS S3, NFS.

## Professional Experience

### Ailytics (ailytics.ai) | Senior DevOps & Cloud Engineer | August 2025 – March 2026 | Singapore, Remote

*Ailytics is a growing B2B AI video analytics startup. As a Senior DevOps Engineer, I architected the critical infrastructure required to run their Kubernetes-based platform.*

* **Reliability & Hybrid Architecture:** Engineered highly available multi-environment architectures, utilizing Terraform to provision modular AWS infrastructure (EKS, RDS, ElastiCache, IAM) and Ansible to automate on-premise Kubernetes (K3s) deployments. Decreased bare-metal setup time by 50% across client servers and architected distributed block storage via Longhorn.
* **Developer Velocity & GitOps:** Authored GitHub Action workflows to enforce strict versioning and implemented ArgoCD to establish automated GitOps continuous delivery. Refactored legacy Helm charts to eliminate technical debt, reducing deployment latency by 50%.
* **Observability & Telemetry:** Built a comprehensive cloud-native observability ecosystem (Prometheus, Grafana, Loki, Tempo) to accelerate MTTR and provide deep platform visibility.
* **Cost Optimization & Performance:** Achieved a 30% reduction in database operational costs by implementing a PostgreSQL proxy solution (Pgcat) that enabled Django applications to dynamically split read/write traffic across cost-effective instances. Accelerated global content delivery and reduced application latency by implementing AWS CloudFront.
* **Security Automation:** Resolved strict client firewall constraints by deploying ngrok secure tunnels and configuring inter-node NAT via Ansible. Implemented encrypted secret management via Bitnami Sealed Secrets within Helm deployments.

### Traveloka Indonesia (traveloka.com) | Site Reliability Engineer | July 2020 – August 2025 | Jakarta, On-site

*Traveloka is Southeast Asia’s leading lifestyle superapp and a tech unicorn operating at massive enterprise scale, processing highly volatile booking traffic for millions of users.*

* **SRE Skillset Application & Reliability:** Defined and managed strict SLOs, SLIs, and Error Budgets for mission-critical travel systems. Participated in 24/7 on-call rotation utilizing robust incident management protocols to maintain strict SLAs. Designed Disaster Recovery (DR) testing modules to ensure business continuity and meet strict regional regulatory requirements.
* **Platform Engineering & CI/CD:** Upgraded the core IaC ecosystem by implementing Terragrunt and CloudFormation over 50 existing Terraform modules, driving developer self-service. Built robust automated CI/CD pipelines (AWS CodeBuild, CodePipeline, GitHub Actions) to streamline service delivery. Engineered an RPA ecosystem on AWS utilizing Windows Server and UiPath, developing fully automated backup and maintenance workflows.
* **Cost Optimization & FinOps:** Orchestrated enterprise AWS FinOps initiatives, reducing monthly compute expenditure by ~30% by architecting scalable infrastructure utilizing AWS EC2 Spot Instances and Auto Scaling Groups (ASG). Spearheaded cost optimization by debugging unexpected cost bursts and improving budget attribution.
* **Security & Compliance:** Bolstered the global security profile by deploying AWS WAF across all public-facing endpoints. Designed granular AWS IAM authorization strategies utilizing resource tagging to enforce strict least-privilege access across more than 100 multi-tenant accounts.

### Vidio Dot Com (vidio.com) | DevOps Engineer | July 2019 – July 2020 | Jakarta, On-site

*Vidio is one of Southeast Asia's premier OTT video streaming platforms, operating at massive scale and regularly handling traffic spikes exceeding 200,000 Requests Per Second during live broadcast events.*

* **Developer Experience (DevEx) & Platform:** Championed developer self-service and productivity by standardizing local Vagrant environments (reducing provisioning by ~30 minutes) and automating dedicated infrastructure for R&D prototyping. Mentored junior engineers and promoted best practices through pair programming and infrastructure code reviews.
* **Operational Excellence & CI/CD:** Architected scalable CI/CD pipelines utilizing Jenkins, Ansible, and Spinnaker to automate build, test, and deployment processes. Improved deployment automation workflows, significantly increasing release frequency while reducing rollback incidents.
* **Cost Optimization & FinOps:** Executed a complex large-scale infrastructure migration from AWS to GCP for cost reduction. Reduced cloud billing by ~30% by rightsizing Linux server workloads and engineering fault-tolerant architectures utilizing Google Compute Engine preemptible instances.
* **Performance Efficiency & Edge Delivery:** Deployed and managed multi-CDN architectures utilizing Akamai and Google CDN to support large-scale, low-latency video streaming. Maintained Varnish Cache and Thumbor image processing servers to ensure high availability during traffic surges exceeding 200,000 RPS.
* **Capacity Planning & Load Testing:** Orchestrated large-scale, automated load testing simulating massive concurrent user connections for high-profile live broadcast events, proactively mitigating infrastructure bottlenecks to ensure zero-downtime.
* **Reliability (SRE) & Observability:** Integrated Datadog with a centralized ELK stack to provide full-stack visibility. Configured complex multi-line log parsing for Ruby on Rails applications, enhancing log readability, system monitoring, and drastically reducing MTTR during incident response.
* **Security & Governance:** Implemented Google Cloud Armor to secure public web services against external threats and enforced strict geo-blocking policies.

### Aplikasi Pesan Indonesia - BBM | DevOps Engineer | November 2018 – July 2019 | Jakarta, On-site

*Aplikasi Pesan Indonesia (BBM) operated one of the most widely used messaging and digital ecosystem platforms in the country, serving tens of millions of active users.*

* **Platform Infrastructure & CI/CD:** Managed robust CI/CD pipelines using Jenkins to streamline automated code deployments to production. Authored and maintained Infrastructure as Code (IaC) utilizing Ansible across Google Cloud Platform (GCP) Virtual Machines, ensuring the underlying stability of a high-throughput messaging ecosystem.
* **Performance Efficiency & Data Engineering:** Engineered highly scalable data restoration pipelines utilizing Jenkins, Python, and GCP Dataflow to process ~9 GB of Parquet files from GCS and continuous live message streams from Google Pub/Sub directly into massive Elasticsearch clusters.
* **Observability & Documentation:** Managed a centralized ELK Stack and implemented Datadog monitoring to proactively track cluster health. Authored comprehensive, detailed technical documentation for the logging architecture to ensure seamless adoption and knowledge transfer across engineering teams.
* **Incident Response (SRE):** Authored critical incident runbooks and participated in high-stakes 24/7 on-call rotations utilizing Opsgenie. Rapidly triaged production outages, eliminating single points of failure and maintaining strict Service-Level Objectives (SLOs) for mission-critical messaging uptime.

### Jublia (jublia.com) | Software Engineer | February 2018 – November 2018 | Singapore, Remote

*Jublia is a Singapore-based event technology company that provides matchmaking and networking platforms for global B2B conferences.*

* **Software Architecture & Backend:** Engineered a custom Python application dispatcher capable of dynamically mapping URL prefixes to dedicated Flask micro-applications to support complex, multi-tenant client environments. Modernized legacy systems by porting monolithic PHP web applications to a Flask stack and executing a critical core upgrade from Python 2 to Python 3.
* **Data Engineering & Integration:** Architected automated, two-way data synchronization pipelines utilizing Python to ensure seamless real-time data integrity between Google Spreadsheets and backend MySQL databases, streamlining reporting workflows and providing an alternative, familiar interface for customers.
* **Cross-Functional Collaboration:** Partnered directly with the Customer Success team to rapidly troubleshoot and resolve platform issues, delivering fast turnaround times and significantly boosting customer satisfaction during live B2B events.
* **Operational Excellence & Testing:** Authored comprehensive `unittest` suites and automated browser tests for distributed Flask applications. Engineered robust GitLab CI pipelines to enforce automated testing logic, accelerating safe deployment cycles to production Ubuntu servers.
* **Mentorship & Leadership:** Mentored intern software engineers, providing technical guidance on Python backend development and CI/CD best practices to accelerate their onboarding and impact.

### Lewatmana Pandu Lalulintas (lewatmana.com) | Software Engineer | March 2015 – September 2017 | Jakarta, On-site

*Lewatmana was an early pioneer in smart-city traffic monitoring, processing real-time routing data and camera feeds across a distributed network spanning 5 international cities.*

* **Operational Excellence & CI/CD:** Engineered GitLab CI pipelines for automated `pytest` and headless browser testing, building custom container images for Selenium WebDriver. Standardized local workflows utilizing Vagrant, and automated routine system tasks via Bash scripting and Cronjobs.
* **Reliability & Database Scalability:** Managed PostgreSQL database replication utilizing SkyTools to successfully resolve synchronization bottlenecks. Architected robust Python ETL pipelines to ingest legacy `.xls` files into PostgreSQL, developing complex logic to accurately calculate multi-timezone time-series data and resolving critical maximum row limitations.
* **Performance Efficiency & Observability:** Executed a major framework upgrade of a core Django application (v1.2-prealpha to 1.9) and optimized complex Django ORM queries to significantly accelerate data retrieval speeds. Deployed Nagios and Cacti to monitor the performance of these distributed applications across all 5 international cities.

### Noosc Global (noosc.co.id) | IT Security Analyst | November 2012 – October 2014 | Jakarta, On-site

*Noosc Global is an Indonesian Managed Security Service Provider (MSSP) delivering enterprise-class cybersecurity and network monitoring solutions.*

* **Security Governance:** Configured and aligned enterprise security tooling to enforce and comply with strict client security policies and regulatory frameworks.
* **Operational Excelence:** Monitored and maintained the AlienVault OSSIM platform. Integrated critical log sources and network appliances like Snort, Palo Alto networks, and F5 Firewalls into a centralized monitoring ecosystem to accelerate enterprise threat detection.

## Education
### Universitas Darma Persada, Jakarta
Bachelor of Informatics Engineering
*2009 - 2015*

## Courses and Certifications

* **AWS Cloud Financial Management for Builders** | Amazon Web Services (2022)
* **Security Engineering on AWS** | Amazon Web Services (2022)
* **Red Hat Certified System Administrator (RHCSA)** | Red Hat (2014)