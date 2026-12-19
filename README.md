# 🧰 Config Services

> Dépôt perso regroupant les configurations des services que j'utilise et qui tournent en production.
> Ici, chaque dossier = un service, avec ses `docker-compose.yml`, scripts et fichiers de conf prêts à l'emploi.

<div align="center">

![Docker](https://img.shields.io/badge/Docker_Compose-2496ED?style=flat&logo=docker&logoColor=white)
![Debian](https://img.shields.io/badge/Debian-A81D33?style=flat&logo=debian&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.13-3776AB?style=flat&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)

</div>

---

## 📦 Contenu du dépôt

| Dossier | Service | Description |
|---|---|---|
| [`vuln-engine/`](./vuln-engine) | **Moteur de vulnérabilités custom** | API FastAPI qui collecte CVE & zero-days (NVD Delta, CISA KEV, Vendor RSS), corrèle avec l'inventaire OCS et alerte par host. |
| [`docker-elk/`](./docker-elk) | **ELK Stack** | Stack Elasticsearch + Logstash + Kibana + Beats (Filebeat, Metricbeat, Heartbeat, APM), TLS activé, rôles préconfigurés, Curator en extension. |
| [`gitlab-docker/`](./gitlab-docker) | **GitLab EE** | Instance GitLab Enterprise Edition en Docker Compose. |
| [`guacamole/`](./guacamole) | **Apache Guacamole** | Bastion SSH/RDP en Docker Compose, scripts de monitoring (fail2ban metrics, recordings metrics) et vérif certificats. |

---

## 🚀 Utilisation

Chaque dossier est **autonome** et contient tout ce qu'il faut pour lancer le service.

### Si le fichier s'appelle `docker-compose.yml`

```bash
cd <nom-du-service>
docker compose up -d
```

### Si le fichier porte un autre nom (`.yml` custom)

Deux options au choix :

**Option 1 — le renommer en `docker-compose.yml` :**
```bash
mv fichier.yml docker-compose.yml
docker compose up -d
```

**Option 2 — l'utiliser directement avec `-f` :**
```bash
docker compose -f fichier.yml up -d
```

---

## 🔍 Focus : `vuln-engine/`

Petit moteur Python qui tourne en **FastAPI + APScheduler** pour :

- 🔄 **Collecter** les CVE depuis plusieurs sources en parallèle :
  - [NVD Delta](https://nvd.nist.gov/) — nouveaux CVE, tous les 30 min à 1 h
  - [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) — vulnérabilités exploitées activement
  - **Vendor RSS** — flux éditeurs (patchs produits)
  - **Intersystems** — collecteur dédié au stack InterSystems
- 🧩 **Matcher** les CVE avec l'inventaire récupéré depuis **OCSInventory-NG** (toutes les 2 h)
- 🚨 **Alerter** par host : quelle machine est concernée par quelle CVE
- 🌐 **Exposer** le tout via une API REST (routes dans `routes.py`)

### Stack

```
FastAPI · Uvicorn · HTTPX · Pydantic v2 · APScheduler · Feedparser
```

### Lancement rapide

```bash
cd vuln-engine
pip install -r requirements.txt
uvicorn main:app --host 0.0.0.0 --port 8000
```

L'API est ensuite joignable sur `http://<host>:8000/docs` (Swagger auto-généré).

---

## 📁 Arborescence

```
.
├── vuln-engine/        # Moteur CVE custom (FastAPI + APScheduler)
│   ├── main.py             # Point d'entrée FastAPI
│   ├── routes.py           # Endpoints REST
│   ├── scheduler.py        # Jobs de collecte / corrélation
│   ├── matching.py         # Corrélation CVE ↔ inventaire OCS
│   ├── alerting.py         # Alerting par host
│   ├── models.py           # Modèles Pydantic
│   ├── config.py           # Configuration (env vars)
│   ├── ocs_cache.py        # Cache de l'inventaire OCS
│   └── collectors/         # Collecteurs multi-sources
│       ├── nvd_delta.py
│       ├── cisa_kev.py
│       ├── vendor_rss.py
│       └── intersystems.py
│
├── docker-elk/         # Stack ELK complète (TLS, Beats, Curator)
├── gitlab-docker/      # GitLab EE en Docker Compose
└── guacamole/          # Bastion Apache Guacamole + monitoring
```

---

## ⚠️ Notes importantes

- Ce dépôt est **public** : **ne jamais commit de secrets réels** (clés privées, mots de passe, tokens, certificats de production). Les fichiers `.env` et clés présentes doivent rester des **exemples** ou être remplacés avant mise en prod.
- Les configurations sont celles qui **fonctionnent chez moi** — adapte les volumes, hostnames, et variables d'environnement à ton infrastructure.
- Pour la prod, pense à régénérer toutes les clés et certificats, et à chiffrer les secrets avec **SOPS + age** ou **HashiCorp Vault**.

---

## 🧑‍💻 Auteur

**William MOURZELAS** — Alternant Cybersécurité @ Talan Hauts-de-France
🔗 [github.com/WilliWon-K](https://github.com/WilliWon-K)

---

<div align="center">

_« Si tu veux comprendre comment ça se défend, apprends d'abord comment ça se casse. »_

</div>
