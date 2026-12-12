# Infrastructure Health Report

**Date** : 2026-12-12T21:30:33.545937+00:00

**Résultat** : 8/8 checks OK

| Check | Type | Cible | Statut | Détail |
|---|---|---|---|---|
| GitHub | http | https://github.com | ✅ | HTTP 200 — 0.115s |
| Docker Hub | http | https://hub.docker.com | ✅ | HTTP 200 — 0.106s |
| Terraform Registry | http | https://registry.terraform.io | ✅ | HTTP 200 — 0.161s |
| GitHub TLS | tls | github.com:443 | ✅ | Expire dans 46 jours |
| Docker Hub TLS | tls | hub.docker.com:443 | ✅ | Expire dans 86 jours |
| GitHub SSH | tcp | github.com:22 | ✅ | 0.02s |
| Google DNS | tcp | 8.8.8.8:53 | ✅ | 0.003s |
| GitHub DNS | dns | github.com | ✅ | Résolu: 140.82.114.3 |
