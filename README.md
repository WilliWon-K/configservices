# 🧰 Config Services

> Dépôt perso regroupant les configurations des services que j'utilise et qui tournent en production.
> Ici, chaque dossier = un service, avec ses `docker-compose.yml`, scripts et fichiers de conf prêts à l'emploi.

<div align="center">

![Docker](https://img.shields.io/badge/Docker_Compose-2496ED?style=flat&logo=docker&logoColor=white)
![Debian](https://img.shields.io/badge/Debian-A81D33?style=flat&logo=debian&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat&logo=nginx&logoColor=white)

</div>

---

## 📦 Contenu du dépôt

| Dossier | Service | Description |
|---|---|---|
| [`docker-elk/`](./docker-elk) | **ELK Stack** | Stack Elasticsearch + Logstash + Kibana + Beats (Filebeat, Metricbeat, Heartbeat, APM), TLS activé, rôles préconfigurés, Curator en extension. |
| [`gitlab-docker/`](./gitlab-docker) | **GitLab EE** | Instance GitLab Enterprise Edition en Docker Compose. |
| [`guacamole/`](./guacamole) | **Apache Guacamole** | Bastion SSH/RDP en Docker Compose, scripts de monitoring (fail2ban metrics, recordings metrics) et vérif certificats. |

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

## 📁 Arborescence

```
.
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
🔗 [github.com/wmourzelas](https://github.com/wmourzelas)

---

<div align="center">

_« Si tu veux comprendre comment ça se défend, apprends d'abord comment ça se casse. »_

</div>
