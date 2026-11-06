Outside material that shaped how Lambda Campsite is built. Each entry says what it is, what we took from it, and where that shows up in the project.

## Replay (Sashreek's summer project)

- Repo: https://github.com/Sashreek007/Replay
- Repository pattern example: `replay-engine/src/main/java/com/replay/replay_engine/incident/IncidentStore.java` and `incident/postgres/PostgresIncidentStore.java`
- CI pipeline: `.github/workflows/ci.yml`

I built Replay over summer 2026 to get ready for CMPUT 301. I expected the course to be in Java, so I wrote it as a Java/Spring Boot service with Postgres behind it. The course turned out to be Kotlin and Jetpack Compose, but most of what I learned carried over to Lambda Campsite anyway.

It is where I used the repository pattern for the first time. The things I took from it:

- The rest of the app talks to an interface, like `IncidentStore`, not to the database. The interface only has the operations the app needs, such as `findById`, `findRecent` and `save`.
- One class implements that interface for the real database, like `PostgresIncidentStore`, and it is the only place that knows the database exists. Swapping the storage means writing one new class.
- Because the app depends on the interface, tests can hand the controller a fake and run without a database.

That is the shape our repositories follow. `CampsiteRepository` is the interface, `FirestoreCampsiteRepository` is the Firestore version, unit tests use a fake, and `AppContainer` is the single place that picks which one runs.

Replay is also where I first set up testing and CI properly. It has a JUnit suite with integration tests that run against a real Postgres in a container instead of mocks, and a GitHub Actions workflow that builds and runs every test on each push, so a broken change shows up before review. Our `android-ci.yml`, the test layers in `docs/testing.md`, and the rule that tests pass before a pull request is opened come from that setup.

## Grokking System Design Fundamentals (Design Gurus)(Sashreek's summer learning)

- Course: https://www.designgurus.io/course/grokking-system-design-fundamentals
- Project built alongside it: https://github.com/Sashreek007/mint

I worked through this course the same summer I built Replay. To understand backend systems properly instead of just reading about them, I built mint alongside it: an API key and quota service in Go with a Redis cache in front of Postgres, rate limiting done in a Redis Lua script, and Prometheus and Grafana for metrics. That is where the course's ideas about caching, rate limiting and batching writes got used for real, and where I measured whether they actually helped.

None of that material is used directly in Lambda Campsite. There is no load balancer, cache or custom index in a course project on Firebase, and I did not try to force one in. What the course and mint changed was how I think about a backend before writing it: what data each screen actually needs, which reads are hot, what has to happen inside one transaction, and what breaks if two users act at the same time. Those questions shaped the Firestore layout, the lottery and booking transactions, and the decision to keep writes small and merge-only. The course taught the way of thinking, not the code.