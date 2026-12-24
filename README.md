<h1 align="center">Soheib Ihaddaden</h1>
<h3 align="center">Ingénieur Réseaux & DevOps — CI/CD · Conteneurs · Cloud · Infrastructure as Code</h3>

<p align="center">
  <a href="https://linkedin.com/in/soheib-ihaddaden"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:ihaddadensoheib@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
  <a href="https://www.root-me.org/soheibihddn"><img src="https://img.shields.io/badge/Root--Me-1100%2B%20pts-000000?style=for-the-badge" alt="Root-Me"/></a>
</p>

---

### 👋 À propos

- 🎓 **Master 2 Réseaux et Systèmes Autonomes** (Bac+5, mention Bien) — Université Paris Cité
- 🏢 **7 mois chez ITRON** (architecture réseau) : outillage de diagnostic de réseaux maillés radiofréquence, CI/CD Azure DevOps, Docker, tests de non-régression
- 🔎 **Je recherche un CDI d'Ingénieur Réseaux & DevOps** — Paris / Île-de-France
- 📜 AWS Certified Solutions Architect – Associate *(en cours)*

---

### 🛠️ Stack

**Réseaux & systèmes**
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![TCP/IP](https://img.shields.io/badge/TCP%2FIP%20·%20IPv6%20·%20SNMP-555?style=flat-square)
![5G](https://img.shields.io/badge/5G%20Core-Free5GC-555?style=flat-square)
![Windows Server](https://img.shields.io/badge/Windows%20Server-0078D6?style=flat-square&logo=windows&logoColor=white)

**CI/CD**
![Azure DevOps](https://img.shields.io/badge/Azure%20DevOps-0078D7?style=flat-square&logo=azuredevops&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=flat-square&logo=jenkins&logoColor=white)
![GitLab CI](https://img.shields.io/badge/GitLab%20CI-FC6D26?style=flat-square&logo=gitlab&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

**Conteneurs & orchestration**
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Helm](https://img.shields.io/badge/Helm-0F1689?style=flat-square&logo=helm&logoColor=white)
![Argo CD](https://img.shields.io/badge/Argo%20CD-EF7B4D?style=flat-square&logo=argo&logoColor=white)

**Cloud & IaC**
![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white)
![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=flat-square&logo=ansible&logoColor=white)
![OpenStack](https://img.shields.io/badge/OpenStack-ED1944?style=flat-square&logo=openstack&logoColor=white)

**Code & supervision**
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)

---

### 🚀 Projets à la une

| Projet | Ce que ça montre | Stack |
|---|---|---|
| [**Free5GC & UERANSIM sur Kubernetes**](https://github.com/soheibihaddaden/Deploiement_Free5GC_UERANSIM_sur_Kubernetes) | Cœur 5G SA complet sur cluster Kind : enregistrement UE, session PDU, PFCP, GTP-U, NAT vers Internet | Kubernetes · Helm · Kind · Linux |
| [**App-CICD**](https://github.com/soheibihaddaden/App-CICD) | Pipeline Jenkins : build image taggée par commit → push Docker Hub → déploiement Kubernetes via Ansible | Jenkins · Docker · Ansible · K8s |
| [**api-stock-cicd**](https://github.com/soheibihaddaden/api-stock-cicd) | Pipeline CI/CD complet d'une API : lint, tests, build, scan de vulnérabilités, publication sur GHCR, staging puis production après validation manuelle, rollback automatique | GitHub Actions · Docker · Trivy · GHCR |
| [**api-snmp-jenkins-ansible**](https://github.com/soheibihaddaden/api-snmp-jenkins-ansible) | API qui lit l'état d'équipements réseau en SNMP ; pipeline Jenkins (build, tests, image Docker), déploiement Ansible en dev, staging et prod, secrets chiffrés (Vault), suivi des échecs de build | Jenkins · Ansible · FastAPI · SNMP · Docker |
| [**pipeline-gitlab-github-actions**](https://github.com/soheibihaddaden/pipeline-gitlab-github-actions) | Le même pipeline écrit avec GitLab CI et GitHub Actions : lint, matrice Python, cache, artefacts, scan Trivy, publication de l'image, déploiement avec retour arrière | GitLab CI · GitHub Actions · Docker · Trivy |
| [**infra-aws-terraform-ansible**](https://github.com/soheibihaddaden/infra-aws-terraform-ansible) | Infra AWS en code : VPC, EC2 et RDS PostgreSQL (state S3), VM configurée par Ansible (Docker, Nginx HTTPS, UFW, fail2ban) ; dev et prod depuis les mêmes fichiers, testés sans compte AWS | Terraform · Ansible · AWS · Nginx |
| [**k8s-gitops-monitoring**](https://github.com/soheibihaddaden/k8s-gitops-monitoring) | API sur Kubernetes déployée par ArgoCD (GitOps, app of apps) depuis un chart Helm ; Prometheus, dashboard Grafana et alertes si un pod tombe ; panne simulée et testée à chaque push | Kubernetes · Helm · ArgoCD · Prometheus · Grafana |
| [**MoniPod**](https://github.com/soheibihaddaden/MoniPod) | Supervision d'uptime de sites/API : worker de checks HTTP, API, tableau de bord | Flask · PostgreSQL · Nginx · Compose |
| [**simulate_network**](https://github.com/soheibihaddaden/simulate_network) | Interpréteur de topologie réseau (CLI + web) : nœuds, liens, latences, ping simulé — [démo en ligne](https://simulatenetworkgit-qsf7av5qgm9tx8bvqx8qi4.streamlit.app/) | Python · NetworkX · Streamlit · Typer |
| [**api-helpdesk**](https://github.com/soheibihaddaden/api-helpdesk) · [**api-gestion-conges**](https://github.com/soheibihaddaden/api-gestion-conges) · [**api-gestion-stock**](https://github.com/soheibihaddaden/api-gestion-stock) | API REST conteneurisées : JWT, rôles, machine à états, tests | FastAPI · PostgreSQL · Docker · pytest |

---

### 🏢 Chez ITRON *(code propriétaire)*

- **NMShell** — interpréteur de commandes Python (Prompt Toolkit) pour interroger et diagnostiquer tous les nœuds d'un réseau maillé RF en une session
- **CI/CD Azure DevOps** — build, tests, packaging et publication automatiques à chaque commit
- **Tests de non-régression** pytest + pexpect pilotant les sessions CLI, exécutés en CI
- **Docker** pour des environnements de test reproductibles · packaging **Snap / PyInstaller**
- Validation automatisée sur bancs de simulation **SIM2 / RSIM** (topologies à grande échelle)
