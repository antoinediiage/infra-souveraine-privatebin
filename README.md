# Infrastructure Souveraine — PrivateBin Zero-Knowledge

> **Conception et industrialisation d'une architecture souveraine, résiliente et sécurisée pour l'échange de données sensibles.**
> Projet de fin d'études — DIIAGE INDDDID 2026

---

## Problématique

Comment partager des données sensibles (mots de passe, clés API, documents confidentiels) sans jamais faire confiance au serveur qui les héberge ?

**La réponse : PrivateBin + une infrastructure Zero-Trust sur-mesure.**

---

## Architecture

```
         INTERNET
             │ HTTPS/443
     ┌───────▼────────┐
     │  pfSense /     │  192.168.1.230
     │  Suricata IPS  │  Firewall Zero-Trust
     └──┬─────┬────┬──┘
        │     │    │
   ┌────▼─┐ ┌─▼──┐ ┌▼────┐
   │ APP  │ │MON │ │ BDD │
   │10.0.1│ │10.0│ │10.0 │
   │  .0  │ │.2.0│ │.3.0 │
   └──────┘ └────┘ └─────┘
```

### 3 zones réseau étanches

| Zone | Réseau | Machines | Rôle |
|---|---|---|---|
| **APP** | `10.0.1.0/24` | Nginx + CrowdSec (`.20`), PrivateBin (`.10`) | DMZ applicative |
| **MONITORING** | `10.0.2.0/24` | Prometheus/Grafana (`.10`), PAW (`.20`), Bastion Guacamole (`.30`) | Cœur de confiance |
| **BDD** | `10.0.3.0/24` | PostgreSQL (`.10`) | Coffre-fort isolé |

### Principe Zero-Trust

**Tout est bloqué par défaut.** Chaque flux est explicitement justifié :

```
Internet → Nginx (HTTPS 443) uniquement
Nginx → PrivateBin (HTTP interne)
PrivateBin → PostgreSQL (port 5432 uniquement)
Bastion → toutes zones (SSH 22 uniquement)
PAW → Bastion (HTTP 8080 uniquement)
TOUT LE RESTE : BLOQUÉ
```

---

## Comment fonctionne le Zero-Knowledge

```
Navigateur
  ├─ Génère clé AES-256 (reste LOCAL)
  ├─ Chiffre le texte → blob chiffré
  ├─ Envoie UNIQUEMENT le blob au serveur
  └─ Place la clé dans le fragment #URL (jamais envoyé au serveur)

Serveur (PostgreSQL)
  └─ Stocke : { dataid, blob_chiffré, expiredate }
              ← jamais la clé, jamais le contenu en clair
```

Le fragment `#` n'est jamais transmis dans la requête HTTP (RFC 3986).
**Même l'administrateur ne peut pas lire les données.**

---

## Stack technique

| Composant | Technologie | Justification |
|---|---|---|
| Hyperviseur | Proxmox VE | Open source, LXC + KVM, snapshots |
| Firewall | pfSense + Suricata | IPS/IDS, Zero-Trust, segmentation |
| Application | PrivateBin | Zero-Knowledge, AES-256-GCM, WebCrypto API |
| Reverse Proxy | Nginx | Terminaison TLS, headers sécurité |
| IPS applicatif | CrowdSec | Intelligence collective, bannissement proactif |
| Base de données | PostgreSQL (Chainguard) | ACID strict, distroless, zéro CVE |
| Bastion | Apache Guacamole | HTML5, SSH/RDP via navigateur, TOTP, audit |
| Monitoring | Prometheus + Grafana | Scraping métriques, dashboards temps réel |
| IaC | Ansible | Idempotent, agentless, MTTR < 15 min |
| Sauvegardes | Proxmox Backup Server | Déduplication, chiffrement, rétention 7j |
| Images Docker | Chainguard (distroless) | Zéro CVE, sans shell, SBOM signé |

---

## Structure du dépôt

```
.
├── README.md
├── bastion/
│   ├── docker-compose.yml       # Stack Guacamole
│   └── .env.example             # Variables d'environnement
├── app/
│   ├── privatebin/
│   │   ├── docker-compose.yml   # PrivateBin
│   │   └── conf.php.example     # Config PDO PostgreSQL
│   └── nginx/
│       ├── docker-compose.yml   # Nginx + CrowdSec
│       └── privatebin.conf      # Config reverse proxy TLS
├── bdd/
│   ├── docker-compose.yml       # PostgreSQL Chainguard
│   └── .env.example
├── monitoring/
│   ├── docker-compose.yml       # Prometheus + Grafana
│   └── prometheus.yml           # Config scraping toutes zones
├── ansible/
│   ├── inventory/
│   │   └── hosts.yml            # Inventaire machines
│   └── playbooks/
│       ├── healthcheck.yml      # Vérification santé infra
│       └── deploy_node_exporter.yml
└── docs/
    └── guide-deploiement.md     # Guide pas à pas
```

