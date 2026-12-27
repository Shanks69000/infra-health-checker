# Infrastructure Health Report

**Date** : 2026-12-27T21:51:46.776440+00:00

**Résultat** : 8/8 checks OK

| Check | Type | Cible | Statut | Détail |
|---|---|---|---|---|
| GitHub | http | https://github.com | ✅ | HTTP 200 — 0.313s |
| Docker Hub | http | https://hub.docker.com | ✅ | HTTP 200 — 0.197s |
| Terraform Registry | http | https://registry.terraform.io | ✅ | HTTP 200 — 0.112s |
| GitHub TLS | tls | github.com:443 | ✅ | Expire dans 31 jours |
| Docker Hub TLS | tls | hub.docker.com:443 | ✅ | Expire dans 71 jours |
| GitHub SSH | tcp | github.com:22 | ✅ | 0.051s |
| Google DNS | tcp | 8.8.8.8:53 | ✅ | 0.008s |
| GitHub DNS | dns | github.com | ✅ | Résolu: 140.82.112.4 |
