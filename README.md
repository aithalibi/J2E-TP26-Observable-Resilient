# TP26 — Rendre une chaîne d'appels observable et résiliente

Deux services liés par une dépendance forte : `book-service` ne peut pas répondre sans appeler `pricing-service`. Ce TP ajoute ce qui manque toujours au premier prototype — **savoir si la dépendance est saine** et **continuer à répondre quand elle ne l'est plus**.

## Topologie

```
book-service ──► pricing-service :8082 ──► prix
     │
     ▼
 MySQL 8.4 (bookdb, utilisateur bookuser)
```

Trois instances de `book-service` tournent simultanément, toutes sur le port interne `8081` :

| Conteneur | Port hôte | Rôle |
|---|---|---|
| `book-service-1` | `8081` | instance principale |
| `book-service-2` | `8083` → `8081` | deuxième instance du même code |
| `book-service-3` | `8084` → `8081` | troisième instance |

Elles partagent la **même base** : c'est ce qui rend le scénario de concurrence réaliste. Une instance isolée ne suffirait pas à prouver qu'un stock ne peut pas être survendu.

## Protection de l'appel sortant

Politique Resilience4j appliquée à l'instance `pricing` :

| Paramètre | Valeur | Conséquence |
|---|---|---|
| `maxAttempts` | 3 | une erreur transitoire est retentée |
| `waitDuration` | 300 ms | espacement entre deux essais |
| `slidingWindowSize` | 10 appels | base d'évaluation (COUNT_BASED) |
| `minimumNumberOfCalls` | 5 | pas de décision sur un échantillon trop court |
| `failureRateThreshold` | 50 % | seuil de déclenchement |
| `waitDurationInOpenState` | 10 s | durée avant réessai |
| `permittedNumberOfCallsInHalfOpenState` | 2 | sonde de reprise, très restrictive |

Deux garde-fous de conception : `minimumNumberOfCalls: 5` empêche le circuit de s'ouvrir sur un unique échec au démarrage, et `permittedNumberOfCallsInHalfOpenState: 2` évite de relancer tout le trafic vers un service encore instable.

## Observabilité

`management.endpoint.health.show-details: "always"` et `probes.enabled: true` rendent l'état de la dépendance SQL lisible directement :

```bash
curl http://localhost:8081/actuator/health
curl http://localhost:8081/actuator/circuitbreakers
curl http://localhost:8082/actuator/health
```

Les endpoint `circuitbreakers` et `retries` sont exposés : l'état `CLOSED` / `OPEN` / `HALF_OPEN` est donc vérifiable sans instrumenter le code.

## Concurrence sur le stock

`BookServiceTest` exerce 10 threads simultanés sur un stock de 4 unités et vérifie qu'aucune vente supplémentaire n'est acceptée. Sans verrou transactionnel, ce test échoue de façon intermittente — c'est justement l'intérêt de le conserver.

## Lancer

```bash
docker compose up -d --build
docker compose ps
```

Si la construction échoue sur la résolution DNS des dépendances Maven dans le conteneur de build, ajouter `--network=host` aux `docker build`, puis relancer le compose.

## Vérifier

![Base de données partagée par les instances](docs/01-shared-db.png)

![Détail de la sonde de santé](docs/02-health-details.png)

![Coupe-circuit à l'état ouvert](docs/03-circuitbreaker.png)

![Seconde instance de book-service](docs/04-instance-2.png)

## Tests

```bash
mvn -q test
```

`book-service` : 9 tests (`BookServiceTest` 6, `BookControllerTest` 3) · `pricing-service` : 4 tests (`PricingControllerTest`).

## Structure

```
book-service/       # appel sortant protégé + persistance du stock
pricing-service/    # calcul de prix
docker-compose.yml  # MySQL + 1 pricing + 3 books
docs/               # captures de vérification
```

Profils Spring de `book-service` : `application.yml` (base), `application-dev.yml`, `application-test.yml`, `application-docker.yml` (URL MySQL interne).

Stack : Spring Boot · Resilience4j · Actuator · MySQL 8.4 · Docker Compose
