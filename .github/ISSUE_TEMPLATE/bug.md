---
name: 'Bug fix'
about: 'Algo no funciona como debería'
title: 'fix(scope): '
labels: ['bug']
---

<!-- Título: scope opcional → data, domain, ui, di, weather, location, settings. Sin scope: "fix: ..." -->

## 🐛 Descripción del bug

<!-- Qué ocurre vs. qué debería ocurrir. -->

**¿Reproducido?** <!-- Sí, en dispositivo/emulador · No, es un hallazgo por lectura de código (el primer paso será confirmarlo) -->

## Pasos para reproducir

1. <!-- paso 1 -->
2. <!-- paso 2 -->
3. Ver error

## Comportamiento esperado

<!-- ... -->

## Comportamiento actual

<!-- ... -->

## Logs / stacktrace

<!-- Logcat o Crashlytics. El repo es público: borra API keys (appid=..., key=...) y coordenadas antes de pegar. -->

```
pega aquí
```

## Entorno

| Campo                  | Valor                                                    |
| ---------------------- | -------------------------------------------------------- |
| Dispositivo / emulador | <!-- Pixel 8 / emulador "7.6 Fold-in with outer display" --> |
| Versión de Android     | <!-- 16 (API 36); mínimo soportado: API 27 -->           |
| Versión de la app      | <!-- 1.0.0 (24) o commit -->                             |
| Idioma                 | <!-- en / es / fr -->                                    |
| Rama                   | <!-- dev / main / feat/xxx -->                           |

## Condiciones

<!-- Deja solo las que influyan en el bug; borra la sección si ninguna aplica. -->

- Permisos: <!-- ubicación y notificaciones: concedidos / denegados -->
- Conexión: <!-- con red / sin red / inestable -->
- Pantalla: <!-- vertical / horizontal / plegable abierta o cerrada / tablet -->
- Origen: <!-- app abierta / widget / sincronización en segundo plano -->

## Posible causa / solución propuesta

<!-- Si ya tienes hipótesis o fix en mente, escríbelo. Acelera mucho a Claude Code. -->

## Archivos sospechosos

```
app/src/main/java/com/gago/weatherapp/...
```

## Verificación

<!-- Cómo comprobar el fix: test unitario que lo cubra y/o pasos manuales. -->

## Referencias

<!-- Opcional: issues relacionados o de los que depende, PRs, docs. -->
