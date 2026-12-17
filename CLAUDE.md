# CLAUDE.md

Guía para agentes trabajando en este monorepo.

## Specs

- La spec en `docs/specs/` es la fuente de verdad del requerimiento.
- Si el código contradice la spec, PARÁ y preguntá cuál está bien. No resuelvas solo.
- Si algo de la spec es ambiguo o tiene 2+ interpretaciones, mostrámelas. No elijas.
- Antes de codear: confirmá el plan y esperá aprobación.
- Al terminar: resolvé los marcadores `[NEEDS CLARIFICATION]` que queden y dejá registradas en la spec las decisiones que tomaste.
- Para crear specs: `make spec ARGS="new <nombre>"` (o `/spec-new`). Para validarlas, la skill
  `spec-validate`. Ver `ai-tools/README.md`.

## Skills de Go y Vue (`.claude/skills/`)

Las skills **propias** codifican las convenciones de este repo y ganan sobre las externas cuando
hay conflicto.

| Tarea | Skill propia | Complemento externo |
|---|---|---|
| Endpoint nuevo / cambiar handler o DTO | `go-endpoint` | `golang-structs-interfaces`, `golang-context` |
| Tablas, columnas, índices (GORM) | `go-model` | `golang-database` |
| Errores: crear, envolver, mapear a HTTP | `go-errors` | `golang-error-handling` |
| Tests del backend | `go-test` | `golang-testing` |
| Feature del frontend (vista, store, api) | `vue-feature` | `vue-best-practices`, `vue-pinia-best-practices`, `vue-router-best-practices` |
| Tests del frontend | — | `vue-testing-best-practices` |
| Bug/warning de Vue | — | `vue-debug-guides` |
| ¿Front, back y spec coinciden? | `api-contract-sync` | — |
| Antes de decir "listo" | `verify` | `golang-lint`, `golang-security` |

Estilo general de Go: `golang-code-style`. Concurrencia (importador): `golang-concurrency`.
Origen y actualización de las externas: `.claude/third-party/README.md`.

## Comandos

- Backend: `make test` · `cd backend && go vet ./...` · `gofmt -l .`
- Frontend: `cd frontend && npm run type-check` · `npm run build`
- En Windows sin `make`, ver los comandos en el `Makefile`.
