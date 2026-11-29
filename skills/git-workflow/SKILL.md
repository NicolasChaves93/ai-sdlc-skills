---
name: git-workflow
description: Use before any Git or GitHub versioning action in any project - creating a branch, committing, pushing, opening or merging a Pull Request, promoting develop/staging/main, hotfix, tagging, releasing, setting up a new repository, or recovering from a Git mistake. Defines branch names, Conventional Commits in Spanish with a work ID, merge methods and semantic versioning.
---

# Flujo de trabajo para versionar

Convención para todos los proyectos. Última revisión: noviembre 2026.

## Principios
- `main` siempre estable y desplegable.
- Ramas cortas: horas o pocos días. Se eliminan después del merge.
- Todo cambio entra por Pull Request, con revisión y checks en verde.
- Todo cambio tiene un ID (tarea, HU o bug) en la rama, los commits y el PR.
- Nunca secretos en el repositorio.
- Lo repetible (pruebas, reglas de ramas, releases) lo hace GitHub.

## Reglas para el agente
- Commit, push, PR, merge, tag y release: solo cuando el usuario lo pida o ya lo haya autorizado. Esta convención dice **cómo** hacerlos, no da permiso.
- **El ID no se inventa.** Si no aparece en la tarea, las historias o el tablero, pregúntalo; si no existe, se crea primero en el tablero.
- Antes de actuar mira el repositorio (`git status`, `git branch -a`, `git remote -v`). Si le falta `develop` o `staging`, o no tiene remoto, dilo y acuerda cómo seguir; no crees ramas permanentes ni remotos por tu cuenta.
- `git add` por archivo, nunca `git add .` a ciegas (`git add -p` es interactivo: es para el usuario).
- Revisa `git status` y `git diff --staged` antes de cada commit.
- No reescribas historial publicado ni muevas tags publicados.

## Ramas
Permanentes (nunca se trabaja directamente sobre ellas):

| Rama | Uso | Recibe de |
|---|---|---|
| `main` | Producción; aquí van tags y releases | `staging`, `hotfix/*` |
| `staging` | Pre-producción y validación | `develop` |
| `develop` | Integración | `feature/*`, `fix/*`, `improvement/*` |

Temporales:

| Prefijo | Para | Sale de | Entra a | Commit |
|---|---|---|---|---|
| `feature/` | Funcionalidad nueva | `develop` | `develop` | `feat` |
| `fix/` | Error | `develop` | `develop` | `fix` |
| `improvement/` | Mejora o refactor | `develop` | `develop` | `refactor`, `perf` |
| `hotfix/` | Urgencia en producción | `main` | `main`, luego `develop` | `fix` |

Formato: `prefijo/ID-descripcion-corta`, descripción en minúsculas con guiones, ID tal como está en el tablero.
IDs: `HU-123` (historia), `TAR-78` (tarea), `BUG-45` (bug). Si el tablero del proyecto usa otros prefijos, usa los suyos. Un `BR-XX` es una regla de negocio, no el ID del trabajo.

Ejemplos: `feature/HU-123-login-con-google`, `fix/BUG-45-corrige-error-login`, `hotfix/BUG-91-pago-duplicado`.

Otro modelo solo si cambia el contexto y el usuario lo decide: sin `staging` y varios despliegues diarios con buenas pruebas, `main` más ramas cortas; software con varias versiones soportadas, Gitflow con `release/*`.

## Commits
```
<tipo>(<alcance opcional>): <descripción en imperativo> (<ID>)

<cuerpo opcional: qué y por qué>

<pie opcional: Refs: <ID>, BREAKING CHANGE: ...>
```
Tipos: `feat`, `fix`, `refactor`, `perf`, `docs`, `test`, `build`, `ci`, `style`, `chore`.

- En español; asunto de máximo ~72 caracteres, sin punto final.
- El ID va siempre al final del asunto, entre paréntesis.
- Un commit = un cambio lógico.
- Versión: `fix` sube PATCH; `feat` sube MINOR; `!` o `BREAKING CHANGE` sube MAJOR.

Ejemplos: `feat(auth): añade login con Google (HU-123)`, `fix(pagos): evita cobro duplicado al reintentar (BUG-45)`, `feat(api)!: cambia el formato de /usuarios (HU-131)`.

## Paso a paso
1. `git switch develop && git pull`
2. `git switch -c feature/HU-123-login-con-google`
3. Commits pequeños.
4. Al día mientras trabajas y antes de pedir revisión: `git fetch origin && git rebase origin/develop && git push --force-with-lease` (solo en tu rama; nunca `--force`). Conflictos: `git add <archivo>` y `git rebase --continue`.
5. PR a `develop`, en borrador desde temprano. El título sigue el formato de commit con ID (con squash será el mensaje final):
   `gh pr create --base develop --draft --title "feat(auth): añade login con Google (HU-123)" --body "Refs: HU-123"`
   Usa la plantilla del repositorio si existe. Con GitHub Issues añade `Closes #N`. Pega el enlace del PR en la tarea del tablero.
6. Mínimo 1 aprobación, checks en verde y conversaciones resueltas. La revisión se responde con commits nuevos.
7. Squash and merge, eliminar la rama; en local `git switch develop && git pull && git branch -d <rama>`.
8. PR `develop` → `staging` (merge commit) y despliegue a pruebas.
9. Validar en `staging`; un error se corrige con `fix/*` desde `develop`.
10. PR `staging` → `main` (merge commit); tag y release.

**Hotfix:** `hotfix/*` desde `main`, PR a `main` (squash), tag PATCH y release. Después sincronizar `develop` (`git switch develop && git pull && git merge main && git push`) y `staging` si tiene cambios pendientes. Si `develop` está protegida, esa sincronización va por PR con merge commit.

| Merge | Método | Requisitos |
|---|---|---|
| ramas de trabajo → `develop` | Squash | 1 aprobación, checks |
| `develop` → `staging` | Merge commit | checks, QA |
| `staging` → `main` | Merge commit | aprobación, validado en staging |
| `hotfix/*` → `main` | Squash | aprobación, checks |

Nunca squash entre ramas permanentes: divergen y generan conflictos repetidos.

## Versiones y releases
SemVer `MAJOR.MINOR.PATCH`. `vX.Y.Z` en `main` (producción); `vX.Y.Z-rc.N` en `staging`.
```bash
git switch main && git pull
git tag -a v1.5.0 -m "Release 1.5.0"
git push origin v1.5.0
gh release create v1.5.0 --generate-notes
```
Un tag publicado no se mueve ni se reemplaza: se crea una versión nueva.

## Trazabilidad
`git log --oneline --grep="HU-123"` · `git branch -a --list "*HU-123*"` · `git blame <archivo>` y `git show <hash>` · `git log v1.4.0..v1.5.0 --oneline`

## Repositorio nuevo, seguridad, GitHub y rescate
Lee [references/repositorio.md](references/repositorio.md) al configurar un equipo o repositorio, proteger ramas o recuperar algo.
