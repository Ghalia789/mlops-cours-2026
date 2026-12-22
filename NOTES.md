# Mes notes du cours MLOps

## Au début de chaque session
- `source .venv/bin/activate`
- `set -a && source .env && set +a`
- `kubectl get nodes` puis `make pf`

## Lab 0 : problèmes rencontrés
| Symptôme | Cause | Correctif |
|---|---|---|
| SeaweedFS en CrashLoopBackOff | `S3_PORT` injectée par Kubernetes | `enableServiceLinks: false` |
| Upload d'artefact en erreur 500 | aucun volume libre | `-volume.max=50` |
| `make pf` : Terminated | `pkill` tuait son propre shell | motif `^kubectl.*port-forward` |
| `Could not connect` sur 8333 ou 5000 | port-forward arrêté | `make pf` |

## Commandes de diagnostic
- `kubectl get pods -A`
- `kubectl -n <namespace> logs deploy/<nom> --previous`
- `kubectl -n <namespace> describe pod <pod>`
