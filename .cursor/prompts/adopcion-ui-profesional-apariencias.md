# Adopción UI profesional — apariencias y login (Partes de Atención)

Prompt de ejecución para un chat en el repo **PaqSuite-IA-Partes-Atencion**. El objetivo es que el login y el resto de la app tomen el diseño nuevo de apariencias que ya vive en el SDK. No reimplementar ese diseño en el host.

## Diagnóstico (estado al redactar este prompt)

El login se ve desvirtuado porque `@paqsuite/react-core` ya renderiza el markup nuevo (`.ps-login`) y este host sigue con el cableado viejo.

| Hecho | Dónde |
|---|---|
| Pin atrasado | `frontend/package.json` → `@paqsuite/react-core` **2.4.30-beta.21** |
| Oleada de referencia | Framework `VERSION` declara **2.4.30-beta.23**. PedidosWeb (piloto) pinnea **2.4.30-beta.22** |
| Falta la hoja del diseño nuevo | `frontend/src/main.tsx` importa `auth.css` y `shell.css`. No importa `paq.css` |
| Apariencia por un camino paralelo | `frontend/src/theme/devExtremeThemeSwitcher.ts` llama `themes.current` / `themes.init`, inyecta `<link rel="dx-theme">` y setea `data-theme`. No llama `applyPsAppearance` |
| El login nuevo no se pinta sin ejes | Los colores, fuentes y densidad de `.ps-login` salen de `--ps-*`, que solo existen con `paq.css` cargado y con `data-ps-theme` + `data-ps-density` en `<html>` |

`applyPsAppearance` (SDK) hace las tres cosas: setea esos atributos, carga el tema DevExtreme y aplica tokens `--pq-*` / `--ps-*`.

## Fuente normativa (leer antes de editar)

SoT en **PaqSuite-IA-FRAMEWORK** (repo hermano, no copiar archivos):

- `docs/02-producto/ui-professional/00-normas-confeccion-ui-profesional.md` §3.3, §3.4, §4.2, §6 (login), §11
- `docs/05-open-spec/updates/001-Generalidades/SPEC-001-ui-profesional-paqsuite.md`
- `docs/06-operacion/adopcion-ui-profesional.md`
- Layout real: `packages/js/react-core/src/ui/auth/AuthLoginLayout.tsx`
- Orquestador: `packages/js/react-core/src/ui/professional/applyPsAppearance.ts`

Referencia de host que ya lo cableó: **PaqSuite-IA-PedidosWeb**

- `frontend/src/main.tsx` (orden de CSS)
- `frontend/src/features/theme/applyPedidosWebAppearance.ts`
- `frontend/src/features/auth/LoginPage.tsx` (props del hero)

Reglas del host que siguen vigentes: GEN-19 (puente `?cliente=` antes del Router), regla **45** (Cloudsmith, sin `path`/`file:`), regla **42** (i18n de menú), mobile (tenant primero en login nativo; el engranaje no pide tenant).

## Rol

Actuás como desarrollador frontend del host Partes de Atención. Adoptás exports del SDK. No copiás CSS ni componentes GEN al repo.

## Objetivo

Dejar el login, el shell y el cambio de apariencia de empresa pintados por el diseño UI profesional, sin cambiar contratos de API, SP ni la lógica de captura diaria.

## 1. Pin del SDK

1. Subir `@paqsuite/react-core` en `frontend/package.json` a la oleada publicada que exporte `paq.css` y `applyPsAppearance`.
2. Al redactar este prompt, el árbol del Framework declara **2.4.30-beta.23** y PedidosWeb valida **2.4.30-beta.22**. Partes está en **2.4.30-beta.21**.
3. Si **2.4.30-beta.23** todavía no está en Cloudsmith, usar la versión publicada más alta que exporte esos dos símbolos. Comprobar el export en el paquete instalado (`node_modules/@paqsuite/react-core`), no asumir el número.
4. Regenerar `frontend/package-lock.json` con `CLOUDSMITH_READ_TOKEN` definido en el entorno. No imprimir el token. No usar `path` ni `file:` al monorepo Framework.
5. No commitear `auth.json` ni el valor del token.

## 2. Orden de CSS

En `frontend/src/main.tsx`, los imports del SDK quedan en este orden, antes del CSS propio:

```ts
import '@paqsuite/react-core/paq.css';
import '@paqsuite/react-core/auth.css';
import '@paqsuite/react-core/shell.css';
```

