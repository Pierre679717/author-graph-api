# Author Graph API — Note de passation

> Ce fichier dit où en est le projet. Mets-le à jour à la fin de chaque séance (2 minutes).
> Version de référence : `docs/HANDOFF.md` dans le repo. Copie dans le Contexte du projet
> Claude Author Graph API : remplace-la quand elle a beaucoup changé.

## Où j'en suis

- **Version :** V1 — l'API
- **Semaine :** S01 — séance 1 faite
- **Épic :** A — Les fondations
- **Dernier tag poussé :** aucun
- **Prochain jalon :** A (fin S03) — DB migrée, CI verte, erreurs propres
- **Repo :** https://github.com/Pierre679717/author-graph-api (public, branche `main`)

## Rythme

- **Règle :** au moins 2 séances par projet et par semaine, un commit par jour. Les jours sont libres.
- **Contrôle du dimanche :** compter les cartes de la semaine par projet ; un projet à moins de 2 passe en priorité la semaine suivante.
- **Priorité 🔴 Maintenant :** S01 → S11 (jusqu'au jalon C, les 6 algorithmes) — la carte repère « ━━━ FIN DE « MAINTENANT » ━━━ » marque la frontière dans Trello.
- Prouve Spring Boot propre + algorithmique, évalués aux tests d'entrée en SSII bancaire.

## Prochaine étape

**S01 · Séance 2 — Bootstrap Spring Boot**
1. Trancher la version de Spring Boot (voir « Points bloquants »).
2. Générer le projet depuis le terminal (`curl` vers start.spring.io) : Spring Web, Validation,
   Data JPA, Actuator, PostgreSQL Driver, Lombok. Java 21, Maven.
3. Décompresser dans le repo sans écraser le `.gitignore` existant.
4. `./mvnw spring-boot:run` démarre (le Maven Wrapper remplace `mvn`).
- Commit prévu : `feat: bootstrap spring boot application`

**Ensuite :** S01 · Séance 3 — `docker-compose.yml` PostgreSQL 16 + `application.yml`.

## Dernière séance

- **Séance :** S01 · Séance 1 — Créer le repo
- **Carte :** S01 · Séance 1
- **Commit poussé :** `chore: init repository with license and gitignore`
- **Ce que j'ai compris :** —

## Points bloquants

- **Spring Boot 3.3 n'existe plus sur start.spring.io** (fin du support open source le 30/06/2025 ;
  3.5 terminée le 30/06/2026). Proposition : la dernière version 4.x stable proposée par
  start.spring.io. À trancher au début de la séance 2, puis mettre à jour la section « Stack »
  du dossier et de `docs/VISION.md`.

## Environnement

- WSL2 Ubuntu · Java 21.0.13 · Maven 3.8.7 (système, non utilisé : on passe par `./mvnw`) · Docker 29.4.1
- GitHub CLI connecté en HTTPS (compte Pierre679717, scopes `repo` et `workflow`).
- `init.defaultBranch = main` configuré en global.

## Décisions prises

- Graphe en mémoire + PostgreSQL, pas Neo4j (ADR-001) ; Neo4j = V2 en comparaison (ADR-002).
- Chaque influence porte une source documentaire (ADR-003).
- Aucun algorithme commité sans son test.
- Le README « cible » devient `docs/VISION.md` ; le README public reste honnête sur l'avancement.
- Planning en semaines numérotées, sans dates.
- Build via le Maven Wrapper (`./mvnw`) : version de Maven fixée dans le repo.
- Repo créé vide sur GitHub : le premier commit vient de la machine locale.
