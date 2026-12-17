---
name: go-model
description: Agregar o modificar tablas, columnas, índices o relaciones del backend Go con GORM (modelos de persistencia, AutoMigrate, mapper a dominio). Usar al tocar internal/storage/gormdb/models.go, migraciones, o cuando una feature necesita guardar datos nuevos.
---

# Modelos y migraciones con GORM

Fuente de verdad del esquema: `docs/specs/001-schema-migrations.md`. Si el cambio no está en una
spec, PARÁ y pedí que se especifique.

## Separación clave
- `gormdb.Movie`, `gormdb.List`, … = **filas** (persistencia). Tags `gorm`, punteros para NULL.
- `movie.Movie`, `list.List` = **dominio**. Sin tags, sin punteros, valores "cero" = sin dato.
- El mapper (`mapper.go`, métodos `toDomain()`) es la única frontera entre ambos.
  Nunca devolver un struct de `gormdb` fuera del paquete.

## Pasos

1. **Modelo** en `models.go`:
   - `TableName()` explícito (no depender de la pluralización de GORM).
   - Columna nullable → puntero (`*string`, `*int`, `*time.Time`). NOT NULL → valor + `not null`.
   - Nombre de columna explícito con `column:` si no es el snake_case obvio (`tmdb_id`).
   - PK uuid: `type:uuid;primaryKey;default:gen_random_uuid()` (requiere `pgcrypto`).
   - Arrays: `pq.StringArray` + `type:text[]`.
   - Índices: `index:idx_<tabla>_<col>` con `type:gin` / `sort:desc` / `priority:N` (compuestos).
   - FK: campo de relación + `foreignKey:XxxID;constraint:OnDelete:CASCADE` cuando corresponda.
   - Comentario en español explicando qué mapea.

2. **Registrar** en `Models()` respetando el orden de FKs (referenciadas primero).

3. **Extensiones**: si el índice/default necesita una extensión nueva, agregala a la lista de
   `Migrate()` (se crean ANTES de AutoMigrate).

4. **Mapper**: `func (r Xxx) toDomain() dominio.Xxx` + `toDomainSlice` si hay listados. Punteros
   nil → valor cero.

5. **Correr** `make migrate` (o `cd backend && go run ./cmd/migrate`) dos veces: tiene que ser
   idempotente (la segunda corrida no cambia nada).

## Límites de AutoMigrate (avisale al usuario si aplican)
AutoMigrate **solo agrega**: crea tablas, columnas e índices nuevos. **No** borra columnas, no
renombra, no cambia tipos de forma segura y no hace data migrations. Para eso hace falta un paso
manual (`db.Migrator().RenameColumn`, SQL explícito) o pasar a migraciones versionadas
(golang-migrate/goose). Esa decisión es de arquitectura: proponerla, no tomarla.

## Consultas (repos)
- Siempre `r.db.WithContext(ctx)`.
- Parámetros con `?`, nunca `fmt.Sprintf` con input del usuario (SQL injection; ver `golang-security`).
- `ILIKE` + índice trgm para búsqueda por texto; `&&` (overlap) para `text[]`.
- Errores: ver skill `go-errors` (ErrRecordNotFound → centinela, RowsAffected en Delete, PgError).
- Detalle general de DB en Go: skill `golang-database`.
