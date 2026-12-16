# ADR 006 : Deploiement de MaintAI

## Decision

MaintAI est deployee avec Docker Compose sur une machine unique. L'image de l'application est publiee par GitHub Actions sur GHCR uniquement pour les tags `v*`. Au lancement, Compose telecharge cette image, tandis que le modele, les donnees et la cle API sont fournis depuis la machine de deploiement via les volumes `./models`, `./data` et le fichier `.env`.

Pour revenir en arriere, on remplace la valeur de `MAINTAI_IMAGE` dans `.env` par le tag de l'ancien modele valide, puis on relance `docker compose up -d`.

## Consequences

- Le serveur de production n'a besoin que de Docker Compose, pas du depot Python ni des bibliotheques de developpement.
- L'image est le livrable versionne de l'application; le modele reste un artefact separe obtenu avec l'artefact `maintai-modele` de la CI.
- Une cle API, les logs et les donnees ne sont ni versions dans Git ni inclus dans l'image.
- Le retour arriere est rapide a condition de conserver les anciennes images Docker et les versions compatibles des modeles.
