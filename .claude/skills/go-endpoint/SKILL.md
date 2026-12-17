---
name: go-endpoint
description: Receta para agregar o modificar un endpoint HTTP del backend Go (Gin) respetando la arquitectura del repo - dominio, interfaz del lado del consumidor, handler + DTO, repo gormdb, wiring en cmd/api, test y contrato en la spec. Usar cuando haya que crear/cambiar una ruta en /api/v1, un handler o un DTO.
---

# Agregar un endpoint al backend

Precondición: existe una spec en `docs/specs/` con el contrato del endpoint (método, ruta,
request, response, códigos de error). Si no existe o tiene `[NEEDS CLARIFICATION]`, PARÁ y
sugerí `/spec-new` o la skill `spec-validate`.

## Arquitectura (no romperla)

```
internal/<dominio>   dominio puro: structs + reglas + errores centinela. Sin gin, sin gorm.
internal/api         HTTP: define las INTERFACES que necesita (Catalog, Lists) + handlers + DTOs.
internal/storage/gormdb  implementa esas interfaces con GORM. No importa api.
cmd/api/main.go      wiring: único lugar que conoce gormdb Y api.
```
`api` nunca importa `gormdb`; `gormdb` nunca importa `api`. Ambos importan el dominio.

## Pasos, en orden

1. **Dominio** (`internal/<dominio>/`): si hace falta lógica (filtros, validación, cálculo),
   va acá como función pura y testeable. Errores nuevos → centinela (ver skill `go-errors`).

2. **Interfaz en `internal/api/api.go`**: agregá el método a `Catalog`/`Lists` (o una interfaz
   nueva si es otro agregado). Firma: `ctx context.Context` primero, tipos del dominio, `error` último.
   Mantenela chica: solo lo que la API necesita.

3. **DTOs en `internal/api/dto.go`**:
   - Request: `xxxRequest` con tags `json:"camelCase"` y `binding:"required"` donde aplique.
   - Response: `xxxResponse` + `toXxxResponse(dominio)`. Slices nil → `[]T{}` (JSON `[]`, no `null`).
     uuid → `.String()`. Campos opcionales → `omitempty`.
   - JSON siempre en camelCase (el frontend lo espeja en `types.ts`).

4. **Handler** en `internal/api/handlers_<recurso>.go`, método de `*Server`:
   ```go
   // POST /api/v1/lists/:id/xxx
   func (s *Server) doXxx(c *gin.Context) {
       id, ok := parseListID(c)       // 400 si el id es inválido
       if !ok { return }
       var req xxxRequest
       if err := c.ShouldBindJSON(&req); err != nil {
           respondError(c, http.StatusBadRequest, "<campo> is required")
           return
       }
       out, err := s.lists.Xxx(c.Request.Context(), id, req.Field)
       if errors.Is(err, list.ErrNotFound) { notFound(c, "list not found"); return }
       if err != nil { respondError(c, http.StatusInternalServerError, "could not xxx"); return }
       c.JSON(http.StatusOK, toXxxResponse(out))
   }
   ```
   - Siempre `c.Request.Context()` hacia abajo.
   - Respuestas colección envueltas: `gin.H{"lists": out}`. Sin cuerpo → `c.Status(204)`.
   - Creación → `201`.

5. **Ruta** en `Server.Router` dentro del grupo `v1`. Si el método HTTP es nuevo, agregalo a
   `AllowMethods` en `middleware.go` (CORS).

6. **Repo** en `internal/storage/gormdb/<x>_repo.go`: `r.db.WithContext(ctx)`, traducir
   `gorm.ErrRecordNotFound` → centinela, envolver el resto con `%w`, mapear filas con
   `toDomain()` (ver skill `go-model`). Verificá que `*XxxRepo` sigue cumpliendo la interfaz:
   `var _ api.Lists = (*ListRepo)(nil)` **en un test** o en `cmd/api` (no en gormdb, para no
   importar api).

7. **Wiring** en `cmd/api/main.go` si hay repo/dependencia nueva.

8. **Tests** (skill `go-test`): test del handler con fake + `httptest`, cubriendo feliz, 400, 404, 500.

9. **Contrato**: actualizá la spec (sección Contrato) y avisá que el frontend necesita
   `types.ts`/`api.ts` nuevos (skill `vue-feature`), o corré `api-contract-sync`.

10. **Verificar**: skill `verify`.

## Errores comunes
- Poner lógica de negocio en el handler en vez del dominio.
- Devolver structs de `gormdb` o del dominio directo en `c.JSON` (siempre DTO).
- Olvidar el `return` después de `respondError`.
- Agregar un método a la interfaz y no al fake de los tests → no compila `go test ./...`.
