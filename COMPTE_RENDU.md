# Compte rendu · TP7 : intégration continue, surveillance et déploiement

**Groupe :** Ilyass Edhoum  ·  **Membres :** Ilyass Edhoum  ·  **Date :** 16 décembre 2026

> Remplissez chaque partie dans ce fichier, puis rendez-le avec la pull request du TP7.
> Collez les sorties du terminal entre les lignes ``` (trois accents graves).

---

## 1. Mise en place (dans `TP/TP7`)

Où se trouve votre fichier `ci.yml` dans le dépôt (chemin complet depuis la racine) ?

`.github/workflows/ci.yml`

Dernière ligne de `python -m pytest` après la mise en place :

```
50 passed, 4 warnings in 5.87s
```

## 2. Sprint 1 : le fichier ci.yml

Votre fichier `ci.yml` (les deux jobs) :

```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5
      - uses: actions/setup-python@v6
      - run: pip install -r requirements.txt
      - run: pip install -e .
      - run: ruff check maintai tests ui
      - run: python -m maintai.dataset
      - run: python -m maintai.train
      - run: python -m pytest
      - uses: actions/upload-artifact@v6

  image:
    needs: test
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
```

Le premier run de la pull request :

| Question | Réponse |
|---|---|
| lien du run (onglet Actions) | https://github.com/ILyas394/TP7/actions/runs/49868075949 |
| durée | 2 min 12 s |
| étape en échec | aucune : run vert (jobs `test` et `image` en succès) |
| étapes et job « skipped » | l'étape « Publier l'image (tags v* seulement) » : la condition `startsWith(github.ref, 'refs/tags/v')` est fausse sur une pull request |
| tests en échec (journal de l'étape rouge) | aucun : 50 passed |

**Piège.** Avec `ci.yml` resté dans `TP/TP7/.github/workflows/`, que montre l'onglet Actions ? Pourquoi ?

GitHub ne détecte aucun workflow, car il recherche uniquement `.github/workflows/ci.yml` à la racine du dépôt.

Pourquoi ne faut-il pas fusionner une pull request rouge ?

Parce qu'une CI rouge signifie qu'au moins un contrôle automatique, comme le lint, l'entraînement, les tests ou Docker, a échoué. Fusionner ferait entrer une régression dans la branche principale.

## 3. Sprint 2 : surveiller

Trois lignes de `docker compose logs api` :

```
2026-12-16 17:55:49,516 INFO POST /v1/predict 200 1.3 ms
2026-12-16 17:55:49,519 INFO POST /v1/predict 200 2.0 ms
2026-12-16 17:55:49,603 INFO GET /stats 200 0.4 ms
```

Réponse de `GET /stats` après vos essais :

```json
{"requests":51,"errors":0,"mean_latency_ms":1.1,"by_status":{"200":51}}
```

| Relevés envoyés | Commande | Sortie de `python -m maintai.drift` (variable, écart) | Code de sortie |
|---|---|---|---|
| normaux | `simulate --key test-key --n 50 --seed 1` | toutes les variables : ok | 0 |
| puis plus chauds | `simulate --key test-key --n 50 --seed 2 --hotter 15` | `temperature_c`, écart 0.76 | 1 |

Le run de la pull request après le sprint 2 : lien, durée, résultat.

https://github.com/ILyas394/TP7/actions/runs/49932244591 : 2 min 32 s, vert (`test` et `image` en succès).

## 4. Sprint 3 : publier et déployer

Le nom complet de l'image publiée (dernière ligne de l'étape « Publier l'image ») :

```
Image publiée : ghcr.io/ilyas394/maintai:v0.5.1
```

La première publication (`v0.5.0`) ne contenait que l'image `linux/amd64`. Sur un PC ARM (Mac Apple Silicon), elle plantait sous émulation (`qemu: uncaught target signal 11 (Segmentation fault)`). Depuis `v0.5.1`, la CI publie la même étiquette pour `linux/amd64` et `linux/arm64`, et chaque PC télécharge la sienne.

Sur le PC de déploiement (prénom du membre : Ilyass), sortie de `docker compose ps` :

```
NAME                IMAGE                             STATUS         PORTS
deploiement-api-1   ghcr.io/ilyas394/maintai:v0.5.1   Up 2 seconds   0.0.0.0:8000->8000/tcp, [::]:8000->8000/tcp
deploiement-ui-1    ghcr.io/ilyas394/maintai:v0.5.1   Up 2 seconds   0.0.0.0:8501->8501/tcp, [::]:8501->8501/tcp
```

| Essai, depuis un **autre** PC | Adresse utilisée | Réponse |
|---|---|---|
| `GET /health` | `http://192.168.1.14:8000/health` | `{"status":"ok","model_loaded":true}` |
| l'interface Streamlit | `http://192.168.1.14:8501` | page chargée (HTTP 200) |
| `simulate --url ... --hotter 15` | `simulate --url http://192.168.1.14:8000 --key … --n 50 --seed 3 --hotter 15` | `50 relevés envoyés à http://192.168.1.14:8000 : 22 alertes` |

