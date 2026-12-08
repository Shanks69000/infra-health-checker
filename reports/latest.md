# Infrastructure Health Report

**Date** : 2026-12-08T01:11:42.498666+00:00

**Résultat** : 8/8 checks OK

| Check | Type | Cible | Statut | Détail |
|---|---|---|---|---|
| GitHub | http | https://github.com | ✅ | HTTP 200 — 0.169s |
| Docker Hub | http | https://hub.docker.com | ✅ | HTTP 200 — 0.128s |
| Terraform Registry | http | https://registry.terraform.io | ✅ | HTTP 200 — 0.055s |
| GitHub TLS | tls | github.com:443 | ✅ | Expire dans 50 jours |
| Docker Hub TLS | tls | hub.docker.com:443 | ✅ | Expire dans 53 jours |
| GitHub SSH | tcp | github.com:22 | ✅ | 0.025s |
| Google DNS | tcp | 8.8.8.8:53 | ✅ | 0.004s |
| GitHub DNS | dns | github.com | ✅ | Résolu: 140.82.114.4 |
