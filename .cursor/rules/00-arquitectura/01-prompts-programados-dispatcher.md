# Regla: Dispatcher de Prompts — **Open-Spec completo** + ejecución HU/TR

## Objetivo
Esta regla define el flujo **oficial** del proyecto: **siempre Open-Spec completo** (**A0** backlog Jira → SPEC → HU → TR → ejecución → tests → verificación), con **puntos de apoyo metodológicos** antes y después de la implementación cuando corresponda. Los comandos abreviados evitan copy/paste y aseguran trazabilidad. Jira: regla **`09-jira-sdd.mdc`** (proyecto = **mismo nombre que el repo**).

Las partes **A0** y **A–F** son el **núcleo** (A0 promociona el markdown a Epic Backlog; A sigue siendo el SPEC). **A–F** conservan el orden **alfabético igual al cronológico** de ejecución del alcance. **G** cubre **Control de Calidad**: **A0 embebido** si el bloque CC no tiene `Jira:` + volcado a SPEC-update / HU-update / TR-update (**§0** incluido) **y en el mismo flujo el cierre del bloque** (**Estado: Especificado** bajo *Referencia del control*). El **registro del hito CC** (agente o a mano) es **solo markdown**; **no** crea Jira. **I** es **unificación** cuando los updates están **Finalizado** en metadatos. **H** queda como **atajo opcional** (solo cerrar un bloque sin reejecutar el volcado completo de **G**). **J–M** son otros atajos; **N–T** transversales. La **Parte K** (TR sin SPEC) es **excepción** con deuda hacia **A**.

---

## Ciclo Open-Spec completo (orden obligatorio)

### A) Nuevo requerimiento o alcance

Ejecutar **en este orden** (prompts Open-Spec + skills de apoyo):

| Paso | Parte | Acción |
|------|-------|--------|
| 0 | **A0** | **Backlog Jira:** `openspec-00-A0-backlog-jira.md` — Epic en columna Backlog desde markdown; clave `Jira:` en el origen. Si se pide **A** sin A0: **A0 embebido**. |
| 1 | **A** | **SPEC** desde contexto: `openspec-01` — `docs/02-producto/…`, ticket o notas. **Forma corta** (*Creá el SPEC … según …*): ver **PARTE A**. |
| 2 | **A1** | Revisar ambigüedad del SPEC antes de pasar a HU. |
| 3 | **B** | **HU** **solo** desde SPEC: `prompts/openspec-02-HU-desde-SPEC.md`. |
| 4 | **B1** | Enriquecer HU usando exclusivamente el SPEC. |
| 5 | **C** | **TR** **solo** desde SPEC + HU: `prompts/openspec-03-TR-desde-SPEC-y-HU.md`. |
| 6 | **D1** | Planificar implementación antes de tocar código. |
| 7 | **D** | Ejecutar la TR (implementación). |
| 8 | **E** | Tests automáticos según la superficie declarada en la TR. |
| 9 | **F1** | Verificar evidencia antes de afirmar cierre. |
| 10 | **F** | Verificación documental: `prompts/openspec-05-verificar-implementacion.md`. |
| — | — | Actualizar **Estado** en HU/TR según **`07-estado-hu-tr.md`** (**Especificado** tras **A+B+C** alineados; **Pendiente de Revisión** tras **D**). |

**Prohibido** en flujo normal: crear **HU** directamente desde producto sin **SPEC** previo, o **TR** sin **SPEC + HU** enlazados (salvo **Parte K** excepcional).

### B) Modificaciones, mejoras y Control de Calidad

**Camino feliz (cierre del bloque incluido en G):** registrar el hito en `docs/00-ControlCalidad/` (markdown, **sin** Jira) → **G** → **D** → **E** → **F** → **I**. Tras **G**, la cola operativa vive en `docs/.../updates/` y en metadatos de originales; **no** reabrir el CC para decidir ítem por ítem.

**Fases:**

1. **Registro del hito CC** — Comando **«Generá un hito en Control de Calidad…»** o edición **manual** del archivo: solo markdown (**Pendiente**). **Prohibido** A0 / `createJiraIssue` en ese paso. Ver **Registro de un hito de Control de Calidad**.
2. **PARTE G** — Comando **«Corrige…»** (incluye **A0 embebido** si falta `Jira:` en el bloque, **§0** y **L** cuando aplica): volcar **`00-ControlCalidad`** a **SPEC-update** / **HU-update** / **TR-update** (puntos **0–8**); el punto **8** cierra el bloque (**Especificado** bajo *Referencia del control*). **L** a secas si solo hace falta SPEC-update sin volcado masivo CC. Bugs puramente técnicos: sin SPEC-update (§0). **H** solo si hace falta cerrar sin re-volcar (ver **PARTE H**).
3. **PARTE D** — Implementar según **TR-update** o TR vigente (**por ítem** / familia).
4. **PARTE E** — Tests.
5. **PARTE F** — `openspec-05` sobre el TR afectado.
6. **PARTE I** — Unificar solo updates con **`Estado: Finalizado`**. **M** si solo SPEC.

| Paso | Parte | Acción |
|------|-------|--------|
| 0 | **Registro CC** | Markdown en `00-ControlCalidad-xx.md`. **Sin** Jira (el humano puede escribir el bloque a mano). |
| 1 | **G** | «Corrige…» → **A0 embebido** si el bloque no tiene `Jira:` → volcado CC (**§0** + puntos 1–7) + **cierre** (punto **8**, **Especificado**) + Epic → **Control calidad**. Opcional **H** si solo cierre. |
| 2 | **D** | Implementar según **TR-update** / TR. |
| 3 | **E** | Tests. |
| 4 | **F** | Verificación `openspec-05`. |
| 5 | **I** | Unificar (punto **11** SPEC antes que HU/TR; **M** atajo SPEC). |

---

## Índice alfabético (partes **A**–**U**)

El orden de las filas **es el alfabético A–U** y coincide con el **orden de lectura** de las secciones siguientes (A0 va **antes** de A). El **núcleo Open-Spec** **A0→A→B→C→D→E→F** es cronológico; **A→B→C→D→E→F** sigue siendo alfabético. **Correcciones / CC:** registro markdown (sin Jira) → **G→D→E→F→I** (**A0 embebido** + **§0** dentro de **G**; **G** incluye cierre del bloque CC como **Especificado**). **H** es **opcional** (solo cierre sin volcado completo). **D**/**E**/**F** se aplican **por ítem** o entrega. **J** encadena **A→B** desde producto. **Transversales** **N–U** no imponen secuencia única respecto del núcleo ( **U** = arranque de repo; típicamente **antes** de A si el producto no existe).

| Parte | Tema | Comando / prompt |
|-------|------|------------------|
| **A0** | Backlog Jira (Epic, sin SPEC) | Ver **PARTE A0** · `openspec-00-A0-backlog-jira.md` |
| **A** | SPEC desde contexto (**openspec-01**) | Ver **PARTE A** |
| **A1** | Revisión de ambigüedad del SPEC | `/spec-ambiguity-review` |
| **B** | HU desde SPEC (**openspec-02**) | Ver **PARTE B** |
| **B1** | Enriquecimiento de HU desde SPEC | `/enrich-user-story` |
| **C** | TR desde SPEC + HU (**openspec-03**) | Ver **PARTE C** |
| **C1** | Revisión de ambigüedad de la TR | `/tr-ambiguity-review` |
| **D1** | Planificación IA antes de implementar | `/ai-planning-mode` |
| **D** | Ejecutar TR | "Ejecutá la TR …" |
| **E** | Tests por superficie | `openspec-0E-tests-por-superficie.md` · "Ejecutá los tests de la TR [ruta]" |
| **F1** | Verificación del agente | `/agent-verification-guide` |
| **F** | Verificación docs ↔ código (**openspec-05**) | Ver **PARTE F** |
| **G** | CC: **A0 embebido** si falta `Jira:` + §0 + volcado a updates + **cierre bloque** → **Especificado** + Epic → **Control calidad** | "Corrige los errores del dd/MM/yyyy de xx" … |
| **H** | **Opcional:** cerrar bloque CC (**Especificado**) sin reejecutar volcado completo de **G** | "Finaliza el control de calidad …" |
| **I** | Unificar SPEC (11) luego HU/TR + manuales | "Unifica las historias de usuario" … |
| **J** | Desde **carpeta producto** (encadena **A→B** + modelo datos) | "Genera las historias de …" — Ver **PARTE J** |
| **K** | **Excepción:** TR desde HU **sin** SPEC (deuda; luego **A** obligatorio) | "Aplicá el prompt correspondiente a la historia HU-…" |
| **L** | SPEC-update solo redacción / alcance (sin volcado CC) | Ver **PARTE L** |
| **M** | Solo unificar SPEC-update | Ver **PARTE M** |
| **N1** | Reporte PR | `/write-pr-report` / "Generá el reporte de PR" |
| **N** | Commit / push / PR a `develop` | "Commiteá" … / "Hacé PR a develop" |
| **O** | Entorno de desarrollo (+ sync GEN-34 local) | "Iniciá el entorno de desarrollo" · "… sin tocar la BD" · "… con BD descartable" |
| **P** | Idioma i18n | "Agrega el idioma …" |
| **Q** | Manual de usuario | "Genera el manual de usuario sobre …" |
| **R** | Despliegue estándar GitHub/Vercel/Forge | "Configura el despliegue estándar de [NOMBRE_PROYECTO]" |
| **S** | Cableado consumo SDK Framework (host) | "Adaptá el proyecto a consumir el SDK por repo labo" / "… por deploy" |
| **T** | Actualizar preview (`develop`) o productiva (`main`) | "Actualizá la versión preview" / "… develop" / "… productiva" |
| **U** | Scaffold / inicio de proyecto (web, Capacitor, Flutter) | Ver **PARTE U** · "Scaffoldeá el proyecto …" |
| **V** | Builds productivos Android/iOS (APK/IPA, sin emuladores) | `generar-build-mobile-productivo.md` · "Generá los builds productivos Android e iOS" |

---

## PARTE A0 — Backlog Jira (sin SPEC)

**Jira:** proyecto = **mismo nombre que el repo** (regla **09**, runbook `.cursor/docs/00-jira-sdd.md`). Markdown sigue siendo SoT.

### Comando

```text
Registrá en el backlog de Jira [ruta markdown]
```

o *Paso A0 del Open-Spec con …*

### Comportamiento

1. Ejecutar **`prompts/openspec-00-A0-backlog-jira.md`**.
2. Crear Epic en **Backlog** (o reutilizar si ya hay `Jira:`). Grabar `Jira: KEY-n` en el origen.
3. **No** crear SPEC.
   - Pedido **A0 explícito** (`Registrá en el backlog de Jira …`) sobre un CC o carpeta producto: sí, es el comando de esta parte.
   - Pedido **«generá / agregá un hito en Control de Calidad»** (o el humano editó el md a mano): **no** A0 aquí. Jira nace en **PARTE G** (A0 embebido si falta `Jira:`). Ver **Registro de un hito de Control de Calidad**.
   - Volcado de un CC ya registrado (ítems sobre HU/SPEC existente o trabajo nuevo): **PARTE G**, no A0 a secas.
4. MCP fail → informar; no abortar.

### Cierre Jira (MUST)

Regla **09**: ledger Backlog, labels `SDD`, resumen 3–8 líneas (no copiar el md).

---

## PARTE A — SPEC desde contexto (**openspec-01**)

### Rutas base por defecto (este repo)

Cuando el usuario **no** escriba las rutas completas, el asistente debe completarlas así:

| Fragmento que da el usuario | Ruta efectiva |
|-----------------------------|----------------|
| **Subcarpeta destino SPEC** (primer argumento en la forma corta) | `docs/05-open-spec/<subcarpeta>/` |
| **Carpeta de contexto producto** (segundo argumento: “según …”) | `docs/02-producto/<carpeta>/` |

Ejemplo: *«Creá el SPEC `001-Seguridad` según `acceso-oauth`»* ⇒ leer **`docs/02-producto/acceso-oauth/`** (toda la documentación allí) y crear/actualizar SPEC bajo **`docs/05-open-spec/001-Seguridad/`**.

Siguen siendo válidas las **rutas completas** u otros orígenes (ticket, HU, archivo suelto) cuando el usuario las indique explícitamente.

### Comandos (ejemplos)

- **Forma corta (recomendada en este repo):** `Creá el SPEC [subcarpeta] según [carpeta]` — usando las rutas base de la tabla anterior.
- **Forma explícita:** `Creá el SPEC en docs/05-open-spec/[subcarpeta] según docs/02-producto/[carpeta]`
- `Ejecutá el paso A del Open-Spec con …`

### Comportamiento

1. Ejecutar el prompt **`prompts/openspec-01-SPEC-desde-contexto.md`** (o ruta equivalente bajo `docs/prompts/`). Si el mensaje usa la **forma corta**, expandir **`docs/05-open-spec/`** y **`docs/02-producto/`** según la tabla de rutas base.
2. Cumplir **`.cursor/rules/00-arquitectura/08-open-spec-gobernanza.md`** y **`docs/05-open-spec/_template-spec.md`** si existe.
3. **A** es el **primer** artefacto de **alcance** (SPEC) de un trabajo nuevo; no crear HU/TR con alcance nuevo antes de **A**. El **tablero** nace en **A0** (o A0 embebido en este paso si falta `Jira:`).
4. **Cierre Jira (MUST, regla 09):** si no hay clave → A0 embebido (Epic Backlog + `Jira:` + comentario); luego Epic → **SPEC**, summary `[SPEC-…]`. MCP fail → no abortar.

---

## A1 — Revisión de ambigüedad del SPEC

### Comando

```text
Revisá la ambigüedad del SPEC [ruta]
```

o:

```text
/spec-ambiguity-review
```

### Skill / regla asociada

```text
.cursor/skills/spec-ambiguity-review/SKILL.md
.cursor/rules/base/00-arquitectura/11-spec-ambiguity-review.md
```

### Objetivo