---

## Déploiement rapide

### Prérequis
- Proxmox VE 9.x
- pfSense 2.8+
- LXC Debian 13 par service

### 1. Cloner le dépôt (sur le bastion)
```bash
git clone https://github.com/TON_USER/infra-souveraine-privatebin.git
cd infra-souveraine-privatebin
```

### 2. Configurer les variables d'environnement
```bash
# Copier et éditer les fichiers .env
cp bastion/.env.example bastion/.env
cp bdd/.env.example bdd/.env
nano bastion/.env   # remplir les mots de passe
nano bdd/.env       # remplir les mots de passe
```

### 3. Déployer dans l'ordre
```bash
# 1. BDD en premier
scp -r bdd/ root@10.0.3.10:/opt/postgres/
ssh root@10.0.3.10 "cd /opt/postgres && docker compose --env-file .env up -d"

# 2. PrivateBin
scp -r app/privatebin/ root@10.0.1.10:/opt/privatebin/
ssh root@10.0.1.10 "cd /opt/privatebin && docker compose up -d"

# 3. Nginx + CrowdSec
scp -r app/nginx/ root@10.0.1.20:/opt/nginx/
ssh root@10.0.1.20 "cd /opt/nginx && docker compose up -d"

# 4. Monitoring
scp -r monitoring/ root@10.0.2.10:/opt/monitoring/
ssh root@10.0.2.10 "cd /opt/monitoring && docker compose up -d"

# 5. Bastion Guacamole
cd bastion && docker compose --env-file .env up -d
```

## Résilience

| Métrique | Valeur | Moyen |
|---|---|---|
| **MTTR** | ~15 min | Ansible playbooks |
| **RPO** | ~24h | PBS sauvegardes quotidiennes |
| **Déduplication** | ~19x | PBS compression |
| **Rétention** | 7 jours | PBS prune jobs |

---

## Sécurité en profondeur

```
Couche 1 : Suricata (pfSense)   → IPS réseau, signatures d'attaques
Couche 2 : CrowdSec (Nginx)     → IPS applicatif, intelligence collective
Couche 3 : Chainguard (Docker)  → Images distroless, zéro CVE, pivot impossible
Couche 4 : Bastion + TOTP       → Accès centralisé, double authentification
Couche 5 : Zero-Knowledge       → Serveur aveugle sur les données
```

---

## Questions fréquentes

**Pourquoi pas de Haute Disponibilité ?**
Un seul serveur physique (SPOF assumé). La HA sur un SPOF est une fausse sécurité. La résilience vient d'Ansible + PBS.

**Pourquoi PostgreSQL et pas MariaDB ?**
Garanties ACID strictes, support natif JSONB, image Chainguard mieux maintenue.

**Pourquoi CrowdSec et pas Fail2ban ?**
Fail2ban est local et réactif. CrowdSec est communautaire et proactif — il bannit les IPs malveillantes avant même qu'elles attaquent votre service.

**La clé de déchiffrement est-elle stockée quelque part ?**
Non. Elle existe uniquement dans le fragment `#` du lien partagé. Le serveur ne la reçoit jamais (RFC 3986).

---

## Ressources

- [PrivateBin](https://privatebin.info/) — Documentation officielle
- [Apache Guacamole](https://guacamole.apache.org/) — Bastion HTML5
- [Chainguard Images](https://www.chainguard.dev/) — Images Docker durcies
- [CrowdSec](https://www.crowdsec.net/) — IPS communautaire
- [Proxmox VE](https://www.proxmox.com/) — Hyperviseur
- [pfSense](https://www.pfsense.org/) — Firewall

---

## Auteur

Projet réalisé par Antoine DUBICKI dans le cadre du cursus **DIIAGE** — Département d'Ingénierie Informatique Appliquée  
Mini-conférence INDDDID — Semaine du 15 juin 2026

---

*"La question n'est plus 'est-ce que vos données sont en sécurité ?' mais 'qui y a accès et peut-il les lire ?'"*
