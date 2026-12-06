# Infrastructure Health Report

**Date** : 2026-12-06T23:53:23.807378+00:00

**Résultat** : 8/8 checks OK

| Check | Type | Cible | Statut | Détail |
|---|---|---|---|---|
| GitHub | http | https://github.com | ✅ | HTTP 200 — 0.023s |
| Docker Hub | http | https://hub.docker.com | ✅ | HTTP 200 — 0.183s |
| Terraform Registry | http | https://registry.terraform.io | ✅ | HTTP 200 — 0.17s |
| GitHub TLS | tls | github.com:443 | ✅ | Expire dans 52 jours |
| Docker Hub TLS | tls | hub.docker.com:443 | ✅ | Expire dans 54 jours |
| GitHub SSH | tcp | github.com:22 | ✅ | 0.002s |
| Google DNS | tcp | 8.8.8.8:53 | ✅ | 0.005s |
| GitHub DNS | dns | github.com | ✅ | Résolu: 172.194.218.192 |