Verificar que el SPEC sea suficientemente claro antes de generar HU.

### Resultado posible

| Resultado | Acción |
|---|---|
| Apto | Avanzar a B |
| Apto con observaciones | Avanzar si las observaciones no son críticas |
| No apto | Corregir SPEC antes de avanzar |

### Regla de bloqueo

Si dos programadores podrían implementar cosas distintas, no generar HU todavía.

### Cierre Jira (MUST)

Comentario en la Epic con el veredicto. **No apto:** no crear Stories. Columna **SPEC**. Regla **09**.

---

## PARTE B — HU desde SPEC (**openspec-02**)

### Comando (ejemplo)

- `Generá la HU a partir del SPEC docs/05-open-spec/...`

### Comportamiento

1. Ejecutar **`prompts/openspec-02-HU-desde-SPEC.md`**.
2. La HU debe reflejar **solo** el SPEC; actualizar metadatos del SPEC con enlace a la HU.
3. **Cierre Jira (MUST, regla 09):** Epic → **HU / TR**; Story `[HU-…]` por HU; `Jira:` en el md. MCP fail → no abortar.

---

## B1 — Enriquecimiento de HU desde SPEC

### Comando

```text
Enriquecé la HU [rutaHu] usando exclusivamente el SPEC [rutaSpec]
```

o:

```text
/enrich-user-story
```

### Skill / regla asociada

```text
.cursor/skills/enrich-user-story/SKILL.md
.cursor/rules/base/00-arquitectura/12-enrich-user-story-desde-spec.md
```

### Objetivo

Optimizar la HU para que sea más clara, verificable y menos ambigua antes de generar TR.

### Reglas

- Usar el SPEC como fuente de verdad.
- No agregar reglas no presentes en el SPEC.
- Lo no definido debe quedar como duda, supuesto o decisión pendiente.
- No modificar implementación.

### Cierre Jira (MUST)

Comentario en la Story: enriquecida / dudas abiertas. Sin cambio de columna. Regla **09**.

---

## PARTE C — TR desde SPEC + HU (**openspec-03**)

### Comando (ejemplo)

- `Generá el TR desde el SPEC … y la HU …`

### Comportamiento

1. Ejecutar **`prompts/openspec-03-TR-desde-SPEC-y-HU.md`**.
2. Exigir **SPEC relacionada** en metadatos del TR (regla **04**).
3. Posible **`Estado: Especificado`** en HU/TR al cerrar alcance (`07-estado-hu-tr.md` §2).
4. **Cierre Jira (MUST, regla 09):** Task `[TR-…]` por TR; Epic sigue **HU / TR**. MCP fail → no abortar.

---

## C1 — Revisión de ambigüedad de la TR

### Comando

```text
Revisá la ambigüedad de la TR [rutaTr]
```

o:

```text
/tr-ambiguity-review
```

### Skill / regla asociada

```text
.cursor/skills/tr-ambiguity-review/SKILL.md
.cursor/rules/base/00-arquitectura/16-tr-ambiguity-review.md
```

### Objetivo

Confirmar que la TR es **implementable sin interpretar** (contratos API, envelope, dependencias, AC, coherencia con HU/SPEC) **antes** de D1 y código.

### Cuándo es obligatorio

- TR **Must** con endpoints, auth, tenancy o varias TR dependientes.
- Primera TR de un bloque (ej. login, seed).
- Tras decisiones humanas que deben estar volcadas en la TR (ej. D-01).

### Salida mínima

Informe con veredicto **Apto / Apto con observaciones / No apto** y **Puede pasar a D1/D: Sí/No** (plantilla en regla 16).

### Cierre Jira (MUST)

Si **Apto**: Stories + Tasks + Epic → **Especificado**. No apto: no transicionar. Comentario veredicto. Regla **09**.

---

## D1 — Planificación IA antes de implementación

### Comando

```text
Planificá la implementación de la TR [rutaTr]
```

o:

```text
/ai-planning-mode
```

### Skill / regla asociada

```text
.cursor/skills/ai-planning-mode/SKILL.md
.cursor/rules/base/00-arquitectura/13-ai-planning-mode.md
```

### Objetivo

Evitar que la IA modifique código sin comprender impacto, riesgos y orden de trabajo.

### Salida mínima

```md
# Plan de implementación

## Tipo de trabajo
Original

## Alcance entendido

## Artefacto gobernante
SPEC

## Fuentes leídas

## Impacto esperado

## Orden de trabajo

## Riesgos

## Tests a ejecutar

## Dudas / bloqueos

## Confirmación de alcance
```

### Cierre Jira (MUST)

Epic + Task TR → **Implementando**. Comentario: plan (impacto, orden, riesgos). Regla **09**.

---

## PARTE D – Ejecución de una TR

### Comando: “Ejecutá la TR”
Cuando el usuario escriba algo como:
> Ejecutá la TR 104-Acopios/TR-001-parametros-modulo-acopios.md

o bien:
> Ejecutá la TR `docs/04-tareas/104-Acopios/TR-001-parametros-modulo-acopios.md`

El asistente debe:

1. Interpretar que la TR se encuentra dentro de `docs/04-tareas/<epica>/`.
2. Leer el archivo TR indicado por el usuario usando la ruta completa o relativa dentro de `docs/04-tareas/`.
3. Si el usuario indica solo `TR-xxx.md` y existe ambigüedad entre varias épicas, solicitar confirmación explícita antes de continuar.
4. Leer el archivo de prompt:
   `prompts/openspec-04-Ejecucion-de-una-TR.md` **o** `docs/prompts/openspec-04-Ejecucion-de-una-TR.md` (según exista en el repo).
5. Reemplazar el placeholder `[NOMBRE_DEL_TR]`
   por la ruta o nombre completo del archivo TR indicado.
6. Ejecutar el prompt resultante como si hubiera sido pegado explícitamente por el usuario.
7. Tratar la TR como **FUENTE DE VERDAD del alcance**.
8. Al **finalizar** la implementación y la trazabilidad en el archivo TR (secciones de cierre), actualizar el campo **Estado** de ese TR a **`Pendiente de Revisión`** (ver `.cursor/rules/00-arquitectura/07-estado-hu-tr.md`).
9. **Cierre Jira (MUST, regla 09):** comentario archivos tocados; TR → **Verificando**; Epic por agregación. MCP fail → no abortar.

---

## PARTE E – Ejecución de tests (por superficie)

### Comando: "Ejecutá los tests de la TR [ruta]" / "Corré los tests de la TR [ruta]"

Cuando el usuario escriba algo como:
> Ejecutá los tests
> Corré los tests
> Ejecutá tests unitarios y E2E

También puede ejecutarse el prompt dedicado
`prompts/openspec-0E-tests-por-superficie.md`.

el asistente debe:

1. Exigir la **ruta completa de la TR**. Si no se informa, solicitarla antes de
   ejecutar cualquier suite. No inferir la superficie solamente por las carpetas.
2. Leer primero los metadatos de la TR:
   `tipoTr`, `superficie`, `stackCliente`, `repositorioPropietario`,
   `directorioTrabajo` y la sección de estrategia/evidencia de tests.
3. Resolver la superficie desde la TR, con esta prioridad:
   - `TR-BE` / `BACKEND` → PHPUnit (`php artisan test`) si la TR lo exige.
   - `TR-FE-WEB` / `WEB` / `CAPACITOR` → Vitest y Playwright según la TR,
     usando `51-testing.md` y `50-playwright-testing-rules.md`.
   - `TR-MOB` / `MOBILE_NATIVE` / `FLUTTER` → `flutter test` y
     `flutter test integration_test` según la TR, usando
     `52-flutter-testing-rules.mdc`. **No ejecutar Vitest ni Playwright.**
   - `MIXTA` → separar las suites por repositorio/superficie; no mezclar
     Playwright e `integration_test` en una misma TR salvo que la TR lo
     declare expresamente.
4. Ejecutar los comandos desde `directorioTrabajo` o desde la ruta que indique
   `repositorioPropietario`. `mobile/` es la convención habitual, pero no se
   debe asumir: puede ser `apps/smoke-flutter/` u otra ruta.
5. Informar antes de ejecutar:
   - superficie y tipo de TR detectados;
   - directorio de trabajo;
   - suites que se ejecutarán;
   - suites excluidas por contrato.
6. Ejecutar cada superficie en terminal separada cuando corresponda y registrar
   el resultado exacto de cada comando. Un `frontend/` presente no habilita
   tests web si la TR actual es `TR-MOB`.

Taxonomía: `.cursor/docs/98-metodologia/tipos-tr-y-superficies.md`.

### Cierre Jira (MUST)

Comentario en la Task: resultado pass/fail + comando. Fail **no** retrocede columna. Regla **09**.

---

## F1 — Verificación del agente

### Comando

```text
Verificá la implementación de la TR [rutaTr]
```

o:

```text
/agent-verification-guide
```

### Skill / regla asociada

```text
.cursor/skills/agent-verification-guide/SKILL.md
.cursor/rules/base/00-arquitectura/14-agent-verification-guide.md
```

### Objetivo

Verificar evidencia antes de afirmar que algo está terminado.

### Resultado

| Resultado | Acción |
|---|---|
| Aprobado | Avanzar a F |
| Aprobado con observaciones | Evaluar pendientes |
| No aprobado | Corregir antes de cerrar |

### Cierre Jira (MUST)

Comentario veredicto F1. Sigue **Verificando**. Regla **09**.

---

## PARTE F — Verificación implementación (**openspec-05**)

### Comandos (ejemplos)

- `Verificá la implementación contra el TR docs/04-tareas/...`
- `Ejecutá openspec-05 para el TR-…`

### Comportamiento

1. Ejecutar **`prompts/openspec-05-verificar-implementacion.md`** con la ruta del **TR** (obligatoria); SPEC/HU desde enlaces del TR si existen.
2. **No** reemplaza la **Parte E**; se usa después de **D** y idealmente después de **E** en el ciclo de entrega.
3. En el ciclo de **correcciones**, ejecutar **F** sobre el TR o TR-update afectado antes de cerrar revisión o tras cambios sustanciales.
4. **Cierre Jira (MUST, regla 09):** comentario cierre documental + gaps. **No** pasar a Finalizado. MCP fail → no abortar.

---

## Registro de un hito de Control de Calidad (markdown only)

**No es una parte letrada.** Es el paso **antes** de **G**. Aplica **igual en todos los hosts** (PedidosWeb, Partes, Framework, TANGO, …). El humano puede escribir el bloque a mano: el contrato de Jira no cambia.

### Comando (agente)

Cuando el usuario escriba algo como:

> Generá un hito en Control de Calidad de xx …
> Agregá un Control de Calidad en `00-ControlCalidad-xx.md` …
> Registrá en CC: …

el asistente debe:

1. Localizar `docs/00-ControlCalidad/00-ControlCalidad-xx.md` (sigla de dos letras: PQ, KA, …).
2. Crear el siguiente bloque `## Control de Calidad #N` (numeración incremental), *Referencia del control* con **Fecha** `dd/MM/yyyy`, **Estado: Pendiente**, hallazgos e ítems. Actualizar el índice del archivo.
3. **Prohibido** en este paso: **A0**, `createJiraIssue`, transiciones, comentarios Jira, escribir `Jira:` “por las dudas”.
4. Informar el comando de volcado: `Corrige los errores del dd/MM/yyyy de xx`.

Si el bloque **ya existe** (lo cargó el humano): no inventar Jira; el siguiente paso sigue siendo **G**.

### Por qué no A0 aquí

El tablero nace al **corregir**, no al anotar. Así un CC escrito a mano y uno generado por el agente llegan a Jira por el **mismo** camino (**G**).

---

## PARTE G - Procesar las correcciones y/o mejoras solicitadas

En una misma corrida **«Corrige…»** el asistente **asegura Jira** (A0 embebido si el bloque no tiene `Jira:`), **vuelca** el CC a updates y **cierra el bloque** (punto **8**): en *Referencia del control* queda **Especificado**; el seguimiento operativo pasa a `updates/` y metadatos HU/TR. Da igual si el hito lo escribió el agente o el humano.

### Comando "Corregir las historias de las correcciones/mejoras"

Cuando el usuario escriba algo como:
> Corrige los errores del dd/MM/yyyy de xx
> Realiza las mejoras del dd/MM/yyyy de xx
> Procesa las solicitudes del dd/MM/yyyy de xx

(donde "xx" es una sigla de dos letras. Ejemplo : PQ ó KA)

el asistente debe:

Tras el punto **1** (localizar bloques por fecha), y **antes** del **§0** / volcado a updates, ejecutar el **A0 embebido** descrito más abajo. El **§0** (SPEC-update) conserva su número histórico.

**A0 embebido (MUST, regla 09):** para **cada** bloque `Control de Calidad #N` de esa **fecha + sigla**:
- Si *Referencia del control* ya tiene `Jira: KEY-n` → **reutilizar**; no duplicar.
- Si no hay clave: buscar en Jira (JQL, proyecto = nombre del repo) un Epic de este CC (`[CC-{sigla}-#N]`, fecha, labels `SDD`); si existe, grabar `Jira:` en el bloque y reutilizar.
- Si no existe: crear Epic en **Backlog**, summary `[CC-{sigla}-#N] {resumen corto del índice}`; descripción = puntero al md del bloque + 3–8 líneas + ledger; labels `SDD`, `update` (y `GEN-xx` / `host` / `framework` si aplican). Escribir `| **Jira** | KEY-n |` (o línea `Jira: KEY-n`) en *Referencia del control*. Comentario `A0 embebido G @ YYYY-MM-DD HH:mm ART`.
- **No** abortar el volcado markdown si MCP falla: informar y seguir con §0 y puntos 1–8.
- **No** hacer este A0 al registrar el hito (ver sección anterior).

