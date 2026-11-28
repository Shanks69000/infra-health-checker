# Infrastructure Health Report

**Date** : 2026-11-28T23:18:50.566287+00:00

**Résultat** : 8/8 checks OK

| Check | Type | Cible | Statut | Détail |
|---|---|---|---|---|
| GitHub | http | https://github.com | ✅ | HTTP 200 — 0.312s |
| Docker Hub | http | https://hub.docker.com | ✅ | HTTP 200 — 0.2s |
| Terraform Registry | http | https://registry.terraform.io | ✅ | HTTP 200 — 0.081s |
| GitHub TLS | tls | github.com:443 | ✅ | Expire dans 60 jours |
| Docker Hub TLS | tls | hub.docker.com:443 | ✅ | Expire dans 62 jours |
| GitHub SSH | tcp | github.com:22 | ✅ | 0.05s |
| Google DNS | tcp | 8.8.8.8:53 | ✅ | 0.003s |
| GitHub DNS | dns | github.com | ✅ | Résolu: 140.82.114.4 |
