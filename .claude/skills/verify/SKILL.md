---
name: verify
description: Definición de "terminado" del monorepo - corre formato, vet, lint, tests y type-check de backend Go y frontend Vue y reporta resultados reales. Usar antes de decir que una tarea está lista, antes de commitear, o cuando el usuario diga "verificá", "¿pasa todo?", "corré los checks".
---

# Verificación (definition of done)

Corré los checks **de verdad** y reportá la salida. Nunca digas "pasa" sin haberlo corrido. Si un
check no se puede correr (herramienta no instalada, sin DB), decilo explícito como "no corrido"
con el motivo, no como "ok".

Solo corré la parte que corresponde a lo que cambió (backend, frontend o ambos). En Windows sin
`make`, usá los comandos directos.

## Backend (`backend/`)

| # | Check            | Comando                                     | Notas |
|---|------------------|---------------------------------------------|-------|
| 1 | Formato          | `gofmt -l .`                                | Debe no imprimir nada. Si lista archivos: `gofmt -w <archivos>`. |
| 2 | Vet              | `go vet ./...`                              | |
| 3 | Lint             | `golangci-lint run ./...`                   | Solo si está instalado (`golangci-lint version`). Config: skill `golang-lint`. |
| 4 | Build            | `go build ./...`                            | |
| 5 | Tests            | `go test ./...`                             | |
| 6 | Race (opcional)  | `go test -race ./...`                       | Si se tocó código concurrente (importador). Requiere CGO. |
| 7 | Módulos          | `go mod tidy` y luego `git diff --exit-code go.mod go.sum` | Si cambió algo, avisar. |

## Frontend (`frontend/`)

| # | Check        | Comando                       | Notas |
|---|--------------|-------------------------------|-------|
| 1 | Tipos        | `npm run type-check`          | `vue-tsc --noEmit` |
| 2 | Lint         | `npm run lint`                | Solo si existe el script en `package.json`. |
| 3 | Tests        | `npm run test -- --run`       | Solo si existe el script (Vitest). |
| 4 | Build        | `npm run build`               | Si se tocó config de Vite/TS o rutas. |

## Contrato
Si el cambio tocó DTOs, rutas, `types.ts` o `api.ts`: correr la skill `api-contract-sync`.

## Spec
Si el trabajo viene de una spec: verificá que los criterios de aceptación cubiertos estén
tildados y que no queden `[NEEDS CLARIFICATION]` (CLAUDE.md).

## Reporte final

```
Backend:  gofmt ✅ · vet ✅ · lint ⏭ (no instalado) · build ✅ · test ✅ (12 ok)
Frontend: type-check ✅ · lint ⏭ (sin script) · test ⏭ (sin script) · build ✅
Contrato: ✅
```
Si algo falló: pegá el error relevante (no todo el log), la causa probable y el arreglo propuesto.