`paq.css` va primero. `auth.css` se mantiene: recuperación, reset y cambio de clave siguen en `AuthCardLayout` (clases `pqAuth*`). El login ya no usa esas clases.

## 3. Una sola función de apariencia

Reemplazar el cuerpo de `frontend/src/theme/devExtremeThemeSwitcher.ts` por un wrapper del host que delegue en el SDK. Nombre en camelCase:

```ts
import { applyPsAppearance, normalizeThemeFromApi } from '@paqsuite/react-core';

export async function applyPartesAppearance(
  themeKey: string | null | undefined,
): Promise<void> {
  const paqsuiteTheme = normalizeThemeFromApi(themeKey);
  await applyPsAppearance(paqsuiteTheme);
}
```

Esa función es el único camino de apariencia. Tiene que usarse en:

| Lugar | Archivo | Cuándo |
|---|---|---|
| Bootstrap previo al paint | `frontend/src/main.tsx` (`bootstrapDevExtremeThemeBeforeMount`) | Tema default de empresa, para que el login ya nazca tematizado |
| Provider | `frontend/src/app/providers/ThemeProvider.tsx` | Tema de sesión y fallback |
| Post-login | `frontend/src/features/auth/authBootstrap.ts` | Tras armar la sesión |
| Cambio de empresa | `frontend/src/features/auth/ShellPage.tsx` | Tema comprometido de la empresa activa |
| ABM empresas | `frontend/src/features/admin/security/EmpresasAdminPage.tsx` | `onPreviewTheme`, `onRestoreCommittedTheme` y guardado |

En el ABM, preview y restore llaman `applyPartesAppearance` **sin reload**. Cancelar restaura la apariencia anterior con el popup abierto.

Sacar del host, en el mismo cambio:

- `themes.current` y `themes.init` de `devextreme/ui/themes`
- la inyección de `<link rel="dx-theme">` y `frontend/src/theme/empresaThemeCssUrls.ts` como camino de runtime (el CSS stock lo carga `applyDxTheme` dentro de `applyPsAppearance`)
- la escritura manual de `data-theme` y la clase `pq-theme-dark` hecha a mano
- `applyShellTokens` / `clearShellTokens` llamados desde el host (los aplica el SDK)

Actualizar los tests que hoy afirman el switcher viejo:

- `frontend/src/theme/devExtremeThemeSwitcher.test.ts`
- `frontend/src/features/admin/security/gen06HostWiring.test.ts` (hoy espera el string `applyDevExtremeTheme`)

Si algún consumidor externo sigue importando `applyDevExtremeTheme`, dejar un alias delgado que llame a `applyPartesAppearance` y migrar los call sites del repo a la función nueva. No conservar dos implementaciones.

## 4. Login: props del layout nuevo

`AuthLoginLayout` ya arma el split `.ps-login`. El host solo entrega textos. El logo PaqSystems® lo pone el SDK dentro de la caja clara (`ps-login-logo`). No pasar un logo propio. `companyLogoUrl` del hero no se dibuja en esa caja: no usarlo para “corregir” el login.

`resolveAuthHeroFromProductI18n` (usado por `frontend/src/features/auth/appProductBranding.ts`) completa `productTitle` y `productTagline`. **No** completa `headline`. Sin `headline`, el `h1` del panel izquierdo repite el título de la ceja y el login se ve mal aunque el CSS esté bien.

Agregar la clave `product.headline` en los **5** locales de `frontend/src/features/auth/productI18n.ts` y pasarla en el `hero` del login.

En `frontend/src/features/auth/LoginPage.tsx` el layout queda así:

| Prop | Rol visual | Origen |
|---|---|---|
| `hero.productTitle` | Ceja (mayúsculas, color de acento) | `product.title` (ya existe: «Partes de Atención») |
| `hero.headline` | Título grande del panel izquierdo, con filete | `product.headline` (crear en 5 locales) |
| `hero.productTagline` | Párrafo bajo el título | `product.tagline` (ya existe) |
| `cardTitle` | `h2` de la caja | `t('login.welcome')` |
| `badge` | Pie del panel izquierdo | Texto fijo `PaqSystems® · Primero el problema. Después la herramienta.` |

Textos de `product.headline` (podés afinar la redacción, tienen que existir en los cinco idiomas y no repetir el título):

| Locale | `product.headline` |
|---|---|
| es | El parte se carga una vez y sigue su recorrido. |
| en | A work entry is captured once and continues on its way. |
| pt | O parte é lançado uma vez e segue o seu percurso. |
| fr | L'intervention est saisie une fois et poursuit son parcours. |
| it | L'intervento si carica una volta e prosegue il suo percorso. |

