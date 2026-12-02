# Author Graph API — Note de passation

> Ce fichier dit où en est le projet. Mets-le à jour à la fin de chaque séance (2 minutes).
> Version de référence : `docs/HANDOFF.md` dans le repo. Copie dans le Contexte du projet
> Claude Author Graph API : remplace-la quand elle a beaucoup changé.

## Où j'en suis

- **Version :** V1 — l'API
- **Semaine :** S01 — séances 1 et 2 faites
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

**S01 · Séance 3 — PostgreSQL dans Docker**
1. `docker ps` d'abord : vérifier qu'aucun autre projet n'occupe les ports 8080 et 5432.
2. `docker-compose.yml` avec PostgreSQL 16 (volume nommé, port 5432).
3. **Réactiver les 3 dépendances commentées dans `pom.xml`** (repère : `Disabled until S01 session 3`) :
   `spring-boot-starter-data-jpa`, `postgresql`, `spring-boot-starter-data-jpa-test`.
4. `application.yml` avec la datasource et les profils `dev` / `test` (remplace `application.properties`).
5. `./mvnw verify` vert, l'app démarre et se connecte.
- Commit prévu : `build: add postgres docker compose stack`

**Ensuite :** S01 · Créneau long — structure de packages + `docs/ARCHITECTURE.md`.

## Dernière séance

- **Séance :** S01 · Séance 2 — Bootstrap Spring Boot
- **Carte :** S01 · Séance 2
- **Commit poussé :** `feat: bootstrap spring boot application` (47c0c43)
- **Ce que j'ai compris :** —

## Points bloquants

- Aucun pour Author Graph.
- ⚠️ Hors projet : le conteneur `vite-gourmand-app` redémarrait en boucle (`Restarting (1)`).
  Les 3 conteneurs Vite&Gourmand ont été arrêtés (`docker stop`, données conservées).
  À regarder avant la soutenance RNCP.

## Environnement

- WSL2 Ubuntu · Java 21.0.13 · Docker 29.4.1
- Maven via le wrapper `./mvnw` → Maven 3.10.2 (le Maven système 3.8.7 n'est pas utilisé).
- GitHub CLI connecté en HTTPS (compte Pierre679717, scopes `repo` et `workflow`).
- `init.defaultBranch = main` configuré en global.
- Projet généré par cette commande (reproductible) :
  ```bash
  curl -s https://start.spring.io/starter.zip -d type=maven-project -d language=java \
    -d bootVersion=4.2.0 -d javaVersion=21 -d groupId=com.leterminaletlaplume \
    -d artifactId=author-graph-api -d name=author-graph-api \
    -d packageName=com.leterminaletlaplume.authorgraph \
    -d dependencies=web,validation,data-jpa,actuator,postgresql,lombok \
    -o /tmp/author-graph-api.zip
  ```

## Décisions prises

- Graphe en mémoire + PostgreSQL, pas Neo4j (ADR-001) ; Neo4j = V2 en comparaison (ADR-002).
- Chaque influence porte une source documentaire (ADR-003).
- Aucun algorithme commité sans son test.
- Le README « cible » devient `docs/VISION.md` ; le README public reste honnête sur l'avancement.
- Planning en semaines numérotées, sans dates.
- Build via le Maven Wrapper (`./mvnw`) : version de Maven fixée dans le repo.
- Repo créé vide sur GitHub : le premier commit vient de la machine locale.
- **Spring Boot 4.2.0** au lieu de 3.3 (3.3 et 3.5 ne sont plus supportées) : dernière version stable,
  jamais de SNAPSHOT. Conséquence : le starter web s'appelle `spring-boot-starter-webmvc`, et chaque
  starter a son `-test`. Section « Stack » de `docs/VISION.md` à mettre à jour (Spring Boot 4.2,
  Flyway, Testcontainers) au fil de l'épic A.
- **JPA et PostgreSQL désactivés jusqu'à la séance 3** : une dépendance arrive avec ce qui la rend
  utile (sans base, Spring refuse de démarrer et le test `contextLoads` échoue).