0. **Open-Spec — cambio de alcance (obligatorio si cambia el “qué”):** Si una solicitud del control altera comportamiento funcional, reglas de negocio, exclusiones, criterios de aceptación o mensajes pactados, **antes** de cualquier HU-update/TR-update el asistente debe:
   - **Localizar el SPEC base** de referencia (ruta `docs/05-open-spec/<subcarpeta>/SPEC-XXX-slug.md` a partir del **HU** del ítem, enlaces en el CC, o texto explícito en el control).
   - Crear o actualizar el **SPEC-update** en **`docs/05-open-spec/updates/<subcarpeta>/`** con el **mismo nombre base** que el SPEC original más sufijo **`-update`**, **`-update-01`**, etc. (misma **`<subcarpeta>`** relativa que en ruta base; ver **`.cursor/rules/00-arquitectura/08-open-spec-gobernanza.md`**). En metadatos del SPEC-update: **`Estado: Pendiente`** y enlace o campo **SPEC base** con la ruta del original; en **Origen**, trazabilidad **`00-ControlCalidad-{sigla}`** y **fecha** (dd/MM/yyyy) como en HU-update.
   - Actualizar el **SPEC original** en ruta base: en su tabla de metadatos, **`Estado: En revisión`** (valor permitido para SPEC en vuelo de CC / SPEC-update abierto; análogo documental a **En Control Calidad** en HU/TR durante este ciclo).
   - Luego derivar **HU-update** y **TR-update** coherentes con ese SPEC-update. Solo si el ítem es **estrictamente** técnico (bug de implementación sin cambio de alcance documental) puede omitirse SPEC-update **y** debe quedar explícito en la respuesta por qué.

1. **Formato de fecha:** Usar dd/MM/yyyy en todo el flujo (entrada del usuario y en el archivo `docs/00-ControlCalidad/00-ControlCalidad-xx.md`). Buscar en `docs/00-ControlCalidad/00-ControlCalidad-xx.md` todos los bloques "Control de Calidad #N" cuya **Fecha** coincida con la fecha indicada. tener presente que en "ControlCalidad-xx" la sigla "xx" se reemplaza por lo que escribió el usuario en el prompt (siguiendo el ejemplo, PQ o KA). **Orden de esta corrida:** punto **1** (localizar) → **A0 embebido** (si falta `Jira:`) → **§0** (SPEC-update) → puntos **2–8** (volcado y cierre) → punto **9** (Epic → Control calidad).
2. **Procesar todos los controles:** Si hay varios controles con la misma fecha, procesar las tareas de todos ellos que NO estén marcados como *Procesado*
3. **Normalizar nombres de HU:** Si en el Control de Calidad el nombre de una HU está mal escrito (ej. doble guion, mayúsculas incorrectas), corregirlo en el archivo para que coincida con el nombre real del archivo en `docs/03-historias-usuario/`.
4. **Por cada solicitud:**
  - Si la entrada referencia una HU explícita (por ejemplo, el bloque se titula `### HU-XXX-nombre` o ya existe una línea de `*Sugerencia: HU-XXX-...*` y esa HU existe en `docs/03-historias-usuario/`): proceder a generar la HU-update correspondiente en la subcarpeta `updates/` (aplicando el Caso C para el sufijo `-update`, `-update-01`, etc.) y dejar la entrada marcada como `*Procesado*`. El **HU-update** nuevo debe figurar con **`Estado: Pendiente`**; además, debe incluir explícitamente el tópico **`## Estado de alcance`** inmediatamente después del origen, con una tabla simple `| Campo | Valor |` y la fila `| Estado | Pendiente |`. En **Origen** (o metadatos equivalentes) debe constar la trazabilidad **`00-ControlCalidad-{sigla}`**, **fecha** del bloque (dd/MM/yyyy) y, si aplica, referencia al ítem del control. Si el HU original tiene campo **Estado** en metadatos, actualizar el archivo base a **`En Control Calidad`** (ver `.cursor/rules/00-arquitectura/07-estado-hu-tr.md`).
  - Si además corresponde generar un **TR-update** asociado: el archivo en `docs/04-tareas/updates/...` lleva **`Estado: Pendiente`**; el **TR original** en `docs/04-tareas/<subcarpeta>/` (sin `updates/`) pasa a **`Estado: En Control Calidad`**. Incluir en el **TR-update** la trazabilidad **`00-ControlCalidad-{sigla}`** y **fecha** del bloque en **Origen** (o sección equivalente) cuando exista.
  - Si no se puede determinar una HU concreta (no hay HU aclarada ni sugerencia que apunte a una HU existente): buscar sobre cuál podría realizarse, escribir la sugerencia **en el propio `docs/00-ControlCalidad-xx.md` junto a la entrada** (ej. `*Sugerencia: HU-XXX-...*`), y no generar HU.
5. **Ubicación y nominación de las HU-update:** Generar en `docs/03-historias-usuario/updates/<subcarpeta-original>/`. **Todos los archivos deben incluir el sufijo `-update` en el nombre.**
6. **Nominación según múltiples solicitudes:**
   - **Caso A – HU repetida en bloques separados:** Si la misma HU aparece en varias entradas del Control de Calidad (cada una con su propio bloque `### HU-XXX-nombre.md`), generar **un archivo por entrada** con sufijo: `HU-XXX-nombre-update-01.md`, `HU-XXX-nombre-update-02.md`, etc.
   - **Caso B – Varios ítems bajo la misma HU:** Si bajo un único bloque `### HU-XXX-nombre.md` hay varias solicitudes (bullets o ítems), generar **una sola HU** `HU-XXX-nombre-update.md` con 
   **varios criterios de aceptación** en su contenido.
   - Ver ejemplos en `docs/16-prompt-dispatcher-ejemplos.md`.
   - **Caso C - HU ya existentes con el mismo nombre** si bajo la subcarpeta "update" ya existen versiones de la historia a generar, generar una nueva con el número siguiente (ej: ya existe la HU-001-layouts-grilla-update.md , generar una nueva como HU-001-layouts-grilla-update-01.md)
7. **Actualizar estado de gestión del bloque:** Al terminar de recorrer todas las tareas de los controles con esa fecha: si **todas** las entradas de errores de esos controles están marcadas como `*Procesado*` (es decir, no queda ninguna entrada pendiente ni solo con sugerencias sin HU asociable), cambiar el estado de gestión del bloque a **"A Programar"** cuando la plantilla lo prevea. Si queda al menos una entrada donde solo fue posible dejar una sugerencia sin generar HU (por no poder determinar la HU asociada), mantener o establecer el estado en **"Con Sugerencias"**. Esto **no** sustituye el **Estado** bajo *Referencia del control* (véase punto **8**).
8. **Cierre del bloque de control (handoff a especificaciones):** Para cada `Control de Calidad #N` de esa **fecha + sigla** cuyo volcado esté completo (ítems volcados con *Procesado* o *Sugerencia* explícita donde no hubo HU; aceptar CC “hueco” bien organizado), localizar **Referencia del control** y actualizar la línea de estado para que quede `- **Estado:** Especificado`. **Especificado** aquí significa: *volcado a SPEC-update / HU-update / TR-update según corresponda; triage documental cerrado; cola activa en `updates/`* — **no** implica código implementado ni **`Finalizado`** en metadatos de HU/TR (ese valor es **manual** en `07-estado-hu-tr.md`). No modificar listas de errores ni marcas `*Procesado*` / `*Sugerencia*`. Si no se encuentra ningún bloque con esa fecha, informar y no aplicar el punto 8.
9. **Cierre Jira (MUST, regla 09):** la Epic del bloque (`Jira:` del paso A0 embebido) + originales / hijas del volcado (SPEC-update, HU, TR, Bug técnico) → columna **Control calidad**; comentario CC (fecha, sigla, #N, ítems); label `update` en issues de update; Bug si ítem técnico. Ledger: Salida Backlog + Entrada Control calidad. Si el A0 embebido falló, reintentar alta/transición aquí; si vuelve a fallar → informar y **no** abortar.

---

## PARTE H – Cerrar un bloque de control (opcional)

**Uso:** marcar el bloque como **Especificado** **sin** reejecutar el volcado completo de la **PARTE G** (p. ej. ajuste manual del CC o sincronizar estado cuando el volcado ya ocurrió). Mismo significado que el punto **8** de **PARTE G**.

### Comando: "Finaliza el control de calidad de la fecha dd/MM/yyyy de xx"

Cuando el usuario escriba algo como:
> Finaliza el control de calidad de la fecha dd/MM/yyyy de xx

(donde `dd/MM/yyyy` es la fecha del control y `xx` es una sigla de dos letras, por ejemplo `PQ` o `KA`), el asistente debe:

1. Localizar el archivo `docs/00-ControlCalidad/00-ControlCalidad-xx.md` correspondiente a la sigla indicada.
2. Buscar dentro de ese archivo el/los bloques "**Control de Calidad #N**" cuya **Fecha** coincida exactamente con la fecha indicada.
3. En cada bloque que coincida, actualizar la línea de estado bajo "Referencia del control" para que quede:
   - `- **Estado:** Especificado`
4. No modificar las listas de errores ni las marcas `*Procesado*` / `*Sugerencia*`; solo cambiar el estado bajo *Referencia del control*.
5. Si no se encuentra ningún control con esa fecha, informar al usuario y no realizar cambios.
6. **Jira:** no mueve columna. Comentario opcional “bloque CC Especificado”. Regla **09**.

---

## PARTE I – Unificar historias de usuario y planes de tareas

Tras **PARTE G**, el archivo CC con *Referencia del control* **Especificado** queda como **referencia histórica**; la unificación (**I**) se guía por **`Estado: Finalizado`** en cada update y por la lógica de puntos 2–11, no por reanalizar el CC ítem por ítem.

### Comando (ámbito completo): "Unifica las historias de usuario"

Cuando el usuario escriba algo como:
> Unifica las historias de usuario

(sin sigla ni fecha: recorre **todo** lo aplicable bajo `docs/.../updates/`), el asistente debe:

1. **Objetivo:** Fusionar el contenido de los archivos en `docs/03-historias-usuario/updates/` y `docs/04-tareas/updates/` con sus **HU** y **TR** originales en ruta base (misma subcarpeta relativa, sin `updates/`), y eliminar cada archivo update ya incorporado. **Además**, fusionar **`SPEC-...-update*.md`** en `docs/05-open-spec/updates/<subcarpeta>/` con el **SPEC** original en `docs/05-open-spec/<subcarpeta>/` cuando corresponda (punto 11).

2. **Condición para fusionar cada update:** Solo incorporar un **`HU-...-update*.md`**, **`TR-...-update*.md`** o **`SPEC-...-update*.md`** si ese archivo figura con **`Estado: Finalizado`** en su tabla de metadatos (marcado manualmente; ver `.cursor/rules/00-arquitectura/07-estado-hu-tr.md`, sección **6) Unificación**). Los updates con otro **Estado** no se fusionan.

3. **Contexto esperado:** Mientras existan updates abiertos, lo habitual es que los **originales** HU/TR en base estén en **`En Control Calidad`** y los **SPEC** base afectados en **`En revisión`** (ver `08-open-spec-gobernanza.md`). Al cerrar y fusionar, se actualiza el **Estado** de cada original según el punto **6** (HU/TR) y el subpunto de **11** (SPEC). **Orden recomendado de trabajo dentro de esta PARTE I:** para cada familia afectada, aplicar **primero** el **punto 11** (fusionar **SPEC-update Finalizado** → SPEC base) y **después** los puntos 4–7 (HU/TR), de modo que los textos unificados de HU/TR no queden desalineados respecto de un SPEC aún partido.

4. **Caso A – Un solo archivo update por HU:**
   - Original: `docs/03-historias-usuario/<subcarpeta>/HU-XXX-nombre.md`
   - Update: `docs/03-historias-usuario/updates/<subcarpeta>/HU-XXX-nombre-update.md`
   - Si el **HU-update** está **Finalizado**: fusionar en el original y eliminar el update.

5. **Caso B – Varios archivos update por HU:**
   - Original: `docs/03-historias-usuario/<subcarpeta>/HU-XXX-nombre.md`
   - Updates: `HU-XXX-nombre-update-01.md`, `HU-XXX-nombre-update-02.md`, etc.
   - Por cada update en **Finalizado**: fusionar y eliminar ese archivo. Los que no estén **Finalizado** se dejan sin modificar.

6. **Estado del original (HU y TR) después de fusionar:** Tras cada fusión, evaluar **por familia** (mismo número, p. ej. HU-019 y TR-019): actualizar **`Estado`** a **`Finalizado`** en el **HU original** y en el **TR original** en ruta base **solo si**, en `updates/`, **no queda ningún** `HU-019-*` ni `TR-019-*` (incluidos `-update`, `-update-01`, …) cuyo metadato **Estado** sea **distinto** de **Finalizado**. Si aún existe algún update de esa familia no finalizado, los originales **siguen en `En Control Calidad`** y **no** se les asigna **Finalizado**.

7. **Planes de tareas (TR):** Misma lógica que HU: unificar cada **`TR-...-update*.md`** con su original en `docs/04-tareas/...` solo si ese **TR-update** está **Finalizado**; aplicar el punto 6 al **TR original**.

8. **Trazabilidad:** Al fusionar, conservar criterios de aceptación y secciones relevantes; no duplicar contenido idéntico.

9. Ver ejemplos en `docs/16-prompt-dispatcher-ejemplos.md`.

10. **Manuales de usuario (`docs/99-manual-usuario/`):** Tras aplicar las fusiones de HU/TR (puntos anteriores), **revisar** si en la carpeta `docs/99-manual-usuario/` ya existe un archivo **`.md`** de manual de usuario **relacionado** con el módulo, pantalla o flujo afectado por el contenido incorporado desde los updates (por título, tema o referencias en el propio HU/TR). **Si existe documentación equivalente**, **actualizarla** para que refleje el comportamiento funcional vigente según los originales ya unificados, alineado a `.cursor/rules/90-documentacion/90-manual-usuario.md` (sin contenido técnico de implementación). **Si no hay manual** que corresponda al cambio, **no** crear uno por iniciativa propia salvo que el usuario lo pida explícitamente.