Quitar el `style={{ display: 'flex', alignItems: 'center', gap: 8 }}` del `toolbar`. El SDK posiciona `.ps-login-toolbar`. Idioma (`LanguageSelector`) y `PartesMobileConfigHost` siguen como hijos de `toolbar`.

Mobile: el campo tenant sigue primero en el formulario nativo. El engranaje no pide el tenant; solo override de URL y prueba de health.

`cardHint` puede quedarse si la clave `login.hint` aporta una ayuda breve bajo el título de la caja. No duplicar ahí la bajada del panel izquierdo.

## 5. CSS del host que pisa el diseño

En `frontend/src/index.css`, sacar de `:root`:

- `font-family: 'Segoe UI', ...` (las fuentes son `--ps-font-body` y `--ps-font-display`, self-hosted por el SDK; prohibido Google Fonts)
- los hex de `color` y `background` (`#1a2332`, `#f8fafc` y equivalentes en ese bloque)

Esas superficies las define `paq.css` (`--ps-page-bg`, `--ps-sidebar-bg`, `--ps-text`).

No agregar en el host CSS de `.ps-login`, `.ps-login-box`, `.ps-login-side`, `.ps-login-logo` ni órbitas. No reintroducir el layout viejo (`.pqAuthLoginPage`, `.loginPage`, gradientes `--paq-auth-*`) sobre la pantalla de ingreso.

Los hex que queden en `.error`, `.success` y bloques de dominio (`partes-paquete-horas-duration-credit`, tareas programadas) no son el objetivo de este prompt. No los reescribas “de paso” salvo que estén dentro de `:root` o de una regla que alcance al login.

## 6. Fuera de alcance

No cambiar en este prompt:

- Contratos de login, envelope, headers `X-Paq-Cliente` / `X-Company-Id`, ni el puente `bootstrapPlatformCliente` / `?cliente=` antes del Router.
- `ForgotPasswordPage`, `ResetPasswordPage` y `ChangePasswordPage`: siguen en `AuthCardLayout`.
- Ítem «Apariencia» en el menú del avatar. La apariencia es solo de empresa (ABM empresas).
- Un selector propio de 24 temas. Si el pin exporta `PsAppearancePicker`, reemplazar el SelectBox de temas de empresas por ese componente. Si no lo exporta, dejar el combo actual y no inventar tarjetas en el host.
- Lógica, APIs y SP de carga diaria / captura inteligente.
- Copiar `paqsuite-tokens.css`, `paqsuite-framework.css`, `AuthLoginLayout` o `shell.css` al repo.

## 7. Verificación

Correr los tests de frontend que toquen tema, login y wiring GEN-06 (`devExtremeThemeSwitcher`, `LoginPage`, `gen06HostWiring`).

Smoke manual, con el tema default y con una paleta oscura (`paqsuite.dark.*` o `paqsuite.orange.*`):

1. Login: panel izquierdo con color de la paleta, ceja, titular y bajada distintos entre sí; caja clara a la derecha con logo PaqSystems®, campos DevExtreme y el idioma alineado al título.
2. Cambiar idioma: ceja, titular y bajada cambian. El logo no.
3. Entrar al shell: la misma paleta en menú y fondo, sin recarga.
4. ABM empresas: vista previa en vivo; Cancelar vuelve a la apariencia anterior sin cerrar el popup.
5. Consola sin 404 de `paq.css` ni de fuentes.

## Restricciones

- No hacer commit ni push salvo pedido explícito en el chat.
- No crear rama Git nueva salvo pedido explícito.
- Variables, funciones y props nuevas en **camelCase**.
- No ejecutar bootstrap destructivo ni `DROP` sobre la base del `.env`.
- Si falta `CLOUDSMITH_READ_TOKEN`, detener el bump del lock, decirlo y no inventar token ni caer a Satis/Verdaccio.

## Formato de la respuesta al cerrar

1. Pin efectivo instalado y confirmación de que el paquete exporta `paq.css` y `applyPsAppearance`.
2. Archivos tocados.
3. Call sites que quedaron en `applyPartesAppearance` y los que se eliminaron (`themes.current`, links `/dx-themes`).
4. Claves i18n agregadas (`product.headline` en 5 locales).
5. Resultado de tests y qué smoke manual falta si no hay navegador.
