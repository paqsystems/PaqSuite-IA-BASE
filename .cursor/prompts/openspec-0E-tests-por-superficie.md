# Open-Spec E — Tests por superficie

Este prompt ejecuta la Parte E del dispatcher con la TR como fuente de verdad.
No elegir herramientas por la mera existencia de `frontend/`, `mobile/` o
`backend/`.

## Invocación

```text
Ejecutá los tests de la TR [RUTA_TR]
```

Si no se informa la ruta completa de la TR, solicitarla antes de ejecutar.

## Procedimiento obligatorio

1. Leer la TR y sus metadatos:
   `tipoTr`, `superficie`, `stackCliente`, `repositorioPropietario`,
   `directorioTrabajo` y estrategia/evidencia de tests.
2. Verificar que la superficie de los comandos coincide con la TR.
3. Informar antes de ejecutar el directorio, las suites incluidas y las
   suites excluidas.
4. Ejecutar y registrar el resultado exacto de cada comando.
5. No modificar la TR para ocultar un fallo. La trazabilidad se completa con
   los comandos ejecutados y sus resultados.

## Selección de suites

### Backend

Para `TR-BE` / `BACKEND`, ejecutar desde el backend:

```text
php artisan test
```

### Web o Capacitor

Para `TR-FE-WEB` / `WEB` / `CAPACITOR`, ejecutar según lo indicado en la TR:

```text
npm run test:run
npm run test:e2e
```

Aplicar `51-testing.md` y `50-playwright-testing-rules.md`.

### Flutter nativo

Para `TR-MOB` / `MOBILE_NATIVE` / `FLUTTER`, ejecutar desde
`directorioTrabajo`, que puede ser `mobile/`, `apps/smoke-flutter/` u otra
ruta declarada:

```text
flutter test
flutter test integration_test
```

Aplicar `52-flutter-testing-rules.mdc` y
`.cursor/docs/01-mobile/native/testing-flutter.md`.

**No ejecutar Vitest, Playwright, `npm run test:all` ni `npm run test:e2e` para
una TR-MOB**, aunque el repositorio también contenga `frontend/`.

### MIXTA

Separar la ejecución por superficie, repositorio y directorio. No mezclar
Playwright e `integration_test` dentro de una única TR salvo declaración
explícita de `MIXTA`.

## Evidencia mínima Flutter

- salida de `flutter test`;
- salida de `flutter test integration_test` cuando lo exige la TR o el flujo
  es crítico;
- matriz `matriz-verificacion-mobile.md`;
- rutas de los tests ejecutados.