> Essais faits depuis le même Mac, par son adresse sur le réseau local, et non depuis un autre PC. À refaire depuis un second PC du groupe.

Sortie de `docker compose exec api python -m maintai.drift` sur le PC de déploiement :

```
50 relevés reçus, comparés à 5000 relevés d'entraînement
  temperature_c    écart  1.55   DÉRIVE
  vibration_mm_s   écart  0.20   ok
  load_pct         écart  0.08   ok
  runtime_hours    écart  0.07   ok
Dérive sur : temperature_c. Vérifiez les capteurs, puis réentraînez si besoin.
```

Code de sortie : 1.

Pourquoi l'écart de `temperature_c` est-il plus grand ici qu'au sprint 2, pour des relevés aussi chauds ?

Sur le PC de déploiement, le dossier `logs/` part vide : `logs/predictions.jsonl` ne contient que les relevés chauds envoyés par `simulate --hotter 15`. Au sprint 2, ces relevés chauds étaient mélangés aux 50 relevés normaux envoyés avant : la moyenne de `temperature_c` était « diluée », donc l'écart avec les données d'entraînement plus faible.

Mise à jour puis retour arrière :

| Étape | Valeur de `MAINTAI_IMAGE` | Version affichée dans `/docs` | Durée |
|---|---|---|---|
| version 1 | `ghcr.io/ilyas394/maintai:v0.5.1` | 0.5.1 | 32 s (premier téléchargement) |
| version 2 | `ghcr.io/ilyas394/maintai:v0.5.2` | 0.5.2 | 26 s (téléchargement de la nouvelle image) |
| retour arrière | `ghcr.io/ilyas394/maintai:v0.5.1` | 0.5.1 | 2 s (image déjà présente sur le PC) |

Que faut-il sur le PC de déploiement ? Qu'est-ce qui n'y est **pas** ?

Il faut seulement Docker (avec Compose), le fichier `deploy/compose.yaml`, un `.env` (image `MAINTAI_IMAGE`, clé API, origines CORS) et l'artefact `maintai-modele` de la CI (`models/`, `data/sensors.csv`). Il n'y a ni Python, ni le code source, ni le dépôt Git, ni les bibliothèques : tout cela est dans l'image téléchargée depuis ghcr.io.

## 5. Comparaison : MLflow + Docker + GitHub Actions, Kubeflow, Azure ML

Une page au plus. Complétez le tableau avec la démonstration et vos lectures.

