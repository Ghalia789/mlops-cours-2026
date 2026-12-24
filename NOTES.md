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

## Codespaces : cluster kind à un nœud et restauration
- Pour réduire l'usage disque, `infra/kind/kind-config.yaml` utilise un seul nœud (control-plane) au lieu de deux workers. Certains labs peuvent nécessiter des workers supplémentaires.
- Avant de recréer le cluster, sauvegarder MLflow (`/mlflow`, dont `mlflow.db`) et les artefacts S3 (`s3://mlflow-artifacts`) sous `~/backup/`; ne pas supprimer la sauvegarde avant vérification.
- Après `make up` et `make pf`, restaurer les artefacts S3, recopier `mlflow.db` dans le pod MLflow, redémarrer le déploiement et attendre `kubectl -n mlflow rollout status deploy/mlflow`.
- Restauration vérifiée le 2026-12-24 : `dvc push` a poussé 10 fichiers, `scoring-model@champion` est revenu à la version 3 et `df -h /workspaces` affichait 12 Go libres.
- Un Codespace arrêté pour inactivité conserve le workspace ; après redémarrage, recharger `.venv` et `.env`, vérifier les pods, puis relancer `make pf`.

## Reproduire le projet (Lab 1)
- Cloner le repo, puis `make up`, `make pf`, `uv sync` et `source .venv/bin/activate`.
- Identifiants du remote DVC (jamais commités) :
  `dvc remote modify --local storage access_key_id mlops` et
  `dvc remote modify --local storage secret_access_key mlops-lab-secret`.
- Même cluster (remote déjà rempli) : `dvc pull` puis `dvc repro` (tout est « skipping »).
- Autre cluster (remote vide) : `dvc repro` puis `dvc push` ; ne pas commiter le `dvc.lock`
  régénéré (seul le hash du modèle change).
