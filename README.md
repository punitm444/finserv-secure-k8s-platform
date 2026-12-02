# Security-Hardened Kubernetes Platform for Financial Microservices

A DevOps and Cloud Engineering project demonstrating how to deploy and secure a containerized financial microservice platform on AWS using Kubernetes, Terraform, automated CI/CD, runtime security, secrets management, and monitoring.

## Project Overview

Financial applications handle sensitive information and require strong security, controlled access, reliable deployments, and continuous monitoring.

This project demonstrates a security-focused Kubernetes environment for a fictional financial services company, **FinServ Digital**.

The platform uses AWS infrastructure provisioned through Terraform and a lightweight Kubernetes cluster (K3s) to host a containerized FastAPI account service.

The implementation focuses on eight key areas:

- Infrastructure as Code using Terraform
- Kubernetes namespaces and microservices
- Network security and RBAC
- Secrets management using HashiCorp Vault
- Runtime threat detection using Falco
- CI/CD automation using Jenkins
- Container vulnerability scanning and image signing
- Monitoring and autoscaling using Prometheus, Grafana, and HPA

## Architecture

```mermaid
flowchart TB
    A[Developer] --> B[GitHub Repository]
    B --> C[Jenkins CI/CD]
    C --> D[Docker Build and Health Check]
    D --> E[Amazon ECR]
    E --> F[K3s Kubernetes on AWS EC2]

    subgraph AWS["AWS Infrastructure - Terraform"]
        G[VPC]
        H[Public and Private Subnets]
        I[Security Groups]
        G --> H
        H --> I
    end

    F --> J[FinServ Namespaces]
    J --> K[Account Service - FastAPI]

    L[HashiCorp Vault] --> K
    M[Falco Runtime Security] --> F
    N[Prometheus and Grafana] --> F
    O[Horizontal Pod Autoscaler] --> K
    P[Trivy Vulnerability Scanning] --> E
    Q[Cosign Image Signing] --> E
```

### Infrastructure Details

| Component | Implementation |
|---|---|
| Cloud Provider | AWS |
| Infrastructure as Code | Terraform |
| Region | ap-south-1 |
| Virtual Network | AWS VPC |
| VPC CIDR | 10.0.0.0/16 |
| Compute | EC2 – m7i-flex.large |
| Operating System | Ubuntu 24.04 |
| Kubernetes | K3s |
| Container Runtime | Containerd |
| Container Registry | Amazon ECR |

The infrastructure includes a VPC, public and private subnets, route tables, an Internet Gateway, security groups, and associated networking resources.

## Technology Stack

| Category | Technologies |
|---|---|
| Cloud | AWS |
| Infrastructure as Code | Terraform |
| Containerization | Docker |
| Orchestration | Kubernetes (K3s) |
| Application | Python, FastAPI |
| CI/CD | Jenkins |
| Container Registry | Amazon ECR |
| Secrets Management | HashiCorp Vault |
| Runtime Security | Falco |
| Vulnerability Scanning | Trivy |
| Image Signing | Cosign |
| Monitoring | Prometheus, Grafana |
| Autoscaling | Kubernetes HPA |
| Configuration Management | Ansible |
| Version Control | Git, GitHub |

## Implemented Features

### 1. AWS Infrastructure with Terraform

Provisioned the AWS infrastructure using Terraform to maintain infrastructure as code.

**Implemented components:**
- AWS VPC with CIDR `10.0.0.0/16`
- Public and private subnets
- Internet Gateway
- Public and private route tables
- Route table associations
- Security groups for the platform

The infrastructure was provisioned and tracked through Terraform state.

**Evidence:**
<img width="1093" height="462" alt="01-terraform-aws-infrastructure" src="https://github.com/user-attachments/assets/cd43d5c0-bf0c-4ac4-80dc-8c58735ae2b3" />

### 2. Kubernetes Namespaces and Microservices

Deployed a lightweight K3s Kubernetes cluster on an AWS EC2 instance.

Created four domain-separated namespaces:

- `finserv-accounts`
- `finserv-customers`
- `finserv-payments`
- `finserv-transactions`

The account service is implemented using FastAPI and deployed in the `finserv-accounts` namespace.

**Deployment configuration:**
- Two application replicas
- Kubernetes Deployment and ClusterIP Service
- CPU and memory requests and limits
- Container health probes
- Dedicated Kubernetes service account
- Amazon ECR image pull secret

The other three namespaces provide domain separation for the planned financial service domains.

