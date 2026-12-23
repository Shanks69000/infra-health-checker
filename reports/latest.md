# Infrastructure Health Report

**Date** : 2026-12-23T13:02:55.575241+00:00

**Résultat** : 8/8 checks OK

| Check | Type | Cible | Statut | Détail |
|---|---|---|---|---|
| GitHub | http | https://github.com | ✅ | HTTP 200 — 0.022s |
| Docker Hub | http | https://hub.docker.com | ✅ | HTTP 200 — 0.199s |
| Terraform Registry | http | https://registry.terraform.io | ✅ | HTTP 200 — 0.157s |
| GitHub TLS | tls | github.com:443 | ✅ | Expire dans 35 jours |
| Docker Hub TLS | tls | hub.docker.com:443 | ✅ | Expire dans 76 jours |
| GitHub SSH | tcp | github.com:22 | ✅ | 0.001s |
| Google DNS | tcp | 8.8.8.8:53 | ✅ | 0.005s |
| GitHub DNS | dns | github.com | ✅ | Résolu: 48.202.91.176 |
