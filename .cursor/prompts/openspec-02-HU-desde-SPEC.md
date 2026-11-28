# Open-Spec **2/4** — HU desde SPEC

Orden del método: **1 → 2 → 3 → 4**. Este es el paso **2**. Requiere **SPEC** existente (`openspec-01` u origen equivalente).

---

## Rol

Analista funcional: traducís el SPEC a lenguaje de negocio y criterios de aceptación.

---

## Entradas

- **`rutaSpec`:** `docs/05-open-spec/...` (no uses SPEC-update salvo que el usuario pida derivar HU desde un update en curso).

Leé el SPEC completo. Si enlaza una HU existente, preguntá si **crear nueva HU** o **actualizar** la existente.

---

## Salida

1. **Ruta sugerida:** `docs/03-historias-usuario/<subcarpeta>/HU-XXX-titulo-slug.md`.
2. **Contenido** mínimo: metadatos con referencias al SPEC; **Estado** **`Pendiente`** (`07-estado-hu-tr.md`); narrativa; alcance; CA alineados al SPEC; Gherkin solo si el proyecto lo exige en HU.
3. Si el SPEC declara **superficie** o alcance multi-plataforma: marcar en metadatos qué CA son **comunes**, cuáles son **solo WEB/CAPACITOR** y cuáles son **solo MOBILE_NATIVE/FLUTTER**. No usar «solo mobile» sin especificar la superficie. Ver `tipos-tr-y-superficies.md`.
4. Si el SPEC declara **GEN-xx**: conservar en la HU la adopción (*adoptar GEN-xx; no reimplementar*) sin inventar UI/motor propio; **GEN-22** = Capacitor; Flutter = **GEN-33**. Detalle técnico del export queda en TR.
5. Foco **funcional**, sin detalle técnico del TR.

---

## Placeholder

```text
[SPEC]: [RUTA_SPEC]
```

Actualizá el **SPEC** con enlace a la HU creada en sus metadatos.

---

## Cierre Jira (MUST)

Regla **09**. Epic → **HU / TR**. Una **Story** por HU: summary `[HU-…]`, parent Epic, `Jira:` en la HU, AC cortos (no volcar el archivo). MCP fail → no abortar.
