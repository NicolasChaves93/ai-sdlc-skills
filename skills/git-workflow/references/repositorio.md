# Configuración, seguridad, GitHub y rescate

## Configuración de Git (una vez por equipo)
```bash
git config --global init.defaultBranch main
git config --global push.autoSetupRemote true      # Git 2.37+
git config --global push.followTags true
git config --global fetch.prune true
git config --global pull.rebase true               # o pull.ff only, si prefieres que falle al divergir
git config --global rebase.autoStash true
git config --global rerere.enabled true
git config --global merge.conflictstyle zdiff3     # Git 2.35+
git config --global commit.verbose true
git config --global core.editor "code --wait"
```

## Acceso y seguridad
- 2FA en GitHub. Autenticar con SSH o `gh auth login`; nunca tokens en comandos o archivos.
- `.gitignore` desde el primer commit (`.env`, llaves, dependencias, compilación).
- Secret scanning con push protection y Dependabot en todos los repositorios.
- Un secreto que llegó a un commit se revoca y se cambia; borrarlo del historial no basta.

## Repositorio nuevo
- Copiar [../assets/pull_request_template.md](../assets/pull_request_template.md) a `.github/pull_request_template.md`.

## Rulesets (Settings → Rules → Rulesets)
Disponibles en repositorios públicos con GitHub Free; en privados requieren Pro, Team o Enterprise Cloud.

| Regla | `develop` | `staging` | `main` |
|---|---|---|---|
| Requerir PR | sí | sí | sí |
| Aprobaciones | 1 | 1 | 1 (2 si el equipo lo permite) |
| Checks de CI obligatorios | sí | sí | sí |
| Conversaciones resueltas | sí | sí | sí |
| Bloquear force push y eliminación | sí | sí | sí |
| Historial lineal | sí | no | no |
| Commits firmados | opcional | opcional | recomendado |
| Saltarse las reglas | nadie | nadie | solo admins, en emergencias |

Además:
- `CODEOWNERS` para definir quién revisa cada parte.
- Check de CI que valide el ID en el título del PR y en el nombre de la rama.
- Merge queue solo cuando el volumen de PR lo justifique (el workflow debe escuchar `merge_group`).

## Rescate
| Situación | Comando |
|---|---|
| Descartar cambios de un archivo (irrecuperable) | `git restore <archivo>` |
| Sacar del staging sin perder cambios | `git restore --staged <archivo>` |
| Corregir el último commit no publicado | `git commit --amend` |
| Deshacer el último commit conservando cambios | `git reset --soft HEAD~1` |
| Deshacer un commit compartido | `git revert <hash>` |
| Cancelar merge o rebase | `git merge --abort` / `git rebase --abort` |
| Recuperar commits o ramas | `git reflog` y `git switch -c rama-recuperada <hash>` |
| Guardar a medias | `git stash push -m "wip"` y `git stash pop` |

## Útiles
- `git cherry-pick <h1> <h2>` (con conflictos: `git add` y `git cherry-pick --continue`).
- `git worktree add ../proyecto-hotfix <rama>` / `git worktree remove ../proyecto-hotfix`.
- `git log --graph --oneline --decorate --all`
- `git bisect start` · `bad` · `good <hash>` · `reset`
- `git branch -vv` · `git remote -v` · `git remote remove origin`