**Evidence:**
<img width="1603" height="392" alt="02-kubernetes-namespaces-microservices" src="https://github.com/user-attachments/assets/e6e36d4a-e291-42c6-a3e8-693f4135e749" />

### 3. Network Security and RBAC

Implemented Kubernetes network isolation and role-based access control.

**NetworkPolicies:**
- Default-deny ingress and egress policies across all four FinServ namespaces.
- DNS traffic explicitly permitted.
- Specific application communication rules.
- Restricted access to the account service.

**RBAC:**

Created a namespace-scoped developer role and RoleBindings.

The developer role allows permitted read operations on resources such as:
- Pods
- Services
- ConfigMaps
- Deployments
- ReplicaSets
- Application logs

It does not grant permissions to delete pods or read Kubernetes secrets.

The access restrictions were tested to verify permitted and denied operations.

**Evidence:**
<img width="1698" height="647" alt="03-networkpolicies-rbac" src="https://github.com/user-attachments/assets/a5c9abd2-8024-417d-aeb8-b5feb767d89d" />

### 4. Secrets Management with HashiCorp Vault

Integrated HashiCorp Vault for centralized application secret storage.

**Implemented components:**
- Vault KV version 2 secrets engine.
- Account service credentials stored at `finserv/accounts`.
- Dedicated `account-service` Vault policy.
- Restricted secret access.
- Kubernetes authentication configuration.
- Vault role bound to the account-service service account in `finserv-accounts`.

Tested secret retrieval using the restricted policy and verified that access to unauthorized secret paths was denied.

**Evidence:**
<img width="814" height="419" alt="04-vault-secrets-management" src="https://github.com/user-attachments/assets/98c21b15-6ef9-48df-9c3b-fcc931613f96" />

### 5. Runtime Security with Falco

Installed Falco to monitor Kubernetes runtime activity and detect suspicious container behavior.

Configured Falco using the modern eBPF driver.

Tested runtime detection by opening an interactive shell inside the account-service container.

Falco successfully generated an event identifying:
- Shell execution
- Container name and image
- Kubernetes pod
- Namespace
- Executing process

This demonstrates runtime threat detection inside the Kubernetes environment.

**Evidence:**
<img width="1905" height="165" alt="05-falco-runtime-security" src="https://github.com/user-attachments/assets/17b1c4d6-5dcd-4d02-bb10-53c7100552b1" />

### 6. CI/CD Pipeline with Jenkins

Configured Jenkins to automate the account-service container build and deployment image publishing workflow.

**Pipeline stages:**
1. Retrieve source code from GitHub.
2. Build the Docker image.
3. Run a container health check using the `/health` endpoint.
4. Push the image to Amazon ECR.
5. Clean up the test container.

A successful pipeline execution built and pushed the `account-service-4` image to Amazon ECR.

**Evidence:**
<img width="1145" height="811" alt="06-jenkins-cicd-success" src="https://github.com/user-attachments/assets/da5325a2-c190-4283-9705-02d8de5a9ffd" />

### 7. Container Security – Trivy and Cosign

Implemented container image security checks using Trivy and Cosign.

**Trivy – Vulnerability Scanning**

Used Trivy to scan the account-service container image for known vulnerabilities.

The updated `account-service-4` image scan reported 53 HIGH-severity findings in its Debian 13.8 base image.

These findings were identified for visibility and further remediation; the image was not vulnerability-free.

**Cosign – Image Signing and Verification**

Used Cosign to sign a container image using a key pair and verify its signature using the corresponding public key.

Successfully verified the `account-service-3` image signature.

The verification confirmed:
- Signature validation against the public key.
- Image digest validation.
- Transparency log verification.

**Evidence – Trivy:**
<img width="1586" height="630" alt="07-trivy-vulnerability-scan" src="https://github.com/user-attachments/assets/8b08006d-1e97-4281-b601-5f80f25cc584" />

**Evidence – Cosign:**
<img width="1895" height="282" alt="07-cosign-image-verification" src="https://github.com/user-attachments/assets/bc474842-b3a8-43bf-9c79-f4b07e3acbcd" />

### 8. Monitoring and Autoscaling

Implemented Kubernetes monitoring and horizontal pod autoscaling.

**Prometheus and Grafana:**
- Installed the kube-prometheus-stack using Helm.
- Configured Prometheus to collect Kubernetes metrics.
- Used Grafana to visualize cluster resource utilization.
- Monitored CPU, memory, namespaces, and workloads.

**Horizontal Pod Autoscaler (HPA):**

Configured the account-service HPA with:

