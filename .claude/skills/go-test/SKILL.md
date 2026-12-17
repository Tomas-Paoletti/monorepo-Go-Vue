---
name: go-test
description: Escribir tests del backend Go en este repo - tests de dominio table-driven con fakes, tests de handlers Gin con httptest y fakes de las interfaces Catalog/Lists, y tests de repos contra Postgres. Usar al agregar tests, al cubrir un bug, o cuando una spec tiene "Plan de test". Para teoría general ver `golang-testing`.
---

# Tests del backend

Comando: `make test` (= `cd backend && go test ./...`). Recordá que `go test ./...` **compila
todos los paquetes**: si un `main.go` no compila, todo falla (ver `docs/fix-tests-build.md`).

## 1. Dominio (`internal/movie`, `internal/roulette`): table-driven, sin DB
- Mismo paquete (`package roulette`) para acceder a funciones no exportadas si hace falta.
- Dependencias no deterministas (azar, tiempo) se inyectan por interfaz y se fakean, como
  `fakeRand` en `internal/roulette/roulette_test.go`:
  ```go
  type fakeRand struct{ value int }
  func (r fakeRand) IntN(n int) int { return r.value }
  ```
- Forma estándar:
  ```go
  func TestApply(t *testing.T) {
      tests := []struct {
          name    string
          in      []movie.Movie
          filter  Filter
          want    []int
          wantErr error
      }{
          {name: "sin filtro devuelve todas", ...},
          {name: "nada matchea", ..., wantErr: ErrNoCandidates},
      }
      for _, tt := range tests {
          t.Run(tt.name, func(t *testing.T) {
              got, err := ...
              if !errors.Is(err, tt.wantErr) { t.Fatalf("err = %v, want %v", err, tt.wantErr) }
              ...
          })
      }
  }
  ```
- Nombres de casos en español, describiendo el comportamiento.

## 2. Handlers (`internal/api`): httptest + fakes de las interfaces
Las interfaces `Catalog` y `Lists` existen justamente para esto. Fake mínimo con funciones
configurables:
```go
type fakeLists struct {
    getFn func(ctx context.Context, id uuid.UUID) (list.List, error)
    // ... un campo por método que el test use; el resto panic("not implemented")
}
func (f *fakeLists) Get(ctx context.Context, id uuid.UUID) (list.List, error) { return f.getFn(ctx, id) }
```
Test:
```go
func TestGetList_NotFound(t *testing.T) {
    gin.SetMode(gin.TestMode)
    lists := &fakeLists{getFn: func(context.Context, uuid.UUID) (list.List, error) {
        return list.List{}, list.ErrNotFound
    }}
    r := NewServer(&fakeCatalog{}, lists).Router(nil)

    w := httptest.NewRecorder()
    req := httptest.NewRequest(http.MethodGet, "/api/v1/lists/"+uuid.NewString(), nil)
    r.ServeHTTP(w, req)

    if w.Code != http.StatusNotFound { t.Fatalf("status = %d, want 404", w.Code) }
    // verificar cuerpo: {"error":"list not found"}
}
```
Cubrir por endpoint: feliz, 400 (id/body inválido), 404 (centinela), 500 (error genérico del fake),
y la forma del JSON (camelCase, `[]` en vez de `null`).

Poné `var _ Lists = (*fakeLists)(nil)` para que el compilador avise si la interfaz cambia.

## 3. Repos (`internal/storage/gormdb`): contra Postgres real
- No mockear GORM. Tests de integración con build tag para no romper `go test ./...` sin DB:
  ```go
  //go:build integration
  ```
  Correr: `go test -tags=integration ./internal/storage/...` con `DATABASE_URL` de test.
- Alternativa (decisión pendiente, ver spec 003 "Plan de test"): testcontainers-go.
  Proponerlo, no agregarlo sin aprobación.
- Cada test crea sus datos y limpia (transacción con rollback o `TRUNCATE`).

## Reglas
- `t.Fatalf` cuando seguir no tiene sentido; `t.Errorf` para acumular.
- Mensajes `got X, want Y`.
- `t.Parallel()` solo en tests sin estado compartido.
- Sin `time.Sleep` en tests.
- `go test -race ./...` antes de cerrar cambios con goroutines (importador).
- Si el usuario usa testify más adelante, existe la skill externa `golang-stretchr-testify`
  (no instalada); hoy el repo usa la stdlib.
