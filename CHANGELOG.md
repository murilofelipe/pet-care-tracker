# Changelog

All notable changes to this project will be documented in this file.
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.2.0] - 2026-12-10
### Added
- **Camada de frontend**: SPA Vue 3 (Vite + TypeScript, Pinia, Vitest, ESLint e Prettier) em `frontend/`, ainda sobre o esqueleto gerado pelo `create-vue` (componentes de boas-vindas), sem telas de pets.
- **Docker**: builds multi-stage para o backend (Java 21) e o frontend (Node 20); `docker-compose.yml` com `petcare-api`, `frontend-app` (porta `8082` para o `80` do contêiner) e PostgreSQL 16, alcançando o Kafka do projeto vizinho por `host.docker.internal:9092`.
- **Makefile** unificado para backend, frontend e Docker (`make up`, `make down`, `make test`, `make install-frontend`, `make dev-frontend` e outros).
- Backlog, plano de versionamento e README bilíngue (PT-BR e EN).
### Changed
- Políticas de CORS e mapeamento de portas ajustados para o desenvolvimento local.
- Estrutura do backend reorganizada em `backend/`.

## [0.1.0] - 2026-07-05
### Added
- Initial full-stack core release: Spring Boot 3 API with Java 21, Vue 3 SPA frontend (Vite + TS), PostgreSQL 16 database, Kafka Kraft event-driven message flow and Testcontainers integration.
