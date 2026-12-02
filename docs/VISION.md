> **📌 Document de vision.** Ce fichier décrit le projet **tel qu'il sera à la `v1.0`** :
> les chiffres, les mesures et les exemples de réponses sont des **cibles**, pas des résultats.
> L'état réel du projet est dans le [README](../README.md) et dans [`HANDOFF.md`](HANDOFF.md).
> Les versions de la stack seront mises à jour en S01 · Séance 2 (Spring Boot 3.3 n'est plus proposé).

<p align="center">
  <img src="images/banner.png" alt="Author Graph API" width="700">
</p>

<h1 align="center">Author Graph API</h1>

<p align="center">
  <em>Le graphe des influences littéraires, servi par une API Java.</em>
</p>

<p align="center">
  <a href="https://github.com/Pierre679717/author-graph-api/actions"><img src="https://img.shields.io/github/actions/workflow/status/Pierre679717/author-graph-api/ci.yml?branch=main&style=flat-square&label=build&color=0f6b4f" alt="Build"></a>
  <img src="https://img.shields.io/badge/Java-21-0f6b4f?style=flat-square" alt="Java 21">
  <img src="https://img.shields.io/badge/Spring_Boot-3.3-0f6b4f?style=flat-square" alt="Spring Boot 3.3">
  <img src="https://img.shields.io/badge/PostgreSQL-16-0f6b4f?style=flat-square" alt="PostgreSQL 16">
  <img src="https://img.shields.io/badge/coverage-graph_≥80%25-a8620a?style=flat-square" alt="Coverage">
  <img src="https://img.shields.io/badge/license-MIT-666?style=flat-square" alt="MIT">
</p>

---

> **Qu'est-ce qui relie Kafka à Sartre ?**
>
> Cette API modélise les influences entre auteurs sous forme de graphe orienté pondéré,
> et répond à cette question en parcourant le graphe — avec six algorithmes écrits à la
> main, sans base graphe ni bibliothèque qui ferait le travail à ma place. Chaque arête
> porte sa source documentaire : une influence non sourçable n'entre pas dans le corpus.

```console
$ curl -s "localhost:8080/api/v1/paths?from=franz-kafka&to=jean-paul-sartre" | jq -r '.trail'

Franz Kafka ──(5, THEMATIQUE)──▶ Albert Camus ──(3, POLEMIQUE)──▶ Jean-Paul Sartre
```

---

## État du projet

| Épic | Contenu | Statut |
|---|---|---|
| A — Les fondations | Spring Boot, PostgreSQL, Flyway, CI, RFC 7807 | ⬜ à venir |
| B — Le corpus | Seed curaté, import Wikidata, validation | ⬜ à venir |
| C — Le moteur de graphe | Les six algorithmes + tests | ⬜ à venir |
| D — L'API REST | Endpoints, OpenAPI, sécurité, cache | ⬜ à venir |
| E — Reco & visualisation | Recommandation, exports, observabilité | ⬜ à venir |
| F — Le dressage | Docker, documentation, `v1.0` | ⬜ à venir |

Projet planifié sur 20 semaines, 80 micro-tâches, une par séance d'une heure.
Le détail du découpage et les décisions d'architecture sont dans [`docs/`](./).

---

## Sommaire

- [Vision](#vision)
- [Architecture](#architecture)
- [Stack](#stack)
- [Démarrage rapide](#démarrage-rapide)
- [Ce que chaque version apporte](#ce-que-chaque-version-apporte)
- [Le moteur de graphe](#le-moteur-de-graphe--le-cœur-du-projet)
- [Performance et robustesse](#performance-et-robustesse)
- [Stratégie de tests](#stratégie-de-tests)
- [Roadmap](#roadmap)
- [Réflexion d'architecture](#réflexion-darchitecture)
- [Structure du dépôt](#structure-du-dépôt)
- [Le portfolio](#le-portfolio)

---

## Vision

Un CRUD Spring Boot, tout le monde en a un. Ce projet existe pour montrer autre chose :
**la capacité à raisonner sur une structure de données et à écrire l'algorithme moi-même**,
là où un `MATCH shortestPath()` en Cypher aurait tout fait en une ligne.

Le domaine n'est pas décoratif. Les influences littéraires forment un graphe
naturellement **orienté** (Kafka influence Camus, l'inverse est impossible),
**pondéré** (toutes les influences ne se valent pas), **cyclique** (Sartre et Beauvoir
s'influencent mutuellement) et **non connexe** (des îlots littéraires isolés existent).
Ces quatre propriétés sont exactement celles qui rendent les algorithmes de graphe
intéressants — et celles qui font échouer une implémentation naïve.

Trois principes tiennent le projet :

**Les données sont sourcées.** Chaque arête porte une référence documentaire — préface,
entretien, notice Wikidata, correspondance. Une influence invérifiable n'entre pas, ou
entre marquée `DISPUTED`. Un validateur chronologique signale les incohérences
(une source née après la mort de sa cible).

**Les algorithmes sont écrits, pas importés.** Le package `graph` ne dépend d'aucun
framework, pas même de Spring. Il se teste sans contexte applicatif et sans base de
données.

**Les limites sont documentées.** [`docs/LIMITATIONS.md`](LIMITATIONS.md) dit ce que
le projet ne fait pas et pourquoi. C'est un argument, pas un aveu.

---

## Architecture

```
┌──────────────────────────────────────────────────────────────────┐
│                            CLIENTS                                │
│         Swagger UI  ·  Bruno  ·  Angular (phase 2)                │
└───────────────────────────────┬──────────────────────────────────┘
                                │ HTTP / JSON
┌───────────────────────────────▼──────────────────────────────────┐
│  web/         Controllers · DTO · ProblemDetail (RFC 7807)        │
│               Validation des bornes · Rate limiting               │
├──────────────────────────────────────────────────────────────────┤
│  service/     Orchestration · Cache Caffeine · Reload à chaud     │
├──────────────────────────────────────────────────────────────────┤
│  graph/       ★  LE MOTEUR — zéro dépendance framework            │
│                                                                   │
│               AuthorGraph — liste d'adjacence, en mémoire         │
│               ├─ BreadthFirstSearch      O(V+E)                   │
│               ├─ DijkstraShortestPath    O((V+E)·log V)           │
│               ├─ AllPathsFinder          O(b^d) borné             │
│               ├─ CycleDetector           O(V+E)                   │
│               ├─ TopologicalSort (Kahn)  O(V+E)                   │
│               └─ PageRank                O(k·E)                   │
├──────────────────────────────────────────────────────────────────┤
│  repository/  Spring Data JPA                                     │
├──────────────────────────────────────────────────────────────────┤
│  domain/      Entités JPA  ·  Records immuables                   │
└───────────────────────────────┬──────────────────────────────────┘
                                │ JDBC
                       ┌────────▼─────────┐      ┌──────────────────┐
                       │   PostgreSQL 16  │◄─────│  Wikidata SPARQL │
                       │   author         │import│  propriété P737  │
                       │   influence      │      │ « influencé par »│
                       └──────────────────┘      └──────────────────┘
```

Le graphe vit **en mémoire**, reconstruit depuis PostgreSQL au démarrage. Ce choix est
documenté dans [`docs/adr/ADR-001-in-memory-graph.md`](adr/) — voir aussi la
[réflexion d'architecture](#réflexion-darchitecture) plus bas.

---

## Stack

| Couche | Techno | Version | Rôle |
|---|---|---|---|
| Langage | Java | 21 (LTS) | records, pattern matching, streams |
| Framework | Spring Boot | 3.3.x | Web, Validation, Data JPA, Actuator |
| Build | Maven | 3.9+ | cycle de vie, dépendances |
| Base | PostgreSQL | 16 | persistance du corpus |
| Migrations | Flyway | 10.x | versionnement du schéma |
| Tests | JUnit 5 · AssertJ | 5.10 / 3.25 | unitaires et intégration |
| Tests DB | Testcontainers | 1.19+ | PostgreSQL jetable en CI |
| Couverture | JaCoCo | 0.8+ | seuil 80 % sur `graph` |
| Cache | Caffeine | 3.x | mémorisation des chemins |
| Doc API | springdoc-openapi | 2.5+ | Swagger UI |
| Métriques | Micrometer · Actuator | — | santé et instrumentation |
| Format | Spotless | 2.x | style imposé, vérifié en CI |
| Données | Wikidata SPARQL | — | enrichissement du corpus |
| Conteneurs | Docker · Compose | v2 | livrable reproductible |
| CI | GitHub Actions | — | build et tests à chaque push |
| Visualisation | Graphviz · GraphML | — | exports Gephi, yEd |

---

## Démarrage rapide

Trois commandes, aucune installation de Java ni de PostgreSQL requise.

```bash
git clone https://github.com/Pierre679717/author-graph-api.git
cd author-graph-api
docker compose up -d
```

Le corpus se charge au premier démarrage. Vérifie que tout est en place :

```bash
curl -s localhost:8080/api/v1/graph/stats | jq
```

```json
{ "authors": 312, "influences": 847, "density": 0.0087, "components": 4 }
```

Puis la requête qui donne son nom au projet :

```bash
curl -s "localhost:8080/api/v1/paths?from=franz-kafka&to=jean-paul-sartre" | jq
```

```json
{
  "found": true,
  "algorithm": "BFS",
  "hops": 2,
  "nodes": [
    { "slug": "franz-kafka",      "displayName": "Franz Kafka",      "birthYear": 1883 },
    { "slug": "albert-camus",     "displayName": "Albert Camus",     "birthYear": 1913 },
    { "slug": "jean-paul-sartre", "displayName": "Jean-Paul Sartre", "birthYear": 1905 }
  ],
  "edges": [
    { "from": "franz-kafka",  "to": "albert-camus", "weight": 5, "type": "THEMATIQUE",
      "sourceRef": "Camus, « L'Espoir et l'absurde dans l'œuvre de Kafka », 1942" },
    { "from": "albert-camus", "to": "jean-paul-sartre", "weight": 3, "type": "POLEMIQUE",
      "sourceRef": "Polémique Les Temps modernes, 1952" }
  ]
}
```

La documentation interactive est sur **http://localhost:8080/swagger-ui.html**.
La collection [Bruno](../api-collection/) rejoue un scénario complet en trente secondes.

---

## Ce que chaque version apporte

| Tag | Livrable | Ce qu'il prouve |
|---|---|---|
| `v0.1-corpus` | Schéma Flyway, seed curaté de 80 auteurs, import Wikidata, validateur chronologique | Modélisation relationnelle, rigueur sur la donnée |
| `v0.2-engine` | Les six algorithmes, couverts à 80 %, documentés avec leur complexité | **Algorithmique** — le cœur du projet |
| `v0.3-api` | Endpoints REST, pagination, RFC 7807, OpenAPI, cache, reload à chaud | Conception d'API, concurrence |
| `v0.4-reco` | Moteur de recommandation expliqué, exports GraphML/DOT/d3, métriques | Produit, observabilité |
| `v1.0` | `docker compose up` sur machine vierge, documentation complète | Livrabilité |

---

## Le moteur de graphe — le cœur du projet

C'est la partie non triviale, et celle qu'il faut lire en premier.

### La structure

Le graphe est une **liste d'adjacence** doublée d'un index inverse, parce que les deux
sens sont parcourus : qui cet auteur a-t-il influencé, et qui l'a influencé.

```java
public final class AuthorGraph {
    private final Map<Long, List<InfluenceEdge>> outbound;
    private final Map<Long, List<InfluenceEdge>> inbound;
    private final Map<String, Long> slugIndex;
    private final Map<Long, AuthorNode> nodes;
}
```

Aucune annotation, aucune dépendance Spring. Ce package se teste sur un graphe jouet
construit à la main, sans base de données ni contexte applicatif.

### La subtilité que personne ne voit venir

Une influence de poids **5** est *forte*. Or Dijkstra cherche le chemin de **coût
minimal**. Passer le poids tel quel inverse la sémantique : l'algorithme fuirait les
influences fortes.

Il faut transformer le poids en coût :

```java
// Une influence forte doit représenter une distance COURTE.
// weight 5 (très forte)  →  cost 0.20
// weight 1 (très faible) →  cost 1.00
private static double cost(InfluenceEdge edge) {
    return 1.0 / edge.weight();
}
```

Le choix entre `1/weight` et `6 - weight` n'est pas cosmétique : il change les chemins
retournés. Le premier écrase les écarts entre influences fortes, le second les traite
linéairement. Le raisonnement complet est dans
[`docs/ALGORITHMS.md`](ALGORITHMS.md).

### Le test qui prouve que j'ai compris

Le test le plus important du projet ne vérifie pas qu'un algorithme marche. Il vérifie
que **BFS et Dijkstra ne donnent pas la même réponse** :

```java
@Test
void bfs_and_dijkstra_diverge_on_weighted_graph() {
    // A ──(1, faible)──▶ B ──(1, faible)──▶ D     2 sauts, influence ténue
    // A ──(5, forte)───▶ C ──(5, forte)───▶ E ──(5)──▶ D   3 sauts, lignée solide

    assertThat(bfs.find(graph, "a", "d").hops()).isEqualTo(2);
    assertThat(dijkstra.find(graph, "a", "d").hops()).isEqualTo(3);
}
```

Le chemin le plus court n'est pas le plus significatif. C'est toute la différence entre
« ces deux auteurs sont proches dans le graphe » et « voici la lignée qui les relie
vraiment ».

### Les pièges traités

| Piège | Ce qui casse sans traitement | Réponse |
|---|---|---|
| Cycles d'influence | BFS boucle indéfiniment | Ensemble de visités, testé explicitement |
| Graphe non connexe | Exception ou boucle | `found: false` en **200**, pas une erreur |
| Explosion combinatoire | `/paths/all` sature la JVM | `maxDepth` plafonné à 6, `limit` à 100 |
| Dangling nodes | PageRank ne converge pas | Redistribution du score résiduel |
| Reload concurrent | Lectures sur un graphe à moitié construit | `AtomicReference`, permutation atomique |

---

## Performance et robustesse

Mesures sur le corpus complet, 4 vCPU, 2 Go de heap.

| Endpoint | Mécanisme | Cible |
|---|---|---|
| `GET /paths` | BFS en mémoire | < 5 ms |
| `GET /paths/weighted` | Dijkstra + `PriorityQueue` | < 15 ms |
| `GET /paths/all` | DFS borné, profondeur ≤ 6 | < 200 ms |
| `GET /graph/influential` | PageRank pré-calculé au chargement | < 2 ms |
| `POST /recommendations` | BFS multi-source + cache Caffeine | < 30 ms |
| Chargement du graphe | Au démarrage, depuis PostgreSQL | < 800 ms |
| Reload à chaud | Construction à côté puis permutation | zéro interruption |

Les endpoints coûteux sont protégés par un rate limiting par IP. Les erreurs sortent
toutes au format **ProblemDetail (RFC 7807)**, sans jamais exposer de trace
d'exécution. Les métriques Micrometer sont exposées sur `/actuator/metrics`, et un
`HealthIndicator` maison bascule en `DOWN` si le graphe est vide.

---

## Stratégie de tests

| Niveau | Outils | Périmètre | Exigence |
|---|---|---|---|
| Unitaire — graphe | JUnit 5, AssertJ | Les six algorithmes sur graphes jouets | **≥ 80 %** de couverture |
| Cas limites | JUnit 5 | Cycles, non-connexité, auto-référence, slug inconnu | un test par piège |
| Bornes | `assertTimeout` | Explosion combinatoire de `/paths/all` | temps maîtrisé |
| Intégration — données | Testcontainers | Migrations, contraintes SQL, repositories | PostgreSQL réel |
| Intégration — web | MockMvc | Codes HTTP, format d'erreur, validation | 200 / 400 / 404 / 429 |
| Charge | k6 | 100 requêtes concurrentes sur `/paths` | pas de dégradation |

**Règle du projet : aucun algorithme n'est commité sans son test.** Le package `graph`
est ce qu'on va lire en premier ; il doit être irréprochable.

---

## Roadmap

**`v1.0` — L'API** *(20 semaines)*

- [ ] **Épic A** — Fondations : Spring Boot, PostgreSQL, Flyway, CI, RFC 7807
- [ ] **Épic B** — Corpus : seed curaté, import Wikidata, validation chronologique
- [ ] **Épic C** — Moteur : BFS, Dijkstra, DFS borné, cycles, tri topologique, PageRank
- [ ] **Épic D** — API : endpoints, pagination, OpenAPI, sécurité, cache, reload
- [ ] **Épic E** — Reco et visualisation : scoring expliqué, GraphML, DOT, métriques
- [ ] **Épic F** — Dressage : Docker, README, démo, tag `v1.0`

**Phase 2 — Le front Angular** *(10 à 12 semaines)*

- [ ] Recherche d'auteurs et sélection de lectures aimées
- [ ] Recommandations avec leur justification
- [ ] Visualisation interactive du graphe (d3-force), alimentée par `/graph/export?format=d3`

**`v2.0` — La comparaison Neo4j** *(4 à 5 semaines)*

- [ ] Les mêmes requêtes en Cypher, sur une branche dédiée
- [ ] Benchmark comparatif documenté : mémoire, latence, lisibilité
- [ ] Article : « J'ai implémenté les parcours à la main, puis mesuré face à Neo4j »

**`v3.0` — La recherche full-text**

- [ ] Indexation Elasticsearch des œuvres du domaine public (Project Gutenberg)
- [ ] Recherche sémantique et highlighting, reliée au graphe d'auteurs

---

## Réflexion d'architecture

**Pourquoi pas Neo4j, alors que c'est fait pour ça ?**
Justement parce que c'est fait pour ça. Une requête `shortestPath()` en Cypher aurait
résolu le problème central en une ligne, et le projet n'aurait plus rien prouvé sinon
que je sais lire une documentation. J'ai écrit les parcours pour comprendre ce qu'ils
font. Neo4j revient en `v2.0` — en comparaison mesurée, ce qui est un exercice plus
intéressant que de l'adopter d'emblée.

**Pourquoi pas du SQL récursif (`WITH RECURSIVE`) ?**
Viable pour un parcours simple. Mais Dijkstra pondéré et PageRank en SQL sont
illisibles et lents, et il aurait fallu deux implémentations selon l'algorithme. Un
seul modèle en mémoire, un seul langage.

**Pourquoi charger tout le graphe en RAM ?**
Le corpus tient dans une dizaine de mégaoctets, et il est lu des milliers de fois pour
une écriture. Payer un aller-retour base à chaque saut d'un BFS serait absurde. À
partir de quelques centaines de milliers de nœuds, ce choix ne tiendrait plus : il
faudrait partitionner le graphe ou passer sur une base graphe — et c'est précisément
le seuil que l'ADR documente.

**Et si le graphe change pendant qu'on le lit ?**
C'est le vrai piège du reload à chaud. Le nouveau graphe est construit **à côté**, puis
une `AtomicReference` bascule d'un coup. Les lectures en cours terminent sur l'ancien
graphe, cohérent jusqu'au bout ; les suivantes voient le nouveau. Aucun verrou sur le
chemin de lecture.

**Une influence, c'est subjectif. Comment on en fait une donnée ?**
On ne prétend pas à l'objectivité. On exige une **source** et on assume une
**pondération déclarée**. Une arête porte sa référence documentaire et un niveau de
confiance (`ATTESTED`, `PROBABLE`, `DISPUTED`). Le lecteur peut contester une arête
précise — c'est exactement ce qu'on veut, et c'est pour ça que la source est dans la
réponse de l'API, pas seulement dans la base.

**Qu'est-ce qui changerait en production ?**
Un cache distribué plutôt que Caffeine en local, pour que plusieurs instances partagent
les chemins calculés. Le reload déclenché par un événement plutôt que par un appel
d'administration. Et une désambiguïsation des homonymes, qui est aujourd'hui la
première limite du corpus.

---

## Structure du dépôt

```
author-graph-api/
├── src/main/java/com/leterminaletlaplume/authorgraph/
│   ├── config/          Configuration Spring, properties typées
│   ├── domain/          Entités JPA et records immuables
│   ├── graph/        ★  Le moteur — aucune dépendance framework
│   │   ├── AuthorGraph.java
│   │   ├── path/        BFS, Dijkstra, AllPathsFinder
│   │   ├── analysis/    CycleDetector, TopologicalSort, PageRank
│   │   └── reco/        Scoring multi-source
│   ├── repository/      Spring Data JPA
│   ├── service/         Orchestration, cache, reload
│   └── web/             Controllers, DTO, gestion d'erreurs
├── src/main/resources/db/migration/   Migrations Flyway
├── src/test/java/                     JUnit 5, Testcontainers
├── data/seed/           authors.csv · influences.csv (corpus curaté)
├── api-collection/      Collection Bruno versionnée
├── docs/
│   ├── ARCHITECTURE.md      Les couches et leur justification
│   ├── ALGORITHMS.md     ★  Les six algorithmes et leur complexité
│   ├── DATA-SOURCES.md      Ce qui qualifie une influence
│   ├── BENCHMARKS.md        Mesures BFS vs Dijkstra, charge
│   ├── LIMITATIONS.md    ★  Ce que le projet ne fait pas
│   ├── JOURNAL.md           Journal de bord hebdomadaire
│   └── adr/                 Décisions d'architecture
├── scripts/seed.sh      Reconstruction complète du corpus
├── docker-compose.yml
└── Dockerfile           Multi-stage, runtime JRE
```

---

## Le portfolio

Ce dépôt est le troisième volet d'un portfolio en trois projets, chacun prouvant une
compétence distincte :

| Projet | Compétence | Stack |
|---|---|---|
| [CoFocus](https://github.com/Pierre679717) | Front, composants, formulaires, tests E2E | Angular |
| [BankBridge](https://github.com/Pierre679717) | Modernisation de legacy, ponts COBOL ↔ Java, IA | COBOL · Java · Spring |
| **Author Graph API** | **Algorithmique, modélisation, conception d'API** | **Java · Spring Boot · PostgreSQL** |

Le front Angular de la phase 2 les reliera : il consommera cette API avec les techniques
travaillées sur CoFocus.

---

<p align="center">
  <sub><b>Le Terminal et la Plume</b><br>
  Pierre · Toulouse · <a href="https://github.com/Pierre679717">@Pierre679717</a><br>
  <em>Licence MIT</em></sub>
</p>
