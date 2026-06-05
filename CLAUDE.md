# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A reverse-engineered Spring PetClinic used to demonstrate **Spec-Driven Development (SDD) with the AI Unified Process (
AIUP)**. The point of the repo is the *workflow*: the specifications in `docs/` are the source of truth, and the
application code is generated/implemented from them.

The architecture is a **REST API backend (Spring Boot) + a React single-page frontend** that consumes it over HTTP/JSON.

The repo is currently **specs + scaffolding** — the specs are complete, but most of the application has not been
implemented yet:

- `backend/` is a Spring Boot skeleton (main class, DB schema, test config only). There are **no controllers, services,
  repositories, or REST endpoints yet**, and no committed jOOQ-generated code (it is generated at build time).
- `frontend/` is the **default Vite + React scaffold** (`App.tsx` is still the starter template). No PetClinic UI exists
  yet.

When implementing a feature, start from the matching use case in `docs/use_cases/` and the `docs/entity_model.md`.

## Repository layout

- `backend/` — Spring Boot 4 REST API + jOOQ + Flyway + PostgreSQL (Java 25, Maven)
- `frontend/` — React 19 + TypeScript + Vite SPA
- `docs/` — the specs that drive implementation:
    - `entity_model.md` — entities, attributes, validation rules, ER diagram (Mermaid)
    - `use_cases.puml` — PlantUML use case overview (actors: Visitor, Clinic User)
    - `use_cases/UC-0NN-*.md` — one detailed spec per use case (main/alternative flows, postconditions, business rules)

## Commands

### Backend (`backend/`)

Requires **Docker** — jOOQ classes are generated at build time by `testcontainers-jooq-codegen-maven-plugin`, which
spins up a `postgres:17-alpine` container, runs the Flyway migrations against it, and generates jOOQ sources into
`target/generated-sources/jooq`. A normal `mvn compile` therefore needs Docker running.

```bash
cd backend
./mvnw compile                 # generates jOOQ sources + compiles (needs Docker)
./mvnw test                    # runs tests against a Testcontainers Postgres
./mvnw test -Dtest=AiupPetclinicApplicationTests   # single test class
./mvnw spring-boot:run         # run the app (needs a configured datasource — see below)
```

Running the app locally: `application.properties` defines no datasource. Tests get Postgres via Testcontainers (
`@ServiceConnection`). To run the app the same way, launch `TestAiupPetclinicApplication` (in `src/test/java`), which
boots the app with the Testcontainers Postgres attached.

### Frontend (`frontend/`)

```bash
cd frontend
npm install
npm run dev        # Vite dev server
npm run build      # tsc -b && vite build
npm run lint       # eslint
npm run preview    # preview production build
```

## Backend architecture notes

- **REST API.** The backend exposes JSON endpoints consumed by the React SPA. Validation happens server-side on the
  request payloads; the React forms validate client-side before submitting. Errors are returned as HTTP status codes (
  e.g. 404, 500) with a JSON error body.
- **Database access is jOOQ, not JPA.** There are no entity classes — the schema in
  `src/main/resources/db/migration/V1__initial_schema.sql` is the source of truth, jOOQ generates typed records/tables
  from it, and repositories query through the jOOQ DSL. jOOQ records carry **no validation annotations** by design;
  validation lives in the API/application layer (per `entity_model.md`).
- **Flyway migrations are split by purpose:**
    - `src/main/resources/db/migration/V1__initial_schema.sql` — schema (ships with the app).
    - `src/test/resources/db/migration/V2__seed_reference_data.sql` — **test-only** seed data (vets, specialties, pet
      types, sample owners/pets/visits). It is on the test classpath only, so production runs start with an empty
      database. New schema migrations go in `main`; test fixtures go in `test`.
- **Generated jOOQ package** is `ai.unifiedprocess.demo.petclinic.database` (set in `pom.xml`), while hand-written code
  lives in `ai.unifiedprocess.petclinic`. Note this mismatch — imports of generated code cross package roots.
- **`@UseCase` annotation** (`src/test/java/.../UseCase.java`) is a test-only marker tying test methods back to a use
  case id / scenario / business rules from `docs/use_cases/`. Annotate tests with it to keep traceability between specs
  and tests (e.g. `@UseCase(id = "UC-009", scenario = "A1: Missing Description", businessRules = {"BR-001"})`).

## Domain model (from `entity_model.md`)

`OWNER 1—* PET *—1 PET_TYPE`, `PET 1—* VISIT`, and `VET *—* SPECIALTY` via the `VET_SPECIALTY` join table. Key rules to
preserve when implementing: pet name unique per owner; pet birth date not in the future; telephone matches `\d{10}`;
visit description required; visit date defaults to today; a visit can only be booked through the owner that owns the
pet.

## Working with this repo

These AIUP skills target this workflow — prefer them for spec and data-layer work:

- `aiup-core:reverse-engineer`, `use-case-spec`, `use-case-diagram`, `entity-model`, `requirements` — author/update the
  `docs/` artifacts.
- `aiup-vaadin-jooq:flyway-migration` — add Flyway migrations from the entity model (the migration/jOOQ guidance
  applies; ignore any Vaadin-specific parts).

When changing behavior, update the relevant `docs/` spec alongside the code so the spec stays the source of truth.
