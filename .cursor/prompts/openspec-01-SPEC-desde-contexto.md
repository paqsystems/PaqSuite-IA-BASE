# Open-Spec **1/5** — SPEC desde contexto

En el método **Open-Spec completo** los prompts se ejecutan en este orden:

0. **`openspec-00-A0-backlog-jira.md`** — Epic en Backlog (si aún no hay `Jira:`); **A0 embebido** si se pidió este paso sin A0
1. **`openspec-01-SPEC-desde-contexto.md`** (este archivo) — definir alcance en SPEC  
2. **`openspec-02-HU-desde-SPEC.md`** — HU solo desde SPEC  
3. **`openspec-03-TR-desde-SPEC-y-HU.md`** — TR solo desde SPEC + HU  
4. **`openspec-04-Ejecucion-de-una-TR.md`** — implementar la TR
5. **`openspec-05-verificar-implementacion.md`** — comprobar código vs documentos (tras implementar; ver **Parte F** del dispatcher)

No generés HU ni TR con alcance nuevo **antes** de tener el SPEC que las respalde.

---

## Rol

Sos analista de alcance: consolidás requisitos en un **SPEC** bajo `docs/05-open-spec/`.

---

## Forma corta (solo nombres de carpeta)

En repos que siguen esta convención (ver **PARTE A** del dispatcher), si el usuario escribe:

```text
Creá el SPEC <subcarpeta> según <carpeta>
```

interpretá:

- **Destino:** `docs/05-open-spec/<subcarpeta>/` (archivo `SPEC-…` según convención del proyecto).
- **Fuente:** `docs/02-producto/<carpeta>/` — leer **toda** la documentación en esa carpeta.

Ejemplo: `Creá el SPEC 001-Seguridad según login-mfa` → fuente `docs/02-producto/login-mfa/`, destino `docs/05-open-spec/001-Seguridad/`.

Si el usuario pasa **rutas completas** u otra fuente (ticket, HU), ignorá esta heurística y usá lo indicado.

---

## Entradas (el usuario indica fuente)

Podés partir de:

- **Carpeta producto:** `docs/02-producto/<nombre>/` (leer **toda** la documentación), incluyendo cuando llega vía **forma corta** anterior.
- **Ticket / notas** en el mensaje.
- **HU ya existente** (solo para **documentar a posteriori** el SPEC que falta; el SPEC debe **cubrir** esa HU sin inventar alcance no acordado).

---

## Comportamiento

1. Leer **`.cursor/rules/base/00-arquitectura/08-open-spec-gobernanza.md`** y la plantilla **`docs/05-open-spec/_template-spec.md`** si existe.
2. Si el alcance toca UI o capacidad transversal (login, shell, grilla, pivot, Excel, dashboard, emisión, chat, etc.): leer **`.cursor/rules/base/00-arquitectura/19-framework-gen-capacidades-adopcion.mdc`**, nombrar **GEN-xx** + export, plantilla *adoptar GEN-xx; …; no reimplementar*; **prohibido** copiar carpetas GEN del Framework. Checklist = índice de esa regla; detalle en `PaqSuite-IA-FRAMEWORK`.
3. Crear o actualizar **`docs/05-open-spec/<subcarpeta>/SPEC-XXX-slug.md`** (subcarpeta alineada a épica/HU del proyecto).
4. Metadatos: **`Estado: Pendiente`** hasta cerrar alcance; completar criterios verificables, fuera de alcance, riesgos.
5. Metadatos de **plataforma** (cuando aplique): `superficie`, `stackCliente`, `modalidad` (MONO/MULTI), `backend` (PROPIO/API_COMPARTIDA/EXTERNO), `repositorioPropietario`. Referencia: [`tipos-tr-y-superficies.md`](../docs/98-metodologia/tipos-tr-y-superficies.md).
6. Mobile debe clasificarse antes de redactar el alcance:
   - **SPEC-001-22 / GEN-22** = Capacitor (`CAPACITOR`, normalmente en `frontend/`).
   - **Flutter / GEN-33** = mobile nativo (`MOBILE_NATIVE`, `FLUTTER`, normalmente en `mobile/`).
   No usar «mobile» como clasificación suficiente. HU mixta web+Flutter:
   dominio común + anexo [`anexo-spec-mobile.md`](../docs/01-mobile/native/templates/anexo-spec-mobile.md)
   si la presentación diverge.
7. Si el alcance es Flutter, completar `superficie: MOBILE_NATIVE`,
   `stackCliente: FLUTTER`, backend (`PROPIO`/`API_COMPARTIDA`/`EXTERNO`) y
   `repositorioPropietario`. Si el código no vive en `mobile/`, declarar
   también `directorioTrabajo`.
8. Enlazar HU/TR en metadatos **cuando** ya existan; si no, dejar campos preparados.
9. Si la fuente es insuficiente, listar **preguntas abiertas** en el SPEC antes de cerrar.

---

## Placeholder

```text
Forma corta: Creá el SPEC [subcarpeta] según [carpeta en 02-producto]

O explícito:
[Fuentes]: [ruta completa docs/02-producto/... / HU / texto]
[Subcarpeta destino]: [ej. 001-Seguridad → docs/05-open-spec/001-Seguridad/]
```

Tras este paso sigue **`openspec-02-HU-desde-SPEC.md`** con la ruta del SPEC creado.

---

## Cierre Jira (MUST)

Regla **09**. Si no hay `Jira:` en el origen: **A0 embebido** (Epic Backlog + clave en el md + comentario). Luego transicionar Epic a **SPEC**, summary `[SPEC-…]`, ledger, labels `SDD` / `GEN-xx`. MCP fail → no abortar.
