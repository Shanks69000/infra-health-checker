# Infrastructure Health Report

**Date** : 2026-12-09T19:54:47.194744+00:00

**Résultat** : 8/8 checks OK

| Check | Type | Cible | Statut | Détail |
|---|---|---|---|---|
| GitHub | http | https://github.com | ✅ | HTTP 200 — 0.052s |
| Docker Hub | http | https://hub.docker.com | ✅ | HTTP 200 — 0.131s |
| Terraform Registry | http | https://registry.terraform.io | ✅ | HTTP 200 — 0.132s |
| GitHub TLS | tls | github.com:443 | ✅ | Expire dans 49 jours |
| Docker Hub TLS | tls | hub.docker.com:443 | ✅ | Expire dans 89 jours |
| GitHub SSH | tcp | github.com:22 | ✅ | 0.01s |
| Google DNS | tcp | 8.8.8.8:53 | ✅ | 0.005s |
| GitHub DNS | dns | github.com | ✅ | Résolu: 140.82.112.4 |
