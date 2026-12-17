---
name: api-contract-sync
description: Verifica que el contrato HTTP esté sincronizado en las tres puntas del monorepo - spec (docs/specs), DTOs y rutas Go (backend/internal/api) y tipos/llamadas TS (frontend/src/features/*/types.ts y api.ts). Usar después de cambiar un endpoint o DTO, antes de cerrar una feature full-stack, o cuando el usuario diga "chequeá el contrato" / "¿front y back coinciden?".
---

# Sincronización del contrato API (spec ↔ Go ↔ TS)

Esta skill **reporta**; no corrige sola. Si las tres fuentes discrepan, la spec manda
(CLAUDE.md) — y si la spec parece la equivocada, PARÁ y preguntá.

## Fuentes

| Punta    | Dónde                                                                 |
|----------|-----------------------------------------------------------------------|
| Spec     | `docs/specs/*.md`, secciones "Contrato"                               |
| Rutas Go | `backend/internal/api/api.go` (`Server.Router`)                       |
| DTOs Go  | `backend/internal/api/dto.go` (`xxxResponse`, `xxxRequest`)           |
| Handlers | `backend/internal/api/handlers_*.go` (wrapper `gin.H{...}`, status)   |
| Tipos TS | `frontend/src/features/*/types.ts`                                    |
| Llamadas | `frontend/src/features/*/api.ts`                                      |

## Procedimiento

1. **Rutas**: listá cada `v1.<METHOD>("<path>", ...)` del router. Para cada una buscá:
   - la función en algún `api.ts` que la llama (método + path), y
   - el endpoint en una spec.
   Reportá rutas sin consumidor, llamadas del front a rutas inexistentes y rutas sin spec.

2. **Campos**: para cada DTO de Go, compará contra su espejo TS:
   - nombre del tag `json` ↔ nombre de propiedad TS (exacto, camelCase);
   - tipo: `int/float64` → `number`, `string`/`uuid`/`time.Time` → `string`,
     `[]T` → `T[]`, `bool` → `boolean`;
   - opcionalidad: `omitempty` o puntero ↔ `?` en TS; sin `omitempty` ↔ requerido;
   - `binding:"required"` en requests ↔ campo requerido en el parámetro TS.

3. **Envoltorios y status**: el handler responde `gin.H{"lists": out}` → `api.ts` debe tipar
   `http.get<{ lists: List[] }>` y desenvolver `data.lists`. Revisá también `204` (sin cuerpo)
   y `201`.

4. **Errores**: el cuerpo de error es `{ "error": string }`. Verificá que la spec liste los mismos
   códigos que el handler realmente devuelve (400/404/422/500).

## Reporte

Tabla única:

| Endpoint / Tipo | Spec | Go | TS | Problema | Evidencia (archivo:línea) |

Clasificá cada fila: ✅ ok · ⚠️ difiere · ❌ falta. Al final, la lista de cambios propuestos
agrupados por punta, y preguntá cuál aplicar. **No edites hasta que el usuario elija.**
