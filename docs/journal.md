# Journal de bord du binôme

<!--
Mode d'emploi (à garder en tête du fichier) :
- Une entrée par séance (et par session de travail importante hors séance), la plus récente en bas.
- 3 à 5 lignes : qui a piloté, ce qui a été fait, ce qui a bloqué ou ce qui a été appris,
  la prochaine étape. Pas de roman : c'est un outil de pilotage, pas un rapport.
- Titre d'entrée au format exact « ## S<n> — AAAA-MM-JJ — <sujet> » (date réelle) :
  le pré-contrôle de rendu (make check-m10) compte les entrées datées.
- Liez les PR, issues et ADR (#12, docs/adr/0003-...). Les problèmes non résolus restent
  visibles : c'est précisément ce qui aide l'enseignant à vous débloquer.
- L'entrée d'exemple ci-dessous (date AAAA-MM-JJ) n'est pas comptée ; supprimez-la
  quand vous aurez écrit la vôtre.
-->

**Binôme :** [À compléter : @pseudo-github-1 (Prénom Nom), @pseudo-github-2 (Prénom Nom)]
**Repo :** [À compléter : https://github.com/VOTRE_USER/mlops-cours-2026]
**Dataset :** [À compléter : german-credit (fil rouge) ou nom du dataset validé + lien de l'issue]
**Extensions :** [À compléter à la S8 : @pseudo-1 → ext/<nom> · @pseudo-2 → ext/<nom>]

## S0 — AAAA-MM-JJ — Exemple d'entrée (à supprimer)

- **Pilote / copilote :** @alice / @bob
- **Fait :** Lab 1 étapes 1 à 5 ; `dvc push` OK ; premier run MLflow dans l'expérience `scoring` (#3).
- **Bloqué / appris :** `dvc push` refusé (identifiants absents de `.dvc/config.local`, corrigé).
- **Prochaine étape :** Bob pilote le Lab 1 étapes 6-8 ; ouvrir l'ADR 0001 (métrique de promotion).

<!-- Vos entrées commencent ici. Modèle :

## S1 — AAAA-MM-JJ — Lab 0 : setup

- **Pilote / copilote :**
- **Fait :**
- **Bloqué / appris :**
- **Prochaine étape :**

-->

## S1 — 2026-12-22 — Lab 0 : setup

- **Fait :** socle installé dans GitHub Codespaces (kind, registry, SeaweedFS, MLflow, DVC).
- **Bloqué / appris :** trois correctifs (SeaweedFS : enableServiceLinks et volume.max ; Makefile : pkill de `make pf`). Smoke test repris de la correction m0.
- **Prochaine étape :** Lab 1.

## S2 — 2026-12-22 — Lab 1 : versioning

- **Pilote :** @Ghalia789
- **Fait :** Pipeline DVC, 22 MLflow grid runs, `@champion` v3, Feast offline/online; used `upstream/solution/m1` (commit `7a442ae`).
- **Bloqué / appris :** MLflow’s presigned downloads targeted cluster-only S3; `MLFLOW_ENABLE_PROXY_MULTIPART_DOWNLOAD=false` forced proxy downloads.
- **Prochaine étape :** `make check-m1`, finish reproducibility, open the PR.

## S3 — 2026-12-24 — Restauration Codespaces et cluster à un nœud

- **Pilote :** @Ghalia789
- **Fait :** Cluster kind recréé avec un seul nœud pour réduire l'usage disque ; sauvegarde MLflow restaurée, `dvc push` a envoyé 10 fichiers, champion vérifié en version 3 et 12 Go libres.
- **Bloqué / appris :** La base SQLite MLflow et les artefacts S3 ont été sauvegardés avant la recréation ; garder `~/backup` jusqu'à validation complète.
- **Prochaine étape :** Continuer le Lab 2 ; ajouter des workers si un lab en a besoin.
