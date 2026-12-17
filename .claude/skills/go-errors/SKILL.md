---
name: go-errors
description: Captura y manejo de errores en el backend Go de ESTE repo (dominio → storage → api → cmd). Usar al escribir o revisar código Go que crea, envuelve, compara, loguea o traduce errores a HTTP, al agregar un handler que responde 4xx/5xx, o cuando el usuario pida "revisá el manejo de errores". Para teoría general complementar con `golang-error-handling`.
---

# Manejo de errores en el backend (convenciones del repo)

Esta skill codifica **cómo se manejan los errores en este repo**. La teoría general (custom
types, `errors.As`, `errors.Join`, panic/recover, slog) está en la skill `golang-error-handling`;
cuando haya conflicto, **gana esta**.

## El flujo por capas

```
dominio (internal/movie, internal/list, internal/roulette)
   └─ define errores CENTINELA: var ErrNotFound = errors.New("list not found")
storage (internal/storage/gormdb)
   └─ TRADUCE errores de GORM/Postgres a centinelas del dominio; envuelve el resto con %w
api (internal/api)
   └─ MAPEA centinelas → código HTTP con errors.Is; LOGUEA solo los 5xx
cmd/* (main)
   └─ único lugar con log.Fatal / os.Exit
```

### 1. Dominio: centinelas
- Un `var ErrXxx = errors.New("<sujeto> <problema>")` por condición que la capa de arriba
  necesita distinguir. Mensaje en inglés, minúscula, sin punto.
- Viven en el paquete de dominio (ej. `list.ErrNotFound` en `internal/list/list.go`), **nunca**
  en `gormdb`: así `api` los detecta sin importar storage.
- Funciones puras devuelven el centinela directo (`roulette.ErrNoCandidates`).
- Si el caller necesita datos del error (ej. qué campo es inválido), usar un tipo
  `type ValidationError struct{ Field string }` + `errors.As`.

### 2. Storage: traducir y envolver
- `gorm.ErrRecordNotFound` → centinela del dominio:
  ```go
  if errors.Is(err, gorm.ErrRecordNotFound) {
      return list.List{}, list.ErrNotFound
  }
  if err != nil {
      return list.List{}, fmt.Errorf("getting list: %w", err)
  }
  ```
- `Delete`/`Update` sobre algo inexistente: GORM **no** devuelve error. Mirar
  `tx.RowsAffected == 0` y devolver el centinela (ver `ListRepo.Delete`).
- Violaciones de constraints de Postgres: inspeccionar con `errors.As(err, &pgErr)`
  (`*pgconn.PgError` de `github.com/jackc/pgx/v5/pgconn`, que ya es dependencia indirecta):
  - `23503` foreign_key_violation → `ErrNotFound` del recurso referenciado.
  - `23505` unique_violation → un `ErrConflict` / `ErrAlreadyExists` del dominio.
- Contexto del wrap: gerundio + sujeto, minúscula, sin "failed to"/"error":
  `"getting movie %d: %w"`, `"adding movie to list: %w"`. Incluir ids si ayudan a debuggear.
- Nunca loguear en storage. Devolver y listo.

### 3. API: mapear a HTTP
- Tabla de mapeo (mantenerla sincronizada con las specs `docs/specs/00X-*.md`):

  | Error                         | HTTP | Helper                          |
  |-------------------------------|------|---------------------------------|
  | id de URL inválido            | 400  | `parseListID` / `respondError`  |
  | `ShouldBindJSON` falla        | 400  | `respondError(c, 400, "...")`   |
  | `*.ErrNotFound`               | 404  | `notFound(c, "... not found")`  |
  | `roulette.ErrNoCandidates`    | 422  | `respondError`                  |
  | conflicto / duplicado         | 409  | `respondError`                  |
  | `context.Canceled`            | —    | no responder 500; el cliente se fue |
  | cualquier otro                | 500  | ver "Logging de 5xx"            |

- Siempre `errors.Is` / `errors.As`. **Nunca** comparar `err.Error()` con strings.
- El cuerpo de error es siempre `{"error": "<mensaje>"}` vía `respondError`. El mensaje al
  cliente es genérico ("could not get list"); **el detalle interno nunca viaja al cliente**.
