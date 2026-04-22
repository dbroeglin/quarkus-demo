---
applyTo: "**"
description: How to scaffold and structure new Quarkus applications in this workspace (Gradle + Kotlin DSL).
---

# Quarkus Application Creation

Authoritative instructions for creating new Quarkus apps in this workspace. Follow these conventions so agents and humans produce consistent, predictable results.

## 1. Prerequisites

Verify tooling before scaffolding. If any are missing, stop and ask the user — do not silently install.

```bash
quarkus --version   # Quarkus CLI (required)
java -version       # JDK 21+ (LTS)
```

If the Quarkus CLI is unavailable, fall back to the code.quarkus.io zip:

```bash
curl -Ls "https://code.quarkus.io/d?b=GRADLE&j=21&g=dev.domtoso&a=<app_name>&e=rest&e=rest-jackson" -o app.zip
```

…but prefer installing the CLI (SDKMAN: `sdk install quarkus`) and using it.

## 2. Naming & Package Conventions

- **Base package:** `dev.domtoso.<app_name>`
  - `<app_name>` is lowercase, no hyphens, no underscores (e.g. `orderservice`, not `order-service`).
  - If the human-facing project name contains hyphens (e.g. `order-service`), collapse them for the package (`dev.domtoso.orderservice`) but keep the hyphenated form for the Gradle `artifactId` / project directory.
- **Group ID (Gradle `group`):** `dev.domtoso`
- **Artifact ID / directory:** the hyphenated project name (e.g. `order-service`).
- **Source layout:**
  - `src/main/java/dev/domtoso/<app_name>/...`
  - `src/test/java/dev/domtoso/<app_name>/...`
  - `src/main/resources/application.properties` (or `application.yaml` if `quarkus-config-yaml` is added)

## 3. Scaffolding Command (Gradle, Kotlin DSL)

Default command — use this unless the user overrides an option:

```bash
quarkus create app dev.domtoso:<app_name> \
  --gradle-kotlin-dsl \
  --java-version=21 \
  --package-name=dev.domtoso.<app_name> \
  --extension='rest,rest-jackson'
```

Notes:
- `--gradle-kotlin-dsl` selects Gradle with `build.gradle.kts` (preferred over the Groovy DSL).
- `--package-name` **must** be set explicitly; otherwise Quarkus derives it from the artifactId and hyphens leak into the package name.
- Keep the artifact ID (the part after `:`) hyphenated for readability.
- Pass extensions as a comma-separated list; no spaces.

### Common extension bundles

| Use case | Extensions |
|---|---|
| REST API (JSON) | `rest,rest-jackson` |
| REST + OpenAPI / Swagger UI | `rest,rest-jackson,smallrye-openapi` |
| Persistence (PostgreSQL) | `hibernate-orm-panache,jdbc-postgresql,flyway` |
| Reactive persistence | `hibernate-reactive-panache,reactive-pg-client` |
| Messaging (Kafka) | `messaging-kafka` |
| Security (OIDC) | `oidc` |
| Observability | `micrometer-registry-prometheus,opentelemetry` |
| Config in YAML | `config-yaml` |
| Testing | `junit5` (default), `rest-assured` (default for REST) |

Add extensions after scaffolding with:

```bash
cd <app_name>
quarkus ext add <extension>[,<extension>...]
```

## 4. Post-Scaffold Checklist

Run these in order from the new project directory. Surface errors to the user — do not paper over them.

```bash
# 1. Verify project structure
ls -la
find src -maxdepth 4 -print

# 2. Confirm it builds
./gradlew --no-daemon build -x test

# 3. Run tests (Dev Services auto-start Testcontainers where applicable)
./gradlew --no-daemon test

# 4. Smoke-test dev mode (run async/detached, then curl)
#    quarkus dev   -- or --   ./gradlew --no-daemon quarkusDev
# Wait for "Listening on" then:
curl -sf http://localhost:8080/q/health
```