| Setting | Value |
|---|---|
| Minimum Replicas | 2 |
| Maximum Replicas | 10 |
| CPU Utilization Target | 70% |

Performed a load test to demonstrate autoscaling.

The application scaled from two replicas to five replicas under increased CPU load and returned to two replicas after the load was removed.

**Evidence – Grafana:**
<img width="1836" height="765" alt="08-grafana-kubernetes-monitoring" src="https://github.com/user-attachments/assets/e12fffd5-61b5-4af7-82df-7206b77b13f6" />

**Evidence – HPA Scale-Up:**
<img width="1304" height="259" alt="09-kubernetes-autoscaling-high-cpu" src="https://github.com/user-attachments/assets/17e3ddde-4fc1-46a5-b172-6a629b6d4a21" />

**Evidence – HPA Scale-Down:**
<img width="1257" height="163" alt="09-kubernetes-autoscaling-low-cpu" src="https://github.com/user-attachments/assets/6ee9e348-2a2d-40a9-9803-fb21afcc7074" />

## Project Documentation

Additional documentation is available in the `docs/` directory:

| Document | Description |
|---|---|
| `PCI-DSS-MAPPING.md` | Maps selected PCI-DSS requirements to implemented project controls |
| `INCIDENT-RESPONSE.md` | Incident identification, investigation, containment, and recovery procedures |
| `DEVELOPER-ONBOARDING.md` | Project overview, technologies, commands, and developer setup |

## Repository Structure

```text
finserv-secure-k8s-platform/
│
├── ansible/
│
├── docs/
│   ├── PCI-DSS-MAPPING.md
│   ├── INCIDENT-RESPONSE.md
│   ├── DEVELOPER-ONBOARDING.md
│   └── screenshots/
│       ├── 01-terraform-aws-infrastructure.png
│       ├── 02-kubernetes-namespaces-microservices.png
│       ├── 03-networkpolicies-rbac.png
│       ├── 04-vault-secrets-management.png
│       ├── 05-falco-runtime-security.png
│       ├── 06-jenkins-cicd-success.png
│       ├── 07-trivy-vulnerability-scan.png
│       ├── 07-cosign-image-verification.png
│       ├── 08-grafana-kubernetes-monitoring.png
│       ├── 09-kubernetes-autoscaling-high-cpu.png
│       └── 09-kubernetes-autoscaling-low-cpu.png
│
├── kubernetes/
├── services/
│   └── account-service/
│
├── terraform/
│   └── environments/
│       └── dev/
│
├── Jenkinsfile
└── README.md
```

## Key Learning Outcomes

Through this project, I gained practical experience in:

- Provisioning AWS infrastructure using Terraform.
- Deploying and managing Kubernetes workloads.
- Implementing namespace isolation and least-privilege RBAC.
- Configuring Kubernetes NetworkPolicies.
- Managing application secrets with HashiCorp Vault.
- Monitoring runtime activity with Falco.
- Building CI/CD pipelines using Jenkins.
- Scanning container images with Trivy.
- Signing and verifying container images with Cosign.
- Monitoring Kubernetes workloads with Prometheus and Grafana.
- Configuring and testing Kubernetes HPA autoscaling.

## Limitations and Scope

This project is an educational proof of concept and is not a production-ready financial platform.

- The Kubernetes cluster uses a single-node K3s deployment on EC2, not a highly available managed EKS cluster.
- Only the account-service microservice is implemented and deployed; the other three namespaces provide domain separation.
- Vault was operated in development mode with in-memory storage. Automatic Vault Agent secret injection into the running application was not completed.
- Trivy scanning was performed manually and was not integrated into the Jenkins pipeline.
- Cosign signing and verification were demonstrated on `account-service-3`; the Jenkins pipeline's latest `account-service-4` image was not the image verified in that demonstration.
- Monitoring focuses on Kubernetes metrics through Prometheus and Grafana.

The project does not establish PCI-DSS compliance or certification.

## Conclusion

This project demonstrates the practical implementation of a security-focused Kubernetes environment on AWS.

It brings together Infrastructure as Code, container orchestration, network isolation, access control, secrets management, runtime security, CI/CD, container image security, observability, and autoscaling.

The implementation provided hands-on experience with the tools and practices used in modern Cloud and DevOps engineering.

---

**Project:** Security-Hardened Kubernetes Platform for Financial Microservices  
**Domain:** Cloud Computing | DevOps | Kubernetes Security  
**Repository:** [finserv-secure-k8s-platform](https://github.com/punitm444/finserv-secure-k8s-platform)
