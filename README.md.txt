# Cloud & DevOps Internship Projects

A collection of hands-on Cloud and DevOps projects completed as part of my internship, demonstrating infrastructure automation, monitoring, self-healing systems, containerization, Kubernetes deployment, and GitOps practices.

## Projects

### Project 1: Self-Healing Infrastructure with Prometheus, Alertmanager & Ansible

**Overview:** Implemented an automated infrastructure recovery workflow that detects application failures and restores services using monitoring alerts and Ansible automation.

**Technologies:**
- AWS EC2
- Linux
- Docker Compose
- Prometheus
- Alertmanager
- Blackbox Exporter
- Node Exporter
- Python Flask
- Ansible
- NGINX

**Key Implementation:**
- Monitored application availability using Prometheus and Blackbox Exporter.
- Configured Alertmanager to trigger a Python Flask webhook.
- Integrated Ansible automation to restart failed NGINX services.
- Verified automatic recovery and successful HTTP responses.

[View Project 1 Documentation](Project-1-Self-Healing-Infrastructure/README.md)

### Project 2: GitOps-Based Kubernetes Deployment Using ArgoCD

**Overview:** Implemented a GitOps-based application deployment workflow using GitHub as the source of truth and ArgoCD for automated synchronization with Kubernetes.

**Technologies:**
- Git & GitHub
- Docker
- Docker Hub
- Kubernetes
- Minikube
- Helm
- ArgoCD
- NGINX

**Key Implementation:**
- Containerized a web application using Docker.
- Created Kubernetes deployment and service configurations using Helm.
- Integrated GitHub with ArgoCD.
- Configured automated synchronization, pruning, and self-healing.
- Demonstrated v1 to v2 application updates and Git-based rollback.

[View Project 2 Documentation](Project-2-GitOps-ArgoCD/README.md)

## Repository Structure

```text
elevate-labs-devops-internship-projects/
│
├── Project-1-Self-Healing-Infrastructure/
│   ├── README.md
│   └── project files and screenshots
│
├── Project-2-GitOps-ArgoCD/
│   ├── README.md
│   ├── application/
│   ├── helm/
│   ├── argocd/
│   └── screenshots/
│
└── README.md
```

## Learning Outcomes

- Cloud infrastructure management using AWS EC2.
- Infrastructure automation using Ansible.
- Monitoring and alerting using Prometheus and Alertmanager.
- Containerization using Docker.
- Kubernetes application deployment and management.
- Helm chart configuration.
- GitOps continuous delivery using ArgoCD.
- Git version control and rollback practices.

## Author

**M Jyothi Swaroop**

- GitHub: https://github.com/Swaroop-93
- LinkedIn: https://www.linkedin.com/in/jyothi-swaroop-makina-3a158a35b

---

**Internship Project Submission – Cloud & DevOps**