11. **Especificaciones (`docs/05-open-spec/`):** Para cada **`SPEC-...-update*.md`** en `docs/05-open-spec/updates/<subcarpeta>/` con **`Estado: Finalizado`**, fusionar en el **SPEC** original en `docs/05-open-spec/<subcarpeta>/` (misma jerarquía sin `updates/`, mismo `SPEC-XXX` / nombre base que el update sin el sufijo `-update*`), eliminar el update incorporado y ajustar metadatos del SPEC según **`.cursor/rules/00-arquitectura/08-open-spec-gobernanza.md`**. Los SPEC-update no **Finalizado** no se fusionan. **Tras** incorporar el contenido y **si** en `docs/05-open-spec/updates/<subcarpeta>/` **ya no queda** ningún **`SPEC-…-update*.md`** pendiente que corresponda a ese **mismo** SPEC base (misma familia / número), **no** dejar el SPEC original en **`En revisión`**: actualizar **`Estado`** del SPEC base a **`Especificado`** cuando la especificación sigue siendo la referencia de trabajo alineada a HU/TR, o a **`Finalizado`** cuando el **usuario** da por cerrada esa versión del SPEC (cierre manual; mismo criterio que en la regla de gobernanza). Si aún existe algún SPEC-update abierto para ese base, el SPEC original **permanece en `En revisión`**. Si el proyecto no usa carpeta `docs/05-open-spec/`, omitir este punto.

### Comando acotado: "Unifica las historias de usuario de XX de dd/MM/yyyy"

Cuando el usuario escriba algo como:
> Unifica las historias de usuario de PQ de 09/04/2026  
> Unifica las historias de usuario de KA de 06/04/2026

(donde **XX** es la sigla del revisor / archivo de control, p. ej. **PQ** o **KA**, y **dd/MM/yyyy** es la **fecha del control** tal como figura en el documento), el asistente debe aplicar **el mismo objetivo y criterios** que en los puntos **2 a 11** de esta PARTE I, pero **solo** para las familias HU/TR (y SPEC si constan en el CC) que se desprendan del archivo de control de calidad indicado y de **esa fecha**, sin recorrer el resto de `updates/` por iniciativa propia.

1. **Archivo fuente:** Abrir `docs/00-ControlCalidad/00-ControlCalidad-{XX}.md`, con `{XX}` en **mayúsculas** (ej. `PQ` → `00-ControlCalidad-PQ.md`). Si la sigla viene en minúsculas en el mensaje, normalizar para resolver la ruta.

2. **Filtro por fecha:** Localizar todo bloque que encabece con `# Control de Calidad #N` cuya subsección **Referencia del control** contenga una línea `- **Fecha:**` que coincida **exactamente** con la fecha indicada (mismo formato **dd/MM/yyyy** que en el archivo). Si hay varios bloques con la misma fecha, **unir** el conjunto de ítems considerados.

3. **Ámbito de trabajo:** Solo ese archivo y esa fecha: **no** usar otros `00-ControlCalidad-*.md` ni otras fechas del mismo archivo para decidir qué unificar en esta corrida.

4. **Derivar familias HU / TR a unificar:** Dentro del (los) bloque(s) del punto 2, identificar:
   - Encabezados `### HU-…` o `### TR-…` (con o sin sufijo `.md` en el título).
   - Enlaces o líneas explícitas a rutas `.../HU-…-update*.md` o `.../TR-…-update*.md` (p. ej. trazabilidad CC).
   - Cualquier referencia clara a número de historia o tarea (`HU-023`, `TR-002`, etc.).
   Normalizar a **familias** por número (p. ej. HU-002, TR-002) para buscar los pares original + `updates/` como en la PARTE I general.

5. **Ejecución:** Para **cada** familia así listada, ejecutar la misma lógica que los puntos **2, 4, 5, 6, 7, 8, 10 y 11** de arriba (solo **Finalizado**, fusionar en original, eliminar update incorporado, actualizar **Estado** de originales según punto **6**; y según los puntos **10** y **11**, manuales y SPEC). Las familias **no** mencionadas en ese bloque/fecha **no** se tocan, aunque existan otros updates finalizados en el repo.

6. **Familia en CC sin update finalizable:** Si el CC referencia una HU/TR pero no existe update en `updates/`, o el update existe pero su **Estado** no es **Finalizado**, **no** fusionar; dejar constancia en la respuesta al usuario.

7. **Sin coincidencias:** Si no hay ningún bloque con esa fecha en `00-ControlCalidad-{XX}.md`, informar y **no** modificar documentación.

8. **Cierre Jira (MUST, regla 09):** transicionar a **Finalizado** **solo** si el usuario pidió cierre o el metadato ya es `Finalizado` y no quedan updates abiertos. Comentario de unificación. MCP fail → no abortar.

---

## PARTE J – Desde carpeta de producto (**Open-Spec completo obligatorio**)

### Comando: "Genera las historias de \"xxxxxxxxxx\" (zzzzzzzzzz)"

Cuando el usuario use el comando histórico de **Parte J**, el asistente **no** debe volcar HU primero sin SPEC. Debe ejecutar la cadena **A0 → A → B** (y dejar indicado **C**): si falta `Jira:` en el origen, **A0** primero.

**a) SPEC (Parte A / openspec-01)**

1. Localizar **`docs/02-producto/xxxxxxxxxx/`** y leer **toda** la documentación.
2. Crear uno o más archivos **SPEC** bajo **`docs/05-open-spec/zzzzzzzzzz/`** (subcarpeta **zzzzzzzzzz** = destino acordado; suele coincidir con la de HU/TR). Consolidar en **un SPEC** por épica/feature o fragmentar solo si el producto lo exige, siempre con IDs `SPEC-XXX-…` y metadatos (regla **08-open-spec-gobernanza**).
3. Criterios verificables y fuera de alcance deben quedar en el SPEC antes de generar HU.

**b) HU (Parte B / openspec-02)**

4. Por cada SPEC creado en el paso anterior, generar **todas** las **HU** necesarias **únicamente** desde ese SPEC, guardándolas en **`docs/03-historias-usuario/zzzzzzzzzz/`**. Metadatos: **`Estado: Pendiente`**, referencias al SPEC.
5. **No** escribir HU con contenido que no esté cubierto por el SPEC.

**c) TR (Parte C)**

6. Indicar al usuario que ejecute **Parte C** por cada par **HU + SPEC** (o ejecutarla en la misma sesión si el contexto alcanza) antes de **Parte D**.

**d) Modelo de datos**

1. Si en **xxxxxxxxxx** hay **modelo-datos.md** (o equivalente):
   - Generar el modelado en `docs/modelo-datos/` (subcarpeta **md-diccionario** / **md-empresas** según acuerdo con el usuario).
   - Nombre por defecto **md-zzzzzzzzzz.md** si no se indica otro.
2. Incongruencias: documentarlas en el archivo generado en un tópico explícito.

---

## PARTE K – **Excepción:** TR desde HU **sin** SPEC (solo deuda técnica / legado)

Usar **solo** si aún **no** existe SPEC para la HU y hay urgencia documentada. El flujo **oficial** es **C** (SPEC+HU → TR).

### Comando: “Aplicá el prompt correspondiente a la historia”

Cuando el usuario escriba:
> Aplicá el prompt correspondiente a la historia HU-xxx.md

El asistente debe:

1. **Advertir** que falta **Open-Spec completo** y que lo normal es **Parte C** con `openspec-03` y SPEC en metadatos.
2. **Leer** el archivo de la HU indicada.
3. Evaluar la HU usando la regla:
   `.cursor/rules/00-arquitectura/05-hu-simple-vs-hu-compleja.md`.
4. Determinar si la HU es **HU Simple** o **HU Compleja**.
5. En función del resultado:
   - Si es HU Simple:
     - Usar la sección **HU Simple** del archivo
       `prompts/04-Prompts-HU-a-Tareas.md` **o** `docs/prompts/04-Prompts-HU-a-Tareas.md` (según exista en el repo).
   - Si es HU Compleja:
     - Ejecutar el flujo **HU Compleja** (Paso 1 y Paso 2)
       definido en el mismo archivo.
6. Reemplazar el placeholder `[HU]` por el contenido completo
   del archivo de la HU.
7. Ejecutar el prompt resultante como si hubiera sido provisto explícitamente por el usuario.
8. Generar el archivo TR según las reglas del prompt; en la tabla de metadatos incluir **`Estado: Pendiente`** (ver `.cursor/rules/00-arquitectura/07-estado-hu-tr.md`).
9. Si existe ambigüedad en la clasificación, solicitar confirmación explícita antes de continuar.
10. **Deuda Open-Spec:** En la respuesta, indicar que es **obligatorio** ejecutar después **Parte A** (`openspec-01`) para crear el SPEC que cubra la HU/TR, enlazar metadatos (**SPEC relacionada** en el TR cuando se actualice) y alinear con **Parte B** si la HU debe rederivarse del SPEC.
11. **Cierre Jira (MUST, regla 09):** Task + label `deuda-openspec`. MCP fail → no abortar.


---

## PARTE L — SPEC-update (cambio de alcance)

### Comando (ejemplo)

- `Creá el SPEC-update para reflejar [cambio] en el SPEC docs/05-open-spec/...`

### Comportamiento

1. Crear **`SPEC-...-update*.md`** bajo **`docs/05-open-spec/updates/<subcarpeta>/`** (misma jerarquía que el original).
2. **`Estado: Pendiente`** en el update; SPEC original puede marcarse **`En revisión`** si se usa ese valor (regla **08-open-spec-gobernanza**).
3. Luego propagar HU-update / TR-update coherentes (manual o **PARTE G**).

---

## PARTE M — Unificar solo SPEC-update Finalizado

### Comando (ejemplo)

- `Unificá el SPEC-update docs/05-open-spec/updates/.../SPEC-...-update.md en el SPEC base`

### Comportamiento

1. Aplicar **punto 11** de la **PARTE I** solo para los archivos indicados o para todos los SPEC-update **Finalizado** si el usuario pide ámbito completo bajo `docs/05-open-spec/updates/`.
2. No fusionar si **Estado** ≠ **Finalizado**.

---

## N1 — Reporte PR

### Comando

```text
Generá el reporte de PR
```

o:

```text
/write-pr-report
```

### Skill / regla asociada

```text
.cursor/skills/write-pr-report/SKILL.md
.cursor/rules/base/00-arquitectura/15-write-pr-report.md
```

### Salida

```text
_PR-prompt.md
```

### Debe distinguir

| Tipo | Debe informar |
|---|---|
| Original | SPEC/HU/TR relacionadas |
| Update | SPEC-update/HU-update/TR-update y originales base |

### Para updates debe agregar

```text
Impacto en unificación posterior
```

---

## PARTE N – Hacer commit + push - Texto para PR

### Comando: "Commiteá" ó " Commitea"

Cuando el usuario escriba algo como:
> Commiteá
> Commitea
> actualiza el GitHub

el asistente debe:
1. Hacer commit
2. consultar al usuario si quiere hacer el push. en caso afirmativo, proceder a hacerlo.
3. Generar el texto para el PR en el archivo `_PR-prompt.md`, borrando el contenido anterior

### Comando: "Hacé PR a develop"

Cuando el usuario escriba algo equivalente a:

```text
Hacé PR a develop
Hacé el PR a develop
Creá el PR a develop
Abrí PR a develop
```

el asistente debe **en este orden** (no abrir el PR hasta completar los pasos previos):

1. **Política de ramas** (regla **18**): el destino del PR es **`develop`**, desde la **rama de trabajo actual**. **Prohibido** PR a `main` con este comando, push directo a `develop`/`main`, o PR a `develop` si la rama actual ya **es** `develop` o `main` (en ese caso informar y no continuar).
2. **¿Es un host del SDK?** Aplicar el **criterio de host** de la **PARTE S**. Si **no** es host, saltar al punto **5** (commit/push/PR sin adaptar SDK).
3. **¿Ya consume el SDK por deploy?** Comprobar en el workspace actual (sin asumir el modo por el nombre de la rama):
   - `frontend/package.json`: `@paqsuite/react-core` (y otros `@paqsuite/*` del Framework) **no** usan `file:`; pin **semver**.
   - `frontend/vite.config.ts` (u homólogo): **sin** alias al checkout `PaqSuite-IA-FRAMEWORK` / `packages/js/react-core`.
   - `frontend/.npmrc` versionado: registry **Cloudsmith** (`@paqsuite:registry=https://npm.cloudsmith.io/paqsystems/paqsuite-sdk/`) **sin** token.
   - `backend/composer.json`: `paqsuite/laravel-core` por **semver**; repositorio Composer **Cloudsmith**; **sin** `type: path` al monorepo Framework.
   - Locks (`package-lock.json` / `composer.lock`): **sin** rutas locales al Framework.
   Si **todas** las comprobaciones aplicables al host pasan, el modo ya es **deploy** → saltar al punto **5**.
4. **Adaptar a deploy (obligatorio si el punto 3 falla):** ejecutar la **PARTE S — modo deploy** (Cloudsmith; no dejar Satis/Verdaccio/`file:` para el SDK). Esta frase **autoriza** commit y push de esa adaptación. Tras adaptar:
   - hacer **commit** de los archivos de pins/locks/config tocados (mensaje que explique el porqué: el PR a `develop` debe instalar el SDK empaquetado);
   - **push** de la rama de trabajo (`-u` si aún no trackea remoto).
   Si la adaptación no se puede completar (token Cloudsmith ausente, pin no publicado, path Framework inventado), **no** abrir el PR; informar el bloqueo.
5. **Commit y push del trabajo restante:** si hay cambios sin commitear (feature + adaptación, o solo feature), **commit** y **push** de la rama de trabajo. Este comando **autoriza** commit y push (a diferencia de «Commiteá» a secas, que pide confirmación del push).
6. **Recién entonces** crear el **Pull Request hacia `develop`** (`gh pr create`, base `develop`). Cuerpo del PR alineado a **N1** / `_PR-prompt.md` si existe o si conviene generarlo. Devolver la **URL** del PR.
7. En la respuesta final, declarar **modo SDK** comprobado o aplicado (`deploy` / `no aplica: no es host`) y la URL del PR.

