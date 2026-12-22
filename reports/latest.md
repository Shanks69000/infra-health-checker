# Infrastructure Health Report

**Date** : 2026-12-22T13:26:25.008501+00:00

**Résultat** : 8/8 checks OK

| Check | Type | Cible | Statut | Détail |
|---|---|---|---|---|
| GitHub | http | https://github.com | ✅ | HTTP 200 — 0.155s |
| Docker Hub | http | https://hub.docker.com | ✅ | HTTP 200 — 0.1s |
| Terraform Registry | http | https://registry.terraform.io | ✅ | HTTP 200 — 0.063s |
| GitHub TLS | tls | github.com:443 | ✅ | Expire dans 36 jours |
| Docker Hub TLS | tls | hub.docker.com:443 | ✅ | Expire dans 77 jours |
| GitHub SSH | tcp | github.com:22 | ✅ | 0.023s |
| Google DNS | tcp | 8.8.8.8:53 | ✅ | 0.005s |
| GitHub DNS | dns | github.com | ✅ | Résolu: 140.82.113.4 |
