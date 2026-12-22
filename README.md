# 🧰 Config Services

> Dépôt perso regroupant les configurations des services que j'utilise et qui tournent en production.
> Chaque dossier = un service, avec ses `docker-compose.yml`, scripts et fichiers de conf prêts à l'emploi.

<div align="center">

![Docker](https://img.shields.io/badge/Docker_Compose-2496ED?style=flat&logo=docker&logoColor=white)
![Debian](https://img.shields.io/badge/Debian-A81D33?style=flat&logo=debian&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat&logo=nginx&logoColor=white)

</div>

---

## 📦 Services présents

### 🛡️ Sécurité
| Dossier | Service | Description |
|---|---|---|
| [`wazuh/`](./wazuh) | **Wazuh** | SIEM open-source en Docker Compose (single-node et multi-node, cert creator inclus). |
| [`guacamole/`](./guacamole) | **Apache Guacamole** | Bastion SSH/RDP avec extensions, DB init, monitoring fail2ban et vérif certificats. |
| [`keycloak/`](./keycloak) | **Keycloak** | IAM/SSO avec thèmes customs et métadonnées. |
| [`sonarqube/`](./sonarqube) | **SonarQube** | Analyse statique de code, certificats et extensions. |
| [`cve-database-manager/`](./cve-database-manager) | **CVE Database Manager** | Gestion locale de la base CVE. |

### 🔧 DevOps / CI-CD
| Dossier | Service | Description |
|---|---|---|
| [`gitlab/`](./gitlab) | **GitLab** | Configuration GitLab. |
| [`gitlab-docker/`](./gitlab-docker) | **GitLab EE (Docker)** | Instance GitLab Enterprise Edition en Docker Compose. |
| [`gitlab-runner-sonar/`](./gitlab-runner-sonar) | **GitLab Runner + Sonar** | Runner GitLab intégrant SonarQube, certificats et config. |
| [`harbor/`](./harbor) | **Harbor** | Registre Docker privé avec scan de vulnérabilités. |
| [`nexus/`](./nexus) | **Nexus Repository** | Repository Manager pour artefacts. |
| [`Image Runner/`](./Image%20Runner) | **Image Runner** | Images Docker custom pour les runners. |

### 📊 Observabilité
| Dossier | Service | Description |
|---|---|---|
| [`docker-elk/`](./docker-elk) | **ELK Stack** | Elasticsearch + Logstash + Kibana + Beats (Filebeat, Metricbeat, Heartbeat, APM), TLS activé, rôles préconfigurés, Curator en extension. |
| [`grafana/`](./grafana) | **Grafana + Prometheus + Blackbox** | Stack monitoring avec exporters et dashboards. |
| [`ocs/`](./ocs) | **OCSInventory-NG** | Inventaire du parc machines (Linux/Windows), avec nginx reverse proxy et SQL init. |

### 🔨 Utilitaires
| Dossier | Contenu |
|---|---|
| [`script/`](./script) | Scripts d'administration et helpers divers. |

> 🔗 **Le moteur de vulnérabilités `vuln-engine`** a migré dans son propre repo : [github.com/wmourzelas/vuln-engine](https://github.com/wmourzelas/vuln-engine)

---

## 🚀 Utilisation

Chaque dossier est **autonome** et contient tout ce qu'il faut pour lancer le service.

### Si le fichier s'appelle `docker-compose.yml`
```bash
cd <nom-du-service>
docker compose up -d
```

### Si le fichier porte un autre nom (`.yml` custom)
```bash
# Option 1 : renommer
mv fichier.yml docker-compose.yml
docker compose up -d

# Option 2 : utiliser directement avec -f
docker compose -f fichier.yml up -d
```

---

## 📁 Arborescence

```
.
├── Image Runner/              # Images Docker pour runners CI/CD
├── cve-database-manager/      # Gestion de base CVE locale
├── docker-elk/                # Stack ELK + Beats (TLS, Curator)
│   ├── elasticsearch/
│   ├── logstash/
│   ├── kibana/
│   ├── setup/
│   ├── tls/
│   └── extensions/
├── gitlab/                    # Config GitLab
├── gitlab-docker/             # GitLab EE en Docker Compose
├── gitlab-runner-sonar/       # Runner GitLab + SonarQube
│   ├── certs/
│   └── config/
├── grafana/                   # Stack observabilité
│   ├── grafana/
│   ├── prometheus/
│   └── blackbox/
├── guacamole/                 # Bastion SSH/RDP
│   ├── extensions/
│   ├── guacamole-home/
│   └── initdb/
├── harbor/                    # Registre Docker privé
│   └── common/
├── keycloak/                  # IAM/SSO
│   ├── themes/
│   └── META-INF/
├── nexus/                     # Repository Manager
├── ocs/                       # OCSInventory-NG
│   ├── conf/
│   ├── docker-entrypoint.d/
│   ├── extensions/
│   ├── nginx/
│   └── sql/
├── script/                    # Scripts d'administration
├── sonarqube/                 # Analyse de code
│   ├── certs/
│   └── extensions/
└── wazuh/                     # SIEM Wazuh
    ├── build-docker-images/
    ├── indexer-certs-creator/
    ├── multi-node/
    └── single-node/
```

---

## ⚠️ Notes importantes

- Ce dépôt est **public** : **ne jamais commit de secrets réels** (clés privées, mots de passe, tokens, certificats de production). Les fichiers `.env` et clés doivent rester des **exemples** ou être remplacés avant mise en prod.
- Les configurations sont celles qui **fonctionnent chez moi** — adapte les volumes, hostnames et variables d'environnement à ton infrastructure.
- Pour la prod, pense à régénérer toutes les clés et certificats, et à chiffrer les secrets avec **SOPS + age** ou **HashiCorp Vault**.

---

## 🧑‍💻 Auteur

**William MOURZELAS** — Alternant Cybersécurité @ Talan Hauts-de-France
🔗 [github.com/wmourzelas](https://github.com/wmourzelas)

---

<div align="center">

_« Si tu veux comprendre comment ça se défend, apprends d'abord comment ça se casse. »_

</div>
