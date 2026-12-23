---
name: 'Feature / tarea'
about: 'Nueva funcionalidad o mejora'
title: 'feat(scope): '
labels: ['enhancement']
---

<!-- Título: scope opcional → data, domain, ui, di, weather, location, settings. Sin scope: "feat: ..." -->

## 🎯 Objetivo

<!-- Qué debe hacer esta feature y por qué aporta valor. 1-3 oraciones. -->

## Contexto

<!-- Cómo funciona hoy, capas afectadas (domain → data → ui → di) y decisiones previas que importan. -->

## Solución propuesta

<!-- Enfoque por capas, si ya lo tienes claro. Si hay varias opciones o falta decidir algo, dilo aquí. -->

## Criterios de aceptación

- [ ] <!-- AC 1 -->
- [ ] <!-- AC 2 -->
- [ ] Tests unitarios nuevos o actualizados si cambia la lógica
- [ ] Pasan `./gradlew testDebugUnitTest`, `./gradlew lintDebug` y `./gradlew assembleDebug`

<!-- Solo si toca UI; borra lo que no aplique. -->

- [ ] Textos en `values`, `values-es` y `values-fr`, sin strings hardcodeados
- [ ] Previews añadidas o revisadas
- [ ] `debugStabilityCheck` pasa (los composables nuevos reciben parámetros estables)

## Notas de implementación

<!-- Pistas: patrón esperado, casos límite, restricciones. Avisa si requiere dependencias nuevas, permisos en el manifest o cambios de build. -->

## Archivos / módulos involucrados

```
app/src/main/java/com/gago/weatherapp/domain/...
app/src/main/java/com/gago/weatherapp/data/...
app/src/main/java/com/gago/weatherapp/ui/...
app/src/main/java/com/gago/weatherapp/di/...
```

## Definición de "done"

- [ ] Draft PR contra `dev` que referencia este issue
- [ ] Probado por Gabriel desde el PR antes del merge
- [ ] Rama y worktree eliminados

## Referencias

<!-- Opcional: issues relacionados o de los que depende, PRs, docs, diseños. -->