- Después de `respondError` → `return`. Un handler que responde dos veces es un bug.

### 4. Logging de 5xx (hoy falta — ver "Deuda conocida")
Un 500 sin log es un error tragado. Patrón objetivo:
```go
// respondInternal loguea el error real y responde un mensaje genérico.
func respondInternal(c *gin.Context, msg string, err error) {
    slog.ErrorContext(c.Request.Context(), msg,
        "err", err, "method", c.Request.Method, "path", c.FullPath())
    respondError(c, http.StatusInternalServerError, msg)
}
```
Regla: **manejar O devolver, nunca las dos**. Si devolvés el error, no lo logueás; lo loguea
quien finalmente lo maneja (el handler).

### 5. cmd/
- `log.Fatalf("<etapa>: %v", err)` solo en `main()`. Nada en `internal/` llama a `log.Fatal`,
  `os.Exit` ni `panic` por errores esperables.
- `http.ErrServerClosed` no es error (ver `cmd/api/main.go`).

## Reglas de captura (checklist)

- [ ] Ningún `err` ignorado. Si es a propósito: `_ = f.Close() // solo lectura, no importa`.
- [ ] Todo error que sube una capa lleva contexto (`%w`), salvo centinelas del dominio que se
      devuelven tal cual a propósito.
- [ ] `%w` cuando el caller puede necesitar inspeccionarlo; `%v` si no querés exponer el tipo
      (ej. errores de una librería que no es parte de tu contrato).
- [ ] Sin log-and-return.
- [ ] `defer` que puede fallar (Close de un writer, Commit) → capturar el error:
      `defer func() { err = errors.Join(err, f.Close()) }()` con retorno nombrado.
- [ ] Goroutines: usar `errgroup.WithContext` (`golang.org/x/sync/errgroup`) para propagar el
      primer error y cancelar el resto. Un `panic` dentro de una goroutine tira el proceso:
      no hay recover que lo salve desde afuera.
- [ ] `panic` solo para invariantes de programación (bug), nunca para input del usuario o de la DB.
- [ ] Gin: `gin.Default()` ya trae `Recovery()`; si se pasa a `gin.New()`, agregarlo.
- [ ] Importador / procesamiento de lotes: acumular con `errors.Join` si conviene seguir, o cortar
      al primero si no. Decidirlo explícito y comentarlo.

## Testing de errores

- Fakes de `api.Catalog` / `api.Lists` que devuelven el centinela → test del handler con
  `httptest` verificando **status y cuerpo** (ver skill `go-test`).
- En tests de dominio/storage: `if !errors.Is(err, list.ErrNotFound) { t.Fatalf(...) }`.
- Testear el camino de error, no solo el feliz: cada fila de la tabla de mapeo debería tener un test.

## Lint que lo hace cumplir
En `.golangci.yml` (ver skill `golang-lint`): `errcheck`, `errorlint` (uso de `%w`/`errors.Is`),
`wrapcheck` (errores externos sin envolver), `nilerr`, `err113` (opcional, exige centinelas).

## Deuda conocida (detectada 2026-12-17, NO resuelta)

Antes de arreglar cualquiera, contrastar con la spec correspondiente y preguntar (CLAUDE.md):

1. **500 sin log**: todos los handlers responden 500 sin registrar `err`
   (ej. `internal/api/handlers_movies.go` `searchMovies`). → introducir `respondInternal`.
2. **`POST /lists/:id/movies` con lista o película inexistente → 500** en vez de 404: la FK de
   Postgres falla (`23503`) y `ListRepo.AddMovie` lo devuelve genérico. La spec 004 solo dice
   `204` e idempotente; **no define** el caso inexistente → ambigüedad a resolver con `spec-validate`.

Comportamiento intencional (no es deuda): `DELETE /lists/:id/movies/:movieID` responde `204`
aunque la película no esté en la lista, porque la spec 004 define `204` sin `404`. Por eso
`ListRepo.RemoveMovie` no mira `RowsAffected`.
