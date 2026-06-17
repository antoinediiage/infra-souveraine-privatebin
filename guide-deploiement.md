# Guide de déploiement — Infrastructure Souveraine PrivateBin

## Prérequis

- Proxmox VE 9.x sur un serveur physique
- pfSense 2.8+ virtualisé avec 4 interfaces réseau
- 5 LXC Debian 13 créés et démarrés
- Docker installé sur chaque LXC

## Ordre de déploiement

```
1. BDD (10.0.3.10)          → PostgreSQL
2. APP PrivateBin (10.0.1.10) → PrivateBin
3. APP Nginx (10.0.1.20)    → Nginx + CrowdSec
4. Monitoring (10.0.2.10)   → Prometheus + Grafana
5. Bastion (10.0.2.30)      → Guacamole
```

## Règles pfSense (Zero-Trust)

### Zone APP
| Source | Destination | Port | Description |
|---|---|---|---|
| `10.0.2.30` | `10.0.1.10` | 22 | SSH bastion → PrivateBin |
| `10.0.2.30` | `10.0.1.20` | 22 | SSH bastion → Nginx |
| `10.0.1.10` | `10.0.3.10` | 5432 | PrivateBin → PostgreSQL |
| `*` | `10.0.1.20` | 443 | HTTPS public → Nginx |
| `10.0.2.10` | `10.0.1.0/24` | 9100 | Prometheus scraping |
| BLOCK ALL | | | |

### Zone BDD
| Source | Destination | Port | Description |
|---|---|---|---|
| `10.0.1.10` | `10.0.3.10` | 5432 | PrivateBin → PostgreSQL |
| `10.0.2.30` | `10.0.3.10` | 22 | SSH bastion → PostgreSQL |
| `10.0.2.10` | `10.0.3.10` | 9100 | Prometheus scraping |
| BLOCK ALL | | | |

### Zone MONITORING
| Source | Destination | Port | Description |
|---|---|---|---|
| `10.0.2.30` | `10.0.1.0/24` | 22 | SSH bastion → zone APP |
| `10.0.2.30` | `10.0.3.0/24` | 22 | SSH bastion → zone BDD |
| `10.0.2.30` | `10.0.2.10` | 22 | SSH bastion → Monitoring |
| `10.0.2.20` | `10.0.2.30` | 8080 | PAW → Guacamole |
| `10.0.2.10` | `10.0.2.0/24` | 9100 | Prometheus scraping |
| BLOCK ALL | | | |
