# Skills de terceros (vendoreadas)

Copiadas tal cual en `.claude/skills/` (sin la carpeta `evals/`) para que queden versionadas y
funcionen sin marketplace. **No las edites ahí**: para adaptar algo al repo, escribilo en una
skill propia (las propias ganan cuando hay conflicto).

| Origen | Commit | Licencia | Skills copiadas |
|---|---|---|---|
| [samber/cc-skills-golang](https://github.com/samber/cc-skills-golang) | `545e9d9` (2026-12-01) | MIT (`LICENSE-samber-cc-skills-golang`) | `golang-error-handling`, `golang-testing`, `golang-database`, `golang-context`, `golang-concurrency`, `golang-structs-interfaces`, `golang-code-style`, `golang-lint`, `golang-security` |
| [vuejs-ai/skills](https://github.com/vuejs-ai/skills) | `198f0cd` (2026-10-23) | MIT (`LICENSE-vuejs-ai-skills`) | `vue-best-practices`, `vue-pinia-best-practices`, `vue-router-best-practices`, `vue-testing-best-practices`, `vue-debug-guides` |

Las skills de samber se referencian entre sí (ej. `golang-naming`, `golang-observability`,
`golang-continuous-integration`). Las que no están copiadas simplemente no se cargan; si alguna
hace falta, agregala con el mismo procedimiento.

## Actualizar

```bash
git clone --depth 1 https://github.com/samber/cc-skills-golang.git /tmp/samber
git clone --depth 1 https://github.com/vuejs-ai/skills.git /tmp/vue
# por cada skill: reemplazar .claude/skills/<skill>/ con /tmp/<repo>/skills/<skill>/ (sin evals/)
```
Revisá el diff antes de commitear: son instrucciones que el agente va a seguir.
Actualizá la tabla de commits de arriba.