**Must:** `develop` (Preview/Forge-dev) **nunca** debe recibir un PR cuyo `package.json` / `composer.json` / Vite apunten al repo labo. El modo **repo labo** queda solo en ramas de trabajo locales hasta este comando (o hasta **PARTE S** explícita «por deploy»).

8. **Cierre Jira (MUST, regla 09 — Parte N):** `git diff develop...HEAD`; recolectar `Jira:` / SPEC-HU-TR / commits; issues **Finalizado** → **Desplegado** + URL del PR; el resto solo comentario. Epic a Desplegado solo si no quedan hijas Finalizado pendientes. MCP fail → no abortar.

**N vs T:** esta parte **abre** el PR a `develop` y **no** lo fusiona ni espera Vercel/Forge. Para merge + verificación de Preview usar **PARTE T**.

---

## PARTE O – Inicialización del entorno de desarrollo

### Comando: "Iniciá el entorno de desarrollo"

Cuando el usuario escriba:
> Iniciá el entorno de desarrollo

Variantes (misma PARTE O):

| Frase del usuario | Sync GEN-34 |
|-------------------|-------------|
| (solo el comando base) | **Sí** — escenario §5.5 producto GEN-34 «conservar datos» (§O.4) |
| «… **sin tocar la BD**» / «solo levantá la app» | **No** — solo túnel (si aplica) + `serve` + `dev` |
| «… **BD descartable**» / «con migrate fresh» | **Sí** — escenario descartable (§O.4); **confirmar** si la conexión apunta a RDS/Forge compartido |

**Contrato GEN-34:** «Iniciar entorno de desarrollo» = **aplicación en marcha + instalación alineada al código** cuando la fila de prueba es **modo directo** (SQL local/RDS alcanzable desde el PC). No es solo `npm run dev`. SoT: Framework `docs/02-producto/34-instalacion-actualizacion-proyecto.md` §5.5 · `docs/06-operacion/guia-humana-instalacion-actualizacion-operativa.md` §3.

El asistente debe:

1. **Detectar estructura** (no asumir siempre fullstack):
   - `backend/` + `frontend/` — host web habitual.
   - Solo `mobile/` — cliente Flutter (API externa o backend ya desplegado); ver **§O.6**.
   - `backend/` + `frontend/` + `mobile/` — **fullstack-web-flutter**: sync web en §O.4–O.5; Flutter en §O.6.

2. **SDK Cloudsmith (GEN-35):** si existe `backend/` o `frontend/` y el host consume `paqsuite/laravel-core` / `@paqsuite/react-core` desde Cloudsmith, comprobar (sin imprimir el valor) que exista `CLOUDSMITH_READ_TOKEN` en el entorno. Si falta, **no** arrancar `npm install` / `composer install` a ciegas: indicar la regla **`.cursor/rules/base/00-arquitectura/45-host-sdk-cloudsmith.mdc`** (variable de usuario Windows + `auth.json` Composer). Composer no lee `backend/.env` para el registry. Repo **solo `mobile/`** sin host web: esta comprobación **no aplica** salvo que el usuario también instale PHP host en el mismo workspace.

3. **Túnel / conectividad SQL (si aplica):** si el backend usa MySQL remoto vía túnel, abrirlo **antes** del sync y del `serve`, en terminal aparte (mantener abierta). Ejemplo documentado ERP:

```powershell
cd "C:\Programacion\PaqSuite-IA-ERP"
.\scripts\ssh-tunnel-mysql.ps1
```

O equivalente SSH documentado en el host. Si la BD es SQL Server/RDS directo desde `.env`, omitir túnel.

### O.4 — Sincronización de instalación (GEN-34), antes de `php artisan serve`

**No aplica** si el workspace **solo** tiene `mobile/` y la API es remota (sin `backend/` local). En ese caso saltar a **§O.6** salvo que el usuario pida levantar un backend en otra ruta.

Ejecutar **en `backend/`** salvo que el usuario pidió **sin tocar la BD**.

1. **Resolver instalación de prueba:** leer `PAQSUITE_CLIENTE` y `PAQSUITE_PROYECTO` de `backend/.env` (o variables documentadas del host). Si faltan, **preguntar** `{cliente}` + `{proyecto}` antes de continuar.
2. **Modo de ejecución:** si la fila `EMPRESAS_CONEXION` de esa instalación tiene **`agent_id` y `client_id` informados** (modo **gateway**), **no** ejecutar `installation:install` / `installation:update` / `sql:sync-dev` en local (el host no debe aplicar SQL directo al cliente). Informar que el SQL se actualiza vía agente (Forge/ops) y **continuar levantando** backend/frontend local salvo que el usuario pidió otra cosa (UI/API local; datos vía gateway). Alternativa: fila **directo** de dev documentada en el runbook del host.
3. **Comprobar CLI:** `php artisan list` debe incluir `paqsuite:installation:update` (y relacionados). Si *command not defined*, indicar bump de `paqsuite/laravel-core` (GEN-34 / GEN-35) y seguir `docs/06-operacion/runbook-install-update.md` transitorio; **no** simular éxito.
4. **Elegir escenario** (producto 34 §5.5):

   | Escenario | Cuándo | Comandos (orden) |
   |-----------|--------|------------------|
   | **Conservar datos** (default) | Comando base «Iniciá el entorno…» | `php artisan migrate` → `php artisan paqsuite:installation:update --cliente={cliente} --proyecto={proyecto} --non-interactive` |
   | **BD descartable** | Usuario lo pidió explícitamente y la BD no es prod/compartida sin confirmación | `php artisan migrate:fresh --seed` → (opcional complemento SP diccionario) `php artisan paqsuite:sql:sync-dev` si `PAQSUITE_ALLOW_SQL_SYNC_DEV=true` → si no hay manifiesto aplicado, `paqsuite:installation:install --cliente=… --proyecto=… --non-interactive` |
   | **Solo SP diccionario en SQLite/local mínimo** | Host documenta sync dev sin ciclo completo | `PAQSUITE_ALLOW_SQL_SYNC_DEV=true` + `php artisan paqsuite:sql:sync-dev` (no sustituye `update` en RDS con datos) |

   **`migrate` solo no sustituye `installation:update`** (misma norma que Forge §5.3 GEN-34).

   **Script del host (recomendado):** si existe `scripts/dev/sync-installation-sql.ps1` o `backend/scripts/dev/run-local-gen34-sync.php`, usarlo en lugar de encadenar artisan a mano (tenant bootstrap + SP host). Regla **`.cursor/rules/base/00-arquitectura/16-entorno-desarrollo-gen34.mdc`**.

5. **Evidencia:** tras sync exitoso, `php artisan paqsuite:installation:status --cliente={cliente} --proyecto={proyecto}` y resumir en chat (último run / manifiesto). Si el update falla (**exit 1**), **informar el error** y preguntar si igualmente levantar frontend/backend para depurar. **Exit 2 (gateway):** omitir SQL local y **seguir** con §O.5.
6. **Aviso regla 17:** si el working tree tiene migraciones/SP/manifiesto no aplicados aún en la BD usada, mencionarlo aunque el update haya corrido.

### O.5 — Levantar aplicación (terminales separadas)

1. **Backend** (nueva terminal):

```bash
cd backend
php artisan serve
```

2. **Frontend** (otra terminal):

```bash
cd frontend
npm run dev
```

3. Al **mostrar en el chat** las URLs del entorno ya levantado, incluir **siempre tres enlaces**:
   - **Frontend** (Vite; p. ej. `http://localhost:3000/` según `frontend/vite.config.ts`).
   - **Backend** (Laravel; p. ej. `http://127.0.0.1:8000` si `php artisan serve` usa host y puerto por defecto).
   - **OpenAPI (Swagger UI):** misma base URL que el backend + la ruta configurada en `backend/config/l5-swagger.php` (`documentations.default.routes.api`, actualmente **`/api/documentation`**). Ejemplo con backend en `127.0.0.1:8000`: `http://127.0.0.1:8000/api/documentation`. Si el usuario arranca el backend en otro host o puerto, ajustar la base en consecuencia.

Omitir frontend/OpenAPI si **no** existe `frontend/` (perfil mobile o backend API-only).

### O.6 — Entorno Flutter (`mobile/`)

Cuando exista `mobile/` o el usuario trabaje una TR `TR-MOB`:

1. Comprobar Flutter en PATH (`flutter --version`); si falla, [`07-instalacion-flutter-sdk-windows.md`](../../docs/01-mobile/07-instalacion-flutter-sdk-windows.md) y `setup-flutter-windows.ps1` donde el repo lo documente.
2. Desde `mobile/`: `flutter pub get` → `flutter test` (smoke local) antes de emulador si la TR no exige dispositivo.
3. **API local:** documentar URL en `docs/06-operacion/` del producto; emulador Android → `http://10.0.2.2:<puerto>` **sin** sufijo `/api/v1` en la base si la app ya lo concatena (referencia piloto smoke-backend).
4. **`flutter run`:** usar `-d <emulator-id>`; no asumir Windows desktop como target por defecto en TR de dispositivo.
5. Si el usuario pidió solo Flutter y **no** hay `backend/` en el repo, **no** ejecutar §O.4 ni `npm run dev`; validar contra API acordada (Forge, otro producto o lab).

---

## PARTE P – Agregar un idioma nuevo a la aplicación

### Comando: "Agrega el idioma {idioma}" / "Añadí el idioma {idioma}" / "Sumá el idioma {idioma}"

Cuando el usuario escriba algo como:
> Agrega el idioma de  
> Añadí el idioma catalán  
> Sumá el idioma ca  

(donde **{idioma}** es el **código ISO 639-1** de dos letras (`de`, `ca`, …) o un **nombre** del idioma del que se pueda inferir ese código de forma inequívoca), el asistente debe:

1. Leer **`.cursor/rules/40-i18n/40-i18n-alta-nuevo-idioma.md`** y tratarlo como **fuente de verdad** del alcance y el orden de trabajo.
2. **Resolver el código de locale** a implementar: si el usuario ya indicó un código de dos letras válido para el proyecto, usarlo; si indicó solo el nombre y hay ambigüedad (varios códigos posibles), **pedir confirmación explícita** del código antes de modificar archivos.
3. **Ejecutar el checklist** de esa regla para el código acordado: frontend (`i18n`, selector con bandera, `tokenStorage`), backend (validaciones y `AuthService`), cobertura de **menú, shell y todos los módulos** (JSON y cada pipeline por script que exista), tests, documentación y notas sobre DevExtreme u otras librerías, tal como figura en **`.cursor/rules/40-i18n/40-i18n-alta-nuevo-idioma.md`**.
4. Complementar con **`.cursor/rules/40-i18n/41-i18n-and-testid.md`** donde aplique (p. ej. obligación de claves en todos los locales, sin mezclar fallback español como sustituto de traducción).
5. Dejar **evidencia** de lo implementado y de lo pendiente (si algo requiere decisión humana o traducciones externas); **no** hacer commit ni push salvo autorización explícita del usuario (política del repo).

---

## PARTE Q – Manual de usuario / documentación funcional (usuario final y soporte)

### Comando (variantes explícitas y equivalentes)

Cuando el usuario escriba algo equivalente a cualquiera de estas formas (donde **[TEMA]** es el módulo, proceso, pantalla o funcionalidad a documentar, y **[NOMBRE_ARCHIVO]** es opcional y define el nombre del archivo Markdown de salida):

- `Genera el manual de usuario sobre [TEMA]`
- `Genera el manual de usuario sobre [TEMA] y llamarlo [NOMBRE_ARCHIVO]`
- `Crear manual de usuario sobre [TEMA]`
- `Documentar para usuario final y soporte el tema [TEMA]`
- `Generar documentación funcional para usuario y soporte sobre [TEMA]`

**También** debe interpretarse como **equivalente** cualquier instrucción que exprese con claridad la intención de generar un **manual funcional** para **usuarios finales** y **personal de soporte técnico** sobre un módulo, proceso, pantalla o funcionalidad del sistema (aunque no use las frases anteriores al pie de la letra).

El asistente debe:

1. Leer y seguir como **fuente de verdad** el archivo **`.cursor/rules/90-documentacion/90-manual-usuario.md`** (regla de manual de usuario del proyecto).
2. Tomar del mensaje del usuario el valor de **[TEMA]** (y, si el usuario lo indicó, **[NOMBRE_ARCHIVO]**; si no lo indicó, aplicar la convención de nomenclatura que defina **`.cursor/rules/90-documentacion/90-manual-usuario.md`** para el nombre del archivo).
3. **Ejecutar** el flujo descrito en esa regla: investigar en código y UI lo necesario, redactar en el tono y estructura allí definidos, y crear o actualizar el documento resultante en la ruta que **`.cursor/rules/90-documentacion/90-manual-usuario.md`** indique (p. ej. carpeta bajo `docs/99-manual-usuario/`), usando **[TEMA]** como foco del contenido y **[NOMBRE_ARCHIVO]** cuando corresponda al nombre del archivo.
4. Si faltara **[TEMA]** o hubiera ambigüedad sobre el alcance, **pedir aclaración** antes de generar el manual.
5. **Jira (regla 09):** comentario “manual actualizado” + ruta. **Sin** cambio de columna. MCP fail → no abortar.

---

## PARTE R – Despliegue estándar GitHub/Vercel/Forge

### Prompt simplificado

```text
Ejecutá la skill `.cursor/skills/Github-deployment-standard/SKILL.md`
para el proyecto `[NOMBRE_PROYECTO]`.
```

También debe interpretarse como equivalente:

```text
Configurá el despliegue estándar de `[NOMBRE_PROYECTO]`.
```

El valor entre corchetes es obligatorio y debe reemplazarse por el nombre real
del proyecto. El asistente debe:

1. Leer y seguir la skill `.cursor/skills/Github-deployment-standard/SKILL.md`
   y su documento SoT de despliegue.
