---
name: 'Chore / refactor'
about: 'Mantenimiento, refactor, tests, docs, rendimiento, deps o configuración'
title: 'chore(scope): '
labels: ['chore']
---

<!-- Título: cambia "chore" por refactor, test, docs o perf si encaja mejor. Scope opcional → data, domain, ui, di, weather, location, settings. -->

## 🔧 Descripción

<!-- Qué hay que hacer: refactor, actualización de deps, configuración, docs... -->

## Motivación

<!-- Por qué ahora. Deuda técnica, requisito de CI, seguridad, etc. -->

## Alcance

<!-- Qué se toca y qué NO se toca. Importante para que Claude Code no se vaya por las ramas. -->

```
app/src/main/java/com/gago/weatherapp/...
```

## Criterios de aceptación

- [ ] <!-- AC 1 -->
- [ ] Pasan `./gradlew testDebugUnitTest`, `./gradlew lintDebug` y `./gradlew assembleDebug`
- [ ] Sin cambios de comportamiento observable (si aplica)

## Restricciones

<!-- Añade las propias de esta tarea: versiones mínimas, compatibilidad, archivos que NO modificar. -->

- No editar `app/lint-baseline.xml` a mano: se regenera.
- No tocar `versionCode` / `versionName`: los sube el workflow de release.
- No subir `kotlin` sin confirmar antes que CodeQL soporta esa versión (ver `CLAUDE.md`).
- No commitear secretos (`secrets.properties`, `google-services.json`, keystores).

## Referencias

<!-- Links a docs, PRs relacionados, issues padre o de los que depende. -->
