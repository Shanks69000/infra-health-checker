# Infrastructure Health Report

**Date** : 2026-12-06T05:41:18.139961+00:00

**Résultat** : 8/8 checks OK

| Check | Type | Cible | Statut | Détail |
|---|---|---|---|---|
| GitHub | http | https://github.com | ✅ | HTTP 200 — 0.055s |
| Docker Hub | http | https://hub.docker.com | ✅ | HTTP 200 — 0.073s |
| Terraform Registry | http | https://registry.terraform.io | ✅ | HTTP 200 — 0.109s |
| GitHub TLS | tls | github.com:443 | ✅ | Expire dans 52 jours |
| Docker Hub TLS | tls | hub.docker.com:443 | ✅ | Expire dans 55 jours |
| GitHub SSH | tcp | github.com:22 | ✅ | 0.015s |
| Google DNS | tcp | 8.8.8.8:53 | ✅ | 0.01s |
| GitHub DNS | dns | github.com | ✅ | Résolu: 140.82.112.3 |