2. Usar `[NOMBRE_PROYECTO]` para resolver los nombres de Vercel, Forge,
   dominios y backends definidos por el estándar.
3. Verificar primero el estado actual de GitHub, Vercel, Forge/EC2 y Route 53
   antes de modificar recursos.
4. No solicitar ni copiar credenciales, tokens o códigos de verificación en el
   chat; el usuario debe ingresarlos directamente cuando corresponda.
5. Pedir confirmación explícita antes de eliminar o modificar recursos de forma
   destructiva.
6. Entregar la matriz final de ramas, ambientes, dominios, backends y cambios
   realizados o pendientes.

Si no se informa `[NOMBRE_PROYECTO]`, pedirlo antes de ejecutar la skill.

### Perfiles con mobile (must leer antes de ejecutar R)

| Perfil | PARTE R (Vercel/Forge web) | Además |
|--------|---------------------------|--------|
| `web-fullstack` | Completo según skill | — |
| `web-capacitor` | Igual que web + verificar que el proyecto Vercel build incluye pipeline mobile/Capacitor si el producto lo documenta | `01-mobile/README.md` |
| `fullstack-web-flutter` | Web **completo**; CI con job `mobile-flutter` (`00-github-actions-ci-scaffold.md`) | Artefactos store: [`01-mobile/native/ci-firma-y-distribucion.md`](../../docs/01-mobile/native/ci-firma-y-distribucion.md) — **fuera** de Vercel |
| `mobile-flutter` (solo `mobile/`) | **No** exigir Vercel ni Forge del slug web salvo que exista `backend/` en el mismo repo | GitHub + CI Flutter; URL API en `docs/06-operacion/` |

Si el usuario pide «despliegue estándar» en un repo **solo Flutter**, **preguntar** si la API vive en otro host ya desplegado; no inventar un `{proyecto}.paqsystems.com` sin SPA web.

**R vs T:** esta parte **configura** la plataforma (proyecto Vercel, sitios Forge, DNS, ruleset). Para **actualizar una versión** (commit/PR/merge y comprobar Vercel/Forge) usar **PARTE T** («Actualizá la versión preview/productiva»).

### Skill asociada

```text
.cursor/skills/Github-deployment-standard/SKILL.md
```

---

## PARTE S — Adaptar host al modo de consumo del SDK Framework

### Comando (variantes)

Cuando el usuario escriba algo equivalente a:

```text
Adaptá el proyecto a consumir el SDK por repo labo
```

```text
Adaptá el proyecto a consumir el SDK por deploy
```

**También** debe interpretarse como equivalente (sinónimos del modo):

| Modo | Variantes aceptadas en el mensaje |
|------|-----------------------------------|
| **repo labo** (checkout local) | `repo labo`, `repo-lab`, `modo repo-lab`, `lab local`, `path local`, `file:` |
| **Deploy** (artefactos empaquetados) | `deploy`, `registry`, `Satis`, `Verdaccio`, `producción`, `release empaquetado` |

Si el mensaje no indica el modo, **pedir** explícitamente: *repo labo* o *deploy* (una sola opción por ejecución).

### Alcance — solo proyectos **host**

Esta parte aplica **únicamente** a repositorios **producto host** que consumen el SDK PaqSuite Framework (`paqsuite/laravel-core` + `@paqsuite/react-core`), no al monorepo Framework ni a repos sin esas dependencias.

**Excepción:** repositorio **solo** `mobile/` (Flutter contra API **externa** sin `laravel-core` en el workspace) → **PARTE S no aplica**; citar `adopcion-sdk-flutter.md` cuando existan paquetes Dart.

**Criterio de host (comprobar en el workspace actual):**

1. Existe carpeta `backend/` con `composer.json` que declara `paqsuite/laravel-core` en `require`, **o**
2. Existe carpeta `frontend/` con `package.json` que declara `@paqsuite/react-core` en `dependencies` / `devDependencies`.

Si **ninguna** condición se cumple, responder de forma clara y **no** modificar archivos:

```text
La Parte S no corresponde a este repositorio: no es un host del SDK Framework
(paqsuite/laravel-core / @paqsuite/react-core). Usá esta parte solo en productos
que adopten GEN vía laravel-core y react-core.
```

### Ruta del Framework en disco (modo repo labo)

Por defecto el checkout hermano del host vive en la misma carpeta padre que el producto, con nombre de carpeta **`PaqSuite-IA-FRAMEWORK`** (convención PaqSuite; el usuario puede decir «programacion-ia-framework» u otro alias verbal — resolver la ruta real en disco antes de cablear).

Rutas relativas típicas **desde la raíz del host** (ajustar si el sibling tiene otro nombre pero existe):

| Capa | Ruta relativa al host |
|------|------------------------|
| Frontend (`react-core`) | `../PaqSuite-IA-FRAMEWORK/packages/js/react-core` |
| Backend (`laravel-core`) | `../PaqSuite-IA-FRAMEWORK/packages/php/laravel-core` |

Si el directorio no existe, **informar** y no inventar paths en `composer.json` / `package.json` hasta que el usuario confirme la ubicación del monorepo Framework.

### Documentación SoT (leer antes de tocar pins)

| Documento | Uso |
|-----------|-----|
| `docs/01-arquitectura/deploy-sdk-package-repos.md` | Contrato deploy vs repo-lab |
| `docs/01-arquitectura/ritual-bump-sdk.md` | Pins, locks, smoke tras cambio de modo |
| `frontend/MODO-REPO-LAB.md` (si existe en el host) | Resumen FE/BE lab |
| Framework `docs/06-operacion/adopcion-sdk-registry.md` | Registries y `sdk-link` |

**Deploy (MUST para PR a `develop` / Forge / Vercel):** Cloudsmith (`paqsystems/paqsuite-sdk`). Satis, Verdaccio, Tailscale y rutas `file:` **no** son modo deploy. Detalle de tokens y `.npmrc`/Composer: regla **`.cursor/rules/base/00-arquitectura/45-host-sdk-cloudsmith.mdc`** y skill de despliegue (**PARTE R**).

### Comportamiento — modo **repo labo**

Objetivo: desarrollo local contra el **código fuente** del Framework en disco, sin depender de Satis/Verdaccio en el install diario.

1. **Verificar** que el sibling Framework existe y contiene `packages/js/react-core` y `packages/php/laravel-core`.
2. **Frontend** (si el host tiene `frontend/`):
   - En `package.json`, pin `"@paqsuite/react-core": "file:../PaqSuite-IA-FRAMEWORK/packages/js/react-core"` (o ruta relativa correcta desde `frontend/` → suele ser `file:../../PaqSuite-IA-FRAMEWORK/packages/js/react-core`).
   - En `vite.config.ts`, alias de desarrollo hacia el **source** del paquete (`src/index.ts`, `auth.css`, `shell.css`) apuntando al mismo checkout — patrón de referencia: `frontend/MODO-REPO-LAB.md` y el host Partes.
   - Ejecutar `npm install` en `frontend/` y dejar constancia en el resumen (no commitear salvo autorización del usuario).
3. **Backend** (si el host tiene `backend/`):
   - **Preferido:** mantener `composer.json` con repositorio **Satis** (sin repo `path` commiteado) y enlazar vendor local con el script del Framework `tools/sdk/sdk-link.ps1` (o equivalente documentado en adopción SDK) apuntando al checkout sibling.
   - **Alternativa solo lab** (si la TR del producto lo permite): repositorio Composer `type: path` temporal — **advertir** que no debe mezclarse con deploy Forge/Vercel; revertir **antes** de «Hacé PR a develop» (**PARTE N**).
   - Ejecutar `composer install` / link según el script y verificar `composer show paqsuite/laravel-core`.
4. **Documentar** en el mensaje final: modo activo, rutas usadas, comandos ejecutados, y recordatorio de volver a **deploy** antes de release (ver checklist en `deploy-sdk-package-repos.md` § «Modo repo-lab local»).
5. **No** hacer commit ni push salvo autorización explícita del usuario.

### Comportamiento — modo **deploy**

Objetivo: consumir **versiones publicadas** (locks commiteables, builders Forge/Vercel/CI sin checkout Framework).

1. **Frontend** (si aplica):
   - Quitar alias `vite.config.ts` que apunten al monorepo Framework (resolver solo vía `node_modules` / paquete instalado).
   - En `package.json`, reemplazar `file:` por versión **semver** pinneada acorde al host (`ritual-bump-sdk.md` o el pin ya publicado en Cloudsmith).
   - Asegurar `frontend/.npmrc` versionado **solo** con `@paqsuite:registry=https://npm.cloudsmith.io/paqsystems/paqsuite-sdk/` y `always-auth=true` (**sin** token).
   - `npm install` en `frontend/` con `CLOUDSMITH_READ_TOKEN` en el entorno (no imprimir el valor); regenerar lock si hace falta.
2. **Backend** (si aplica):
   - En `composer.json`, repositorio Composer Cloudsmith (`https://composer.cloudsmith.io/basic/paqsystems/paqsuite-sdk/`); **eliminar** repos `path` al Framework y URLs Satis si estuvieran commiteados.
   - Desvincular link local (`sdk-link` inverso o `composer install` limpio) y actualizar `paqsuite/laravel-core` con autenticación runtime (`COMPOSER_AUTH`), sin escribir el token en el repo.
   - Verificar que `composer.lock` no referencia rutas locales al monorepo.
3. **Smoke mínimo** sugerido al cerrar: `composer show paqsuite/laravel-core`, `npm list @paqsuite/react-core`, health/login si el entorno está disponible.
4. **Commit / push:** no, salvo autorización explícita — **excepción:** el comando **«Hacé PR a develop»** (**PARTE N**) **sí** autoriza adaptar a deploy, commitear, pushear y abrir el PR.

### Anti-patrones

| Anti-patrón | Efecto |
|-------------|--------|
| Aplicar Parte S en `PaqSuite-IA-FRAMEWORK` | No es host; confunde origen del SDK |
| Abrir PR a `develop` con `file:` / alias Vite / Composer `path` | Preview y Forge no tienen el checkout Framework; el build falla |
| Commitear repo Composer `path` al Framework «por comodidad» | Forge deploy rompe; viola contrato empaquetado |
| Cambiar modo sin regenerar lock | Drift entre dev y CI |

---

## PARTE T — Actualizar versión preview (`develop`) o productiva (`main`)

