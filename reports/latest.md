# Infrastructure Health Report

**Date** : 2026-12-04T12:51:20.581291+00:00

**Résultat** : 8/8 checks OK

| Check | Type | Cible | Statut | Détail |
|---|---|---|---|---|
| GitHub | http | https://github.com | ✅ | HTTP 200 — 0.049s |
| Docker Hub | http | https://hub.docker.com | ✅ | HTTP 200 — 0.201s |
| Terraform Registry | http | https://registry.terraform.io | ✅ | HTTP 200 — 0.107s |
| GitHub TLS | tls | github.com:443 | ✅ | Expire dans 54 jours |
| Docker Hub TLS | tls | hub.docker.com:443 | ✅ | Expire dans 57 jours |
| GitHub SSH | tcp | github.com:22 | ✅ | 0.013s |
| Google DNS | tcp | 8.8.8.8:53 | ✅ | 0.005s |
| GitHub DNS | dns | github.com | ✅ | Résolu: 140.82.114.3 |