Stop dev mode with `kill <pid>` using the specific PID. Do **not** use `pkill`/`killall`.

## 5. Baseline Files to Add / Verify

After scaffold, ensure these exist. Create them if missing.

- **`.gitignore`** — include `build/`, `.gradle/`, `.quarkus/`, `*.iml`, `.idea/`, `out/`
- **`README.md`** — project summary, how to run (`quarkus dev`), how to test, how to build a native image
- **`src/main/resources/application.properties`** — keep defaults explicit:
  ```properties
  quarkus.application.name=<app_name>
  quarkus.http.port=8080
  %dev.quarkus.log.level=INFO
  ```
- **`.github/copilot-instructions.md`** (optional) — project-specific overrides of these defaults.

## 6. Agentic Development Guidance

When an agent is asked to build, modify, or extend a Quarkus app in this workspace:

1. **Prefer the Quarkus CLI** (`quarkus dev`, `quarkus ext add`, `quarkus build`) over raw Gradle tasks — it applies the correct flags and respects the platform BOM.
2. **Use Dev Services.** Do not hard-code DB / Kafka / Redis URLs for tests; let Quarkus start Testcontainers in `%test` / `%dev` profiles.
3. **Use profile-scoped config** (`%dev.`, `%test.`, `%prod.`) instead of branching in code.
4. **Build-time vs runtime config.** Treat every `quarkus.*` property as build-time unless documented otherwise; changing it requires a rebuild.
5. **Long-running commands.** `quarkus dev`, `./gradlew quarkusDev`, and native builds are long-running. Start them async/detached and verify readiness via `/q/health` before proceeding.
6. **Native builds are expensive.** Only run `quarkus build --native` when explicitly requested.
7. **Testing style.**
   - Unit: plain JUnit 5.
   - Integration (JVM): `@QuarkusTest`.
   - Integration (packaged/native): `@QuarkusIntegrationTest`.
   - HTTP: REST Assured (`RestAssured.given().when().get(...).then()...`).
8. **Dependency injection:** CDI (`@ApplicationScoped`, `@Inject`). Avoid `new` for services.
9. **REST:** use `quarkus-rest` (Jakarta REST). Do not mix with the legacy `resteasy-classic` stack.
10. **Persistence:** prefer Panache (`PanacheEntity` / `PanacheRepository`) over raw JPA boilerplate.
11. **Reactive types:** SmallRye Mutiny (`Uni`, `Multi`). Do not introduce Project Reactor.
12. **Logging:** JBoss Logging via `org.jboss.logging.Logger`. Do not add Logback.
13. **Java version:** 21. Do not downgrade without asking.
14. **Never commit** `build/`, `.gradle/`, `.quarkus/`, `target/`, or any `application-*.properties` containing secrets.
15. **Definition of done:** `./gradlew build` (or `quarkus build`) is green and the relevant tests pass.

## 7. Useful Project URLs (dev mode)

- App: `http://localhost:8080/`
- Dev UI: `http://localhost:8080/q/dev/`
- Health: `http://localhost:8080/q/health`
- Metrics: `http://localhost:8080/q/metrics` (if `micrometer` added)
- OpenAPI: `http://localhost:8080/q/openapi` — Swagger UI: `http://localhost:8080/q/swagger-ui`

## 8. Decision Defaults (when the user hasn't specified)

| Question | Default |
|---|---|
| Build tool | Gradle, Kotlin DSL |
| Java version | 21 |
| Group ID | `dev.domtoso` |
| Package | `dev.domtoso.<app_name>` |
| REST stack | `quarkus-rest` + `quarkus-rest-jackson` |
| Config format | `.properties` (switch to YAML only if requested) |
| DB (if needed) | PostgreSQL + Flyway + Panache |
| Tests | JUnit 5 + REST Assured |

If the user requests something that conflicts with these defaults, follow the user — but confirm briefly for non-trivial conflicts (e.g. Maven instead of Gradle, Java 17 instead of 21).