Actualiza una versión en los ambientes: GitHub (commit/push/PR/**merge**) y después comprueba **Vercel** (frontend) y **Forge** (backend). **No** sustituye la **PARTE R** (alta/configuración de la plataforma de despliegue) ni la **PARTE N** (solo abrir PR a `develop` sin merge).

SoT de ambientes: `.cursor/docs/00-deploy-github-vercel-route53-forge.md` y `.cursor/docs/00-urls-deploy-proyecto.md`. Política de ramas: regla **18**. Aviso de versión/BD: regla **17**. Hosts SDK: **PARTE S** modo **deploy** antes de mergear a `develop`.

Este comando **autoriza** commit, push de la rama de trabajo, abrir PR y **fusionar el PR en GitHub**. **Prohibido:** push directo a `develop`/`main`, `--force`, `--admin`, merge local + push a protegidas.

### Comandos

Cuando el usuario escriba algo equivalente a cualquiera de estas formas, elegir el **modo** y ejecutar esa rama (no mezclar preview y productiva en la misma corrida salvo que pida las dos en orden **preview → productiva**).

**Invocación canónica:** verbo **Actualizar** (no «Desplegar» ni «Configurar el despliegue» — esos no disparan la PARTE T; «Configura el despliegue estándar…» es **PARTE R**).

**Modo Preview / develop** (pre-producción):

```text
Actualizá la versión preview
Actualizá la versión develop
Actualizá preview
Actualizá develop
Actualiza develop
Actualiza preview
Publicá en preview
Publicá en develop
```

**Modo Productiva / main** (producción):

```text
Actualizá la versión productiva
Actualizá la versión de producción
Actualizá producción
Actualizá productiva
Actualiza producción
Actualiza main
Actualiza productiva
Publicá en producción
Publicá en main
```

También debe interpretarse como equivalente cualquier instrucción que pida **actualizar** esa versión (preview/develop o productiva/main) y **confirmar** el resultado en Vercel y Forge.

### Matriz de ambientes (MUST)

Resolver `{proyecto}` desde `docs/06-operacion/urls-deploy.md` del workspace; si no existe, desde el registro BASE `.cursor/docs/00-urls-deploy-registro.md` o los nombres reales de Vercel/Forge. No inventar el slug.

| Modo | Rama GitHub | Frontend Vercel | Backend Forge | Health |
|------|-------------|-----------------|---------------|--------|
| **Preview** | `develop` | `https://dev.{proyecto}.paqsystems.com/` | sitio `{proyecto}paqsystems-dev` → `https://{proyecto}paqsystems-dev.on-forge.com/` | `GET /api/v1/health` |
| **Productiva** | `main` | `https://{proyecto}.paqsystems.com/` | sitio `{proyecto}paqsystems` → `https://{proyecto}paqsystems.on-forge.com/` | `GET /api/v1/health` |

Preview **nunca** debe apuntar al backend de producción ni al revés.

Si el repo **no** tiene Vercel/Forge (p. ej. este BASE), completar GitHub y declarar esas capas **no aplica** — no simular un deploy.

### Herramientas

| Capa | Cómo |
|------|------|
| Git / PR / merge | `gh` (`pr create`, `pr view`, `pr checks`, `pr merge`) + git local. User rule de PRs. |
| Vercel | MCP `user-vercel`: `list_projects`, `list_deployments` (`branch`, `sha`, `target`), `get_deployment`, `get_deployment_events`, `get_runtime_errors`. CLI `vercel` solo si MCP falla. |
| Forge | MCP `user-laravel-forge-mcp`: `list-sites` / `list-organization-sites`, `list-deployments`, `get-deployment-status`, `get-deployment`, `get-deployment-log`, `get-site-healthcheck`; `create-deployment` **solo** si el merge no disparó deploy (ver **Verificación post-merge**). |
| Health HTTP | `GET` del health y del dominio Vercel (código, no secretos). |

**No** imprimir tokens, `.env`, logs con credenciales ni cuerpos de environment.

### Comportamiento — modo Preview (`develop`)

1. **Rama actual:** `git status` / `git branch --show-current`. Si es `develop`, `main` o `master`: **no** push ni PR hacia sí misma. Informar la política **18**. Si hay cambios sin commitear en `develop`/`main`, **no** crear una rama por iniciativa propia: pedir que pasen a una rama de trabajo o que usen productiva si `develop` ya tiene lo deseado. Si el árbol está limpio y `origin/develop` ya contiene el trabajo, saltar a **verificación** (punto 7) e informar que no hubo PR nuevo.
2. **Host SDK:** mismos puntos **2–4** de la **PARTE N** (criterio de host + modo **deploy** Cloudsmith). Si el host aún apunta a repo labo (`file:`, alias Vite, Composer `path`), adaptar, commitear y pushear **antes** del PR. Bloqueo de token Cloudsmith → **no** mergear.
3. **Aviso regla 17:** antes del commit, avisar migrate/seed/`.env` si el diff lo exige.
4. **Commit y push:** si hay cambios, commit + push de la rama de trabajo (`-u` si no trackea). Si no hay cambios locales pero la rama está ahead, solo push. No commitear secretos. Este comando **autoriza** commit y push (a diferencia de «Commiteá» a secas).
5. **PR a `develop`:** reutilizar el PR abierto de esta rama si existe; si no, `gh pr create --base develop` (cuerpo **N1** / `_PR-prompt.md` si aplica). Destino **solo** `develop`. **Cierre Jira Parte N** al abrir el PR (regla **09**).
6. **Esperar checks y merge:** `gh pr checks` / `gh pr view --json mergeable,mergeStateStatus,statusCheckRollup`. Cuando el PR sea mergeable y los checks requeridos pasen: `gh pr merge <n>` con un método **permitido** por el repo (`--squash` típico en feature → `develop`). **`--delete-branch`** solo para la rama de trabajo (nunca borrar `develop`/`main`). **Prohibido** `--admin`, `--force` y merge local + push a `develop`.
7. **Verificar Preview** (punto común **Verificación post-merge** más abajo) sobre `develop` / target preview / sitio `{proyecto}paqsystems-dev`. SHA = merge commit en `origin/develop`.
8. **Respuesta final** con la plantilla de veredicto.

Si el merge está bloqueado (reviews, conversaciones, check `only-develop`, conflicto): **no** bypassear; informar el bloqueo y el veredicto **ERROR** / no fusionado.

### Comportamiento — modo Productiva (`main`)

1. **Alcance:** promover **`origin/develop` → `main`**. **No** commitear ni pushear la rama de trabajo actual. **No** abrir PR de una feature a `main`.
2. **Trabajo local no promovido:** `git fetch`. Si la rama actual tiene commits que **no** están en `origin/develop`, listarlos y **detener**: primero Preview (**este mismo comando** en modo develop). Cambios sin commitear: avisar que **no** entran en producción.
3. **SDK en `origin/develop`:** mismas comprobaciones de modo **deploy** que la **PARTE N** punto 3 sobre el árbol de `develop` (no sobre un repo labo local). Si `develop` tiene `file:` / path Framework, **no** abrir PR a `main`.
4. **PR `develop` → `main`:** reutilizar PR abierto con `base=main` y `head=develop` si existe; si no, `gh pr create --base main --head develop`. Si GitHub rechaza porque `head` no es `develop`, **no** continuar (check `only-develop`).
5. **Merge:** esperar checks; `gh pr merge <n>` con método permitido (**no** `--admin`; **no** borrar `develop`). Conflicto o reviews pendientes → informar y no bypassear.
6. **Verificar Production** sobre `main` / target production / sitio `{proyecto}paqsystems`. SHA = merge commit en `origin/main`.
7. **Jira:** comentario con URL del PR a `main` y resultado Vercel/Forge. **No** aplicar de nuevo el algoritmo Desplegado de **N** (ese es al abrir PR a `develop`). MCP fail → no abortar el informe de deploy.
8. **Respuesta final** con la plantilla de veredicto.

### Verificación post-merge (Vercel + Forge)

Tras el merge, **poll** (no un único wait largo). Tope orientativo **10–15 min**. Si al tope sigue `BUILDING`/`QUEUED`/`deploying`: veredicto **EN CURSO** (no afirmar OK).

1. **GitHub:** PR `MERGED`; SHA en la rama destino (`origin/develop` o `origin/main`).
2. **Vercel:** localizar el proyecto del `{proyecto}`; `list_deployments` filtrando `branch` + `sha` (o el más reciente de ese `target`). Éxito = `READY` en el `target` correcto (`preview` vs `production`). `ERROR`/`CANCELED`/`BLOCKED` = fallo: leer eventos/errores de runtime **sin** volcar secretos. Comprobar que la URL canónica del SoT corresponde a ese deploy.
3. **Forge:** localizar el sitio por nomenclatura (`{proyecto}paqsystems-dev` o `{proyecto}paqsystems`). Si push-to-deploy no dispara un deploy nuevo en ~2 min, **una** vez `create-deployment` y volver a poll. Éxito = deploy finished/successful del SHA (o del latest coherente) + health check Forge apuntando a `/api/v1/health` o `GET` HTTP 2xx de ese endpoint.
4. **Cruce de ambiente:** Preview no debe haber desplegado el sitio de producción, ni Production el de `-dev`.
5. Si MCP Vercel o Forge no está autenticado: intentarlo por CLI documentado; si no, declarar esa capa **no verificada** y el veredicto no puede ser OK global.

### Plantilla de respuesta (MUST)

```text
# Resultado de la actualización

- Modo: Preview (develop) | Productiva (main)
- Repo / rama origen → destino / PR URL / SHA

| Capa | Recurso | Estado | Evidencia |
|------|---------|--------|-----------|
| GitHub | PR #… mergeado | OK / ERROR / BLOQUEADO | URL |
| Vercel | proyecto / target / URL | READY / ERROR / EN CURSO / NO APLICA / NO VERIFICADO | SHA + estado |
| Forge | sitio / URL API | OK / ERROR / EN CURSO / NO APLICA / NO VERIFICADO | deploy + health |

Veredicto: OK | OK con observaciones | EN CURSO | ERROR
```

- **OK:** merge hecho y Vercel + Forge (aplicables) en éxito.
- **OK con observaciones:** deploy OK pero health lento, aviso regla 17 (migrate/seed pendiente en servidor), o una capa no aplica.
- **EN CURSO:** merge OK, builders aún no terminaron al tope de espera.
- **ERROR:** no se mergeó, o Vercel/Forge falló, o el ambiente cruzado está mal.

Incluir el aviso de **regla 17** si hay migrate/seed/`.env` que Forge **no** aplica solo con el deploy.

### Anti-patrones

| Anti-patrón | Efecto |
|-------------|--------|
| Push directo a `develop`/`main` | Viola regla **18** |
| PR feature → `main` en modo productiva | El check `only-develop` debe fallar; no es el flujo |
| Merge `--admin` o local + push | Saltea protección |
| Afirmar OK con un screenshot o un `READY` de otra rama | Falso positivo |
| Disparar `create-deployment` en el sitio de prod durante Preview | Cruce de ambiente |
| Commitear la feature en el modo productiva | Producción recibiría trabajo no promovido vía `develop` |

### Cierre Jira (MUST)

- **Preview:** al abrir el PR a `develop`, algoritmo **Parte N** (Finalizado → Desplegado). Tras verificar: comentario con veredicto Vercel/Forge.
- **Productiva:** comentario en los issues del alcance (URL PR `develop` → `main` + veredicto). Sin nueva transición de columna salvo pedido explícito.
- MCP fail → no abortar la actualización ni el informe.

---

## PARTE U — Scaffold / inicio de proyecto (perfil y mobile)

Antes de generar código en un **repo nuevo** o rescaffold parcial, el asistente debe **enrutar** según perfil. SoT de perfiles: **`.cursor/docs/00-inicio-arquitectura.md`** (tabla perfiles) · mobile nativo: **`.cursor/docs/00-inicio-arquitectura-mobile-nativo.md`**.

### Comandos (equivalentes)

```text
Scaffoldeá el proyecto [NOMBRE] en modo MONO/MULTI
Inicializá un proyecto PaqSuite con backend y frontend
Scaffoldeá un proyecto mobile Flutter solo
Inicializá proyecto web + Flutter nativo
```

También: invocar con **plataforma + perfil + MONO|MULTI** sin usar el verbo «scaffold» debe seguir esta misma parte.

### Enrutado obligatorio (MUST)

| Perfil | Prompt principal | Guías | Carpetas típicas |
|--------|------------------|-------|------------------|
| `web-fullstack` | [`scaffold-fullstack-inicio-proyecto.md`](../../prompts/scaffold-fullstack-inicio-proyecto.md) | `.cursor/docs/00-inicio-arquitectura.md` | `backend/`, `frontend/` |
| `web-capacitor` | Igual fullstack + §Capacitor en prompt | `.cursor/docs/01-mobile/README.md` · GEN-22 | `frontend/` + Capacitor |
| `mobile-flutter` | [`scaffold-mobile-nativo-inicio-proyecto.md`](../../prompts/scaffold-mobile-nativo-inicio-proyecto.md) | `.cursor/docs/00-inicio-arquitectura-mobile-nativo.md` | `mobile/` (± docs) |
| `fullstack-web-flutter` | Fullstack **fase 1** + mobile nativo **fase 2** | Ambas guías `.cursor/docs/` | `backend/`, `frontend/`, `mobile/` |

**Prohibido** usar solo `scaffold-fullstack-inicio-proyecto.md` cuando el perfil es `mobile-flutter` (sin web). **Prohibido** crear `mobile/` Flutter por defecto al pedir «mobile» en create-app — eso es **Capacitor** salvo perfil Flutter explícito.

### Datos mínimos antes de scaffoldear

1. **Perfil** (tabla arriba). Si el usuario dice «con mobile» sin más → **preguntar:** Capacitor (`web-capacitor`) vs Flutter (`mobile-flutter` / `fullstack-web-flutter`).
2. **MONO** o **MULTI** (modalidad empresarial).
3. **Slug `{proyecto}`** — obligatorio si hay deploy web Vercel/Forge.
4. **Backend (solo Flutter):** `PROPIO` \| `API_COMPARTIDA` \| `EXTERNO` + URL/OpenAPI si externo.
5. **Symlinks** según `symlinks_paqsuite_ia.md` — verificar; no crear sin consentimiento del humano.

### Comportamiento del asistente

1. Leer el prompt enrutado y la guía base correspondiente **completa** antes de escribir archivos.
2. **`web-fullstack` / `web-capacitor`:** ejecutar `scaffold-fullstack-inicio-proyecto.md`; no commit/push salvo pedido.
3. **`mobile-flutter`:** ejecutar `scaffold-mobile-nativo-inicio-proyecto.md`; **no** exigir `@paqsuite/react-core` ni Vercel.
4. **`fullstack-web-flutter`:** orden fijo — backend+frontend (fullstack) → `mobile/` (prompt nativo, backend **PROPIO**). Un solo OpenAPI del host.
5. Tras scaffold web con deploy: recordar **PARTE R** solo si aplica el perfil; Flutter store/CI es documentación `01-mobile/native/ci-firma-y-distribucion.md`.
6. **PARTE O** posterior: §O.4–O.5 si hay `backend/`; §O.6 si hay `mobile/`.
7. **Jira (opcional):** no crear Epic automáticamente; si el producto inicia SDD formal, **A0** sobre SPEC del producto.

### Anti-patrón

| Anti-patrón | Corrección |
|-------------|------------|
| Pedir fullstack y generar solo `mobile/` | Confirmar perfil |
| Capacitor + `mobile/` Flutter duplicados sin pedido | Un solo stack cliente por feature salvo `fullstack-web-flutter` |
| Olvidar overlay `docs/00-Contexto/mobile-native/` en Flutter | MONO vs MULTI en headers/login |
| `@paqsuite/create-app` con «Mobile» = Flutter | Documentar Capacitor; Flutter = prompt U |

---

## Reglas generales (aplican a todos los comandos)
- No inventar prompts fuera de los definidos.
- **Control de Calidad — Jira (MUST, todos los hosts):** registrar un hito (agente o a mano) = **solo markdown**. Crear/transicionar Jira **solo** en **PARTE G** (A0 embebido si falta `Jira:`). Prohibido A0 al «generá un hito en CC».
- No modificar HU ni TR sin dejar trazabilidad.
- El reemplazo de placeholders debe ser textual y completo.
- Si el archivo indicado no existe o no es accesible,
  solicitar aclaración antes de continuar.
- Respetar todas las reglas del proyecto y de `.cursor/rules`.

---

## Beneficio
Esta regla define el flujo **Open-Spec completo** como **predeterminado**: **A** (`openspec-01`) → **A1** → **B** (`openspec-02`) → **B1** → **C** (`openspec-03`) → **D1** → **D** (`openspec-04-Ejecucion-de-una-TR`) → **E** → **F1** → **F** (`openspec-05`). La **Parte J** encadena **A+B** desde `docs/02-producto/`; la **Parte K** es **excepción** con deuda explícita hacia **A**.

Correcciones: registro CC (markdown, **sin** Jira) → **G** (**A0 embebido** si falta `Jira:`; **§0** cuando cambia el alcance; **L** si solo SPEC-update; **G** incluye **cierre** del bloque CC → **Especificado** en *Referencia del control* y Epic → **Control calidad**) → **D** → **E** → **F** → **I** (punto **11** antes de HU/TR cuando exista SPEC-update). **H** opcional si solo hace falta **Especificado** sin volcado **G**. Atajo **M** si solo se unifica SPEC.

Referencias: **`.cursor/rules/00-arquitectura/08-open-spec-gobernanza.md`**, **`docs/_base/_OPEN-SPEC-METODOLOGIA.md`**.

Además: Git (**N**, incluido **PR a develop** con precondición SDK **deploy** en hosts), entorno (**O**, incl. **§O.6** Flutter), i18n (**P**), manual (**Q**), despliegue estándar (**R**, matriz por perfil mobile), cableado SDK host (**S**), actualizar versión Preview/Productiva con merge + Vercel/Forge (**T**), scaffold/inicio por perfil (**U**), modelo de datos vía **Parte J**.

Permite usar comandos cortos, claros y sin copy/paste,
reduciendo errores humanos y mejorando la productividad.

### Invocaciones combinadas

Si el usuario escribe en un mismo mensaje ambas frases (por ejemplo: **Iniciá el entorno de desarrollo** y **ejecutá los tests**), el asistente debe aplicar primero la PARTE **O** (sync GEN-34 §O.4 salvo «sin tocar la BD» o repo solo `mobile/`; luego terminales con backend y frontend si existen, §O.6 si hay `mobile/`) y luego la PARTE **E** (solo capas presentes: backend, frontend, Flutter). Las invocaciones son acumulables en el orden **O → E**.

**Scaffold + entorno:** «Scaffoldeá … e iniciá el entorno» → orden **U → O** (no invertir).

### Funciones de las Skills

| Paso | Skill | Pregunta que responde |
|------|-------|------------------------|
| **A1** | `/spec-ambiguity-review` | ¿El SPEC es claro antes de HU? |
| **B1** | `/enrich-user-story` | ¿La HU e bien derivada del SPEC? |
| **C1** | `/tr-ambiguity-review` | ¿La TR es implementable sin interpretar? (contratos, envelope, dependencias, AC) |
| **D1** | `/ai-planning-mode` | ¿Cómo codificar (archivos, orden, riesgos técnicos)? |
| **F1** | `/agent-verification-guide` | ¿La documentación y la codificación son consistentes? |
| **N1** | `/write-pr-report` | ¿Qué va en el PR y con qué evidencia está listo para revisión humana? |

---

## PARTE V — Generar builds productivos Android/iOS

### Prompt

Usar:

```text
.cursor/prompts/generar-build-mobile-productivo.md
```

Invocación recomendada:

```text
Generá los builds productivos Android e iOS del proyecto [RUTA_PROYECTO].
Perfil: [mobile-flutter | web-capacitor | fullstack-web-flutter].
Leé y actualizá `VERSION-MOBILE` en la raíz del host.
Si no se informa una versión, tomá `version` de `VERSION-MOBILE`.
Incrementá los build numbers de Android/iOS según corresponda.
Generá APK Android y IPA iOS.
Al finalizar informá la carpeta y el nombre exacto de cada artefacto.
```

### Alcance

- Genera builds **release/productivos firmados**, no debug.
- Android: `.apk`; `.aab` solo si también se solicita el artefacto para
  Google Play.
- iOS: `.ipa`.
- No inicia emuladores ni simuladores.
- No publica automáticamente en Play Store, TestFlight ni App Store.
- Debe informar la ruta absoluta y el nombre exacto de cada archivo generado.

### Reglas de plataforma

- Flutter nativo: usar `flutter build apk --release` y, en macOS con firma,
  `flutter build ipa --release`.
- Capacitor: ejecutar el build web productivo, `cap sync` y Gradle release;
  iOS requiere Xcode/macOS o CI macOS.
- En Windows se puede generar Android si la firma está configurada, pero no se
  debe afirmar que se generó un `.ipa` firmado.
- Si faltan certificados, perfiles, keystore o secretos de firma, detener la
  plataforma afectada e informar el bloqueo.
- Cada host que genere builds móviles debe tener un archivo
  `VERSION-MOBILE` en su raíz. El archivo es la fuente persistente de versión
  y numeración de builds del host; no se debe leer ni actualizar el archivo de
  BASE o Framework.
- `VERSION-MOBILE` debe conservar, como mínimo, `version`,
  `androidBuildNumber` e `iosBuildNumber`. Android usa `version` +
  `androidBuildNumber`; iOS usa `version` + `iosBuildNumber`.
- Antes de construir, leer y validar los valores. Si el archivo no existe,
  detenerse e informar el bloqueo; no crear valores implícitos durante el
  build.
- Actualizar el número de build en `VERSION-MOBILE` únicamente después de
  verificar que la plataforma correspondiente fue generada correctamente.
  Android e iOS pueden avanzar de forma independiente.
- No ejecutar dos builds productivos concurrentes del mismo host con el mismo
  `VERSION-MOBILE`; si existe riesgo de concurrencia, detenerse e informar.

El prompt completo define prerrequisitos, comandos, verificación, nombres,
carpetas, tamaño, hash y formato obligatorio de cierre.

---

## Prompts para Mobile Nativo

Este capítulo es obligatorio cuando el alcance usa **Flutter nativo**. Su
objetivo es impedir que un proceso Flutter sea tratado como Capacitor o como
frontend web durante cualquier etapa del SDD.

### 1. Diferencia obligatoria: Capacitor vs Flutter

No usar «mobile» sin especificar la superficie:

| Superficie | Identificación | Carpeta habitual | Contrato |
|---|---|---|---|
| Capacitor | `GEN-22`, `CAPACITOR` | `frontend/` | React/DevExtreme; rama `isNativeApp()` |
| Flutter nativo | `GEN-33`, `MOBILE_NATIVE`, `FLUTTER` | `mobile/` u otra ruta declarada | Widgets Flutter; `TR-MOB` |

Flutter nativo no usa `@paqsuite/react-core`, DevExtreme, Vitest ni
Playwright como estrategia predeterminada. Una HU que incluya web y Flutter
debe descomponerse en TR hermanas, no mezclar ambas superficies
implícitamente.

### 2. U — Scaffold

Usar `scaffold-mobile-nativo-inicio-proyecto.md`, nunca solamente el prompt
fullstack si el perfil es solo Flutter.

Prompt recomendado:

```text
Scaffoldeá el proyecto [NOMBRE] con perfil mobile-flutter,
modalidad MONO/MULTI, backend PROPIO/API_COMPARTIDA/EXTERNO,
stack Flutter y directorio de trabajo [RUTA].
```

Antes de scaffoldear deben estar definidos:

- perfil: `mobile-flutter` o `fullstack-web-flutter`;
- modalidad: `MONO` o `MULTI`;
- backend: `PROPIO`, `API_COMPARTIDA` o `EXTERNO`;
- proveedor y OpenAPI si la API es externa;
- plataformas objetivo: Android/iOS, salvo excepción documentada.

### 2.1. Branding obligatorio del host Flutter

En cada host Flutter nativo, el scaffold debe instalar el recurso corporativo
base y dejar configurada su regeneración. No tratar el icono como un detalle
manual posterior:

1. Resolver la raíz local de `PaqSuite-IA-BASE` y copiar
   `<BASE_ROOT>/.cursor/assets/mobile/app_icon.png` a
   `<host>/Mobile/assets/icon/app_icon.png`. Ese archivo debe tratarse como el
   logo de la aplicación, no como un recurso opcional. Si el host ya usa
   `mobile/` por compatibilidad histórica, conservar esa carpeta y usar
   `<host>/mobile/assets/icon/app_icon.png`.
2. Agregar `flutter_launcher_icons: ^0.14.4` en `dev_dependencies`.
3. Agregar en `Mobile/pubspec.yaml`:

```yaml
flutter_launcher_icons:
  android: launcher_icon
  ios: true
  image_path: assets/icon/app_icon.png
  min_sdk_android: 21
  remove_alpha_ios: true
```

4. Ejecutar desde `Mobile/`:

```powershell
flutter pub get
dart run flutter_launcher_icons
```

5. Verificar los recursos generados en Android e iOS, confirmar que el APK/IPA
   usa ese archivo como logo de la aplicación y documentar en el README del
   host el origen, la ruta y el comando de regeneración.

El host puede usar otro branding aprobado, pero debe conservar el formato
cuadrado 1024 × 1024 px, la ruta `Mobile/assets/icon/app_icon.png` (o la
equivalente histórica `mobile/assets/icon/app_icon.png`) y la misma
configuración para que el build y la evidencia SDD sean reproducibles.

En `fullstack-web-flutter`, ejecutar primero el scaffold web y después el
prompt nativo. No crear Flutter automáticamente ante la palabra genérica
«mobile»: preguntar si se trata de Capacitor o Flutter.

### 3. A — SPEC

El SPEC debe declarar explícitamente:

```text
superficie: MOBILE_NATIVE
stackCliente: FLUTTER
tipoTr esperado: TR-MOB
GEN: GEN-33
```

Si también existe web, declarar el dominio común y separar el anexo o la
presentación mobile. No aplicar GEN-22/Capacitor a un alcance que sea Flutter.

Prompt recomendado:

```text
Creá el SPEC indicando explícitamente:
superficie MOBILE_NATIVE,
stackCliente FLUTTER,
GEN-33,
y sin aplicar GEN-22/Capacitor.
```

### 4. B — HU

Generar la HU exclusivamente desde el SPEC. En sus metadatos y criterios de
aceptación conservar qué es común, qué es solo Flutter y qué es solo web.
Escribir `solo Flutter` o `MOBILE_NATIVE`; no escribir solamente `solo mobile`.

Prompt:

```text
Generá la HU a partir del SPEC [ruta completa].
Conservá la separación MOBILE_NATIVE/FLUTTER frente a WEB o CAPACITOR.
```

### 5. C — TR

Generar TR hermanas cuando corresponda. Una TR Flutter debe incluir:

```text
tipoTr: TR-MOB
superficie: MOBILE_NATIVE
stackCliente: FLUTTER
repositorioPropietario: [repo]
directorioTrabajo: [ruta real]
modalidad: MONO/MULTI
backend: PROPIO/API_COMPARTIDA/EXTERNO
evidencia:
  - flutter test
  - flutter test integration_test
  - matriz-verificacion-mobile
```

El `directorioTrabajo` es obligatorio cuando el código no está en
`mobile/`, por ejemplo `apps/smoke-flutter/`. No asumir que la presencia de
`frontend/` habilita pruebas web.

Prompt:

```text
Generá la TR con tipoTr TR-MOB, superficie MOBILE_NATIVE,
stackCliente FLUTTER, repositorio propietario [repo]
y directorio de trabajo [ruta real].
```

No mezclar Playwright e `integration_test` en una misma TR, salvo que la TR
declare explícitamente una superficie `MIXTA` y separe los comandos.

### 6. C1 — Ambigüedad de la TR

Ejecutar `/tr-ambiguity-review` antes de D1. La revisión debe comprobar como
mínimo `tipoTr`, `superficie`, `stackCliente`, repositorio, directorio,
contrato API y estrategia de tests.

Prompt:

```text
Revisá la ambigüedad de la TR [ruta completa] y verificá especialmente
tipoTr, superficie, stackCliente, repositorio, directorio y estrategia Flutter.
```

Si la TR no permite saber dónde se ejecutan los tests o qué herramientas están
prohibidas, el resultado debe ser **No apto** hasta corregirla.

### 7. D1 y D — Planificación e implementación

Usar siempre la ruta completa de la TR:

```text
Planificá la implementación de la TR [ruta completa],
tipoTr TR-MOB, superficie MOBILE_NATIVE, stack FLUTTER.
```

```text
Ejecutá la TR [ruta completa].
Es una TR-MOB de superficie MOBILE_NATIVE y stack FLUTTER.
```

`openspec-04-Ejecucion-de-una-TR.md` es la fuente de verdad. La implementación
debe seguir las reglas Flutter, usar kardex cuando corresponda y actualizar la
trazabilidad de la TR.

### 8. E — Tests

No usar únicamente «Ejecutá los tests» en un repositorio con varias
superficies. Usar:

```text
Ejecutá los tests de la TR [ruta completa].
Es TR-MOB, superficie MOBILE_NATIVE, stack FLUTTER.
Ejecutá únicamente flutter test y flutter test integration_test
desde [directorio real]. No ejecutes Vitest ni Playwright.
```

Orden obligatorio:

1. Leer la TR y sus metadatos antes de elegir comandos.
2. Resolver `directorioTrabajo` y `repositorioPropietario`.
3. Informar superficie, directorio, suites incluidas y suites excluidas.
4. Ejecutar `flutter test`.
5. Ejecutar `flutter test integration_test` cuando lo exija la TR o el flujo
   sea crítico.
6. Registrar el resultado exacto de cada comando.

Para `TR-MOB` no ejecutar `npm run test:run`, `npm run test:e2e` ni
`npm run test:all` por la sola existencia de `frontend/`. Usar
`52-flutter-testing-rules.mdc`, `testing-flutter.md` y la matriz de
verificación mobile.

### 9. F1 — Verificación de evidencia

Usar `/agent-verification-guide` con la TR completa:

```text
Verificá la implementación de la TR [ruta completa]
como TR-MOB/MOBILE_NATIVE/FLUTTER.
La evidencia esperada es flutter test,
integration_test y la matriz de verificación mobile.
```

La evidencia Flutter no se reemplaza por Playwright. F1 debe comprobar código,
TR, criterios de aceptación, logs/comandos de Flutter y matriz mobile.

### 10. F — Verificación documental

Usar `openspec-05-verificar-implementacion.md` después de E y F1:

```text
Verificá la implementación contra la TR [ruta completa].
Tratala como TR-MOB, superficie MOBILE_NATIVE y stack FLUTTER.
No exijas Playwright; verificá flutter test,
integration_test y la matriz mobile.
```

### 11. Regla de decisión rápida

Antes de ejecutar cualquier test:

```text
si tipoTr == TR-MOB
  usar flutter_test / integration_test
  excluir Vitest / Playwright
si tipoTr == TR-FE-WEB o superficie == WEB/CAPACITOR
  usar Vitest / Playwright según la TR
si tipoTr == MIXTA
  separar comandos por superficie y repositorio
si faltan metadatos o directorio
  detenerse y pedir/corregir la TR
```