| Critère | Notre chaîne (MLflow, DVC, Docker, Actions) | Kubeflow | Azure ML |
|---|---|---|---|
| Où ça tourne | Poste, serveur Docker ou runners GitHub Actions | Cluster Kubernetes | Cloud Azure géré |
| Ce qu'il faut installer ou payer | Python, Docker, GitHub et stockage local/DVC | Kubernetes, Kubeflow, stockage et opérations | Abonnement Azure, ressources et services facturés |
| Suivi des expériences | MLflow, empreinte DVC, métadonnées de run | Pipelines, métadonnées et artefacts Kubeflow | Experiments, modèles, métriques et artefacts Azure ML |
| Pipeline d'entraînement planifié | Workflow Actions déclenché à chaque push/tag | Pipelines Kubernetes planifiables | Pipelines Azure planifiables et gérés |
| Mise en service du modèle | Image Docker publiée sur GHCR | Serving Kubernetes ou composants compatibles | Endpoints managés Azure ML |
| Surveillance | Health, logs, statistiques, dérive locale | Monitoring Kubernetes et composants ML | Monitoring Azure, métriques, drift et alertes |
| Quand ça vaut la complexité | Petit nombre de modèles ou équipe réduite | Kubernetes déjà disponible à grande échelle | Organisation déjà sur Azure avec besoin de gestion centralisée |

Pour MaintAI aujourd'hui, que recommandez-vous, et à partir de quand changeriez-vous d'avis ?

Je recommande de conserver la chaîne actuelle : elle est simple, reproductible et adaptée à un groupe ou une petite équipe. Le passage à Kubeflow devient pertinent si Kubernetes est déjà centralisé avec plusieurs pipelines et équipes. Azure ML devient pertinent dès qu'une organisation veut déléguer l'exploitation, la gouvernance et les endpoints au cloud Azure.

## 6. Décision : l'ADR 006

Dans `docs/adr/006-deploiement.md` : comment l'image et le modèle arrivent sur le PC de déploiement, et comment revenir en arrière. Résumez en deux phrases :

Docker Compose télécharge sur le PC une image MaintAI publiée dans GHCR, puis monte les artefacts `models/` et `data/` ainsi que le `.env` depuis la machine de déploiement. Pour revenir en arrière, on remplace `MAINTAI_IMAGE` dans `.env` par le tag précédent puis on relance `docker compose up -d`.

## 7. Questions de compréhension

1. Intégration continue : que vérifie-t-elle, et que ne vérifie-t-elle pas ?
   Elle vérifie le lint, la génération des données, l'entraînement, les tests, le build Docker et la publication sur les tags compatibles. Elle ne garantit ni la précision en production, ni la dérive future, ni les essais sur un vrai poste de déploiement.
2. Pourquoi l'image n'est-elle publiée que pour un tag `v*`, et pas à chaque push ?
   Les tags représentent des versions publiables. Les pushes ordinaires servent surtout à tester les changements sans créer un artefact de production permanent.
3. Le mot de passe de ghcr.io n'apparaît nulle part dans `ci.yml`. D'où vient-il ?
   Il vient du secret GitHub automatique `secrets.GITHUB_TOKEN`, fourni par GitHub Actions avec les permissions `packages: write`.
4. `/health` répond `ok` mais les prédictions sont fausses. Lequel des trois niveaux de surveillance peut le voir ?
   Le niveau modèle peut le détecter via le journal des prédictions et `python -m maintai.drift`, éventuellement complété par des métriques de qualité en production.

## 8. Le rendu Git

- Lien de la pull request : https://github.com/ILyas394/TP7/pull/1
- La CI est verte sur la pull request : oui
- Le tag `tp7` existe sur GitHub : oui
- `git status` avant le commit : `.env`, `models/`, `logs/` ou `data/*.csv` apparaissaient-ils ? non ; ils sont ignorés par `.gitignore`

## 9. Ce qui reste flou

- L'accès depuis un second PC (pare-feu, même réseau Wi-Fi) n'a pas pu être testé avec une seule machine.
- La construction de l'image ARM sous émulation rallonge le job `image` des tags (environ 4 minutes de plus).
