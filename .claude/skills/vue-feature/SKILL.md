---
name: vue-feature
description: Crear o extender una feature del frontend Vue 3 de este repo (src/features/<dominio>/ con types.ts, api.ts, store Pinia, vistas, componentes y ruta) respetando sus convenciones - cliente HTTP único, stores setup-syntax, Tailwind dark. Usar al agregar pantallas, llamadas a la API o estado en el frontend. Para teoría general ver `vue-best-practices` y `vue-pinia-best-practices`.
---

# Features del frontend

Stack: Vue 3.5 + `<script setup lang="ts">` + Vite + Pinia (setup stores) + Vue Router 4 +
Tailwind 3 + axios. Specs del front: `docs/specs/006-*`, `007-*`.

## Estructura de una feature

```
src/features/<dominio>/
  types.ts          interfaces que ESPEJAN los DTO del backend (internal/api/dto.go)
  api.ts            funciones async que llaman al backend vía `http`
  stores/<dom>.ts   store Pinia (setup syntax)
  <Nombre>View.vue  vistas ruteadas
  components/       componentes de presentación de la feature
src/shared/         lo que usan 2+ features (http.ts, componentes genéricos)
```

## Reglas por capa

### types.ts
- Comentario arriba: `// Espejo de <xxxResponse> del backend.`
- Campos en camelCase, idénticos a los tags `json` de Go. `omitempty` en Go → `?` en TS.
- `uuid` y `time.Time` → `string`.
- Si cambia el DTO de Go, cambia acá (skill `api-contract-sync`).

### api.ts
- **Los componentes nunca usan axios directo**: solo `import { http } from '@/shared/http'`
  (baseURL `/api/v1`, Vite proxea a :8080).
- Una función por endpoint, tipada, que desenvuelve la respuesta:
  ```ts
  export async function getLists(): Promise<List[]> {
    const { data } = await http.get<{ lists: List[] }>('/lists')
    return data.lists
  }
  ```

### Store Pinia (`stores/<dom>.ts`)
- `defineStore('<dom>', () => { ... })` (setup syntax), `ref` para estado, funciones async para
  acciones, return explícito.
- Patrón `loading` + `error` con `try/finally` (ver `features/movies/stores/movies.ts`).
  El mensaje de error al usuario va en español.
- Después de una mutación, la fuente de verdad es el backend: recargar o actualizar localmente
  de forma consistente (spec 007 "Estado derivado vs servidor").
- En componentes: `const { a, b } = storeToRefs(store)` para estado; acciones directo de `store`.

### Vistas y componentes
- `<script setup lang="ts">`, `defineProps<{...}>()` y `defineEmits<{ evt: [arg: T] }>()` tipados.
- Componentes de presentación no conocen la API: reciben props, emiten eventos
  (ver `MovieCard.vue`).
- Carga inicial: `onMounted(store.fetchAll)`.
- Estados visibles: cargando / vacío / error / con datos.
- Comentario breve en español arriba del script explicando la responsabilidad.

### Estilos (Tailwind, tema oscuro)
- Fondo `bg-slate-950`, cards `rounded-lg border border-slate-800 bg-slate-900`, texto
  secundario `text-slate-400`, acción primaria `bg-indigo-600 hover:bg-indigo-500`,
  inputs `border-slate-700 bg-slate-900 focus:border-indigo-500`.
- Sin CSS propio salvo en `assets/main.css`.

### Ruta
En `src/router/index.ts`, lazy: `component: () => import('@/features/<dom>/XxxView.vue')`,
con `name` en kebab-case. Si va en el menú, agregar `RouterLink` en `App.vue`.

## Formato
Prettier del repo: sin `;`, comillas simples, `printWidth: 100`, trailing commas.

## Verificación
`cd frontend && npm run type-check` como mínimo; después skill `verify`.
