# Scaffold mobile nativo Flutter — ejecución

## Fuente normativa (obligatoria)

1. **[`.cursor/docs/00-inicio-arquitectura-mobile-nativo.md`](../docs/00-inicio-arquitectura-mobile-nativo.md)**
2. **[`.cursor/docs/01-mobile/native/README.md`](../docs/01-mobile/native/README.md)**
3. Overlay **MONO** o **MULTI** según corresponda (`docs/00-Contexto/mobile-native/` en el paquete correcto)
4. Si el repo también tiene web: [`00-inicio-arquitectura.md`](../docs/00-inicio-arquitectura.md) — **sin** reinterpretar mobile como Capacitor
5. Enrutado desde humano/agente: **PARTE U** en `01-prompts-programados-dispatcher.md`. Perfil `fullstack-web-flutter`: ejecutar **antes** (o en fase 1) `scaffold-fullstack-inicio-proyecto.md` con backend propio.

## Invocación obligatoria

El primer mensaje debe incluir:

| Dato | Ejemplo |
|------|---------|
| Producto / repo | InventarioMobile |
| Perfil | `mobile-flutter` |
| Modalidad | MONO |
| Backend | EXTERNO (API Tango) |
| OpenAPI / proveedor | ruta o URL |
| Carpetas | solo `mobile/` |

Si falta **MONO/MULTI** o **perfil**, el asistente **no** scaffoldea: pedir datos al usuario.

## Alcance del scaffold documental (etapa contenido)

Hasta aprobación e implementación de SPEC Framework 33:

- Crear estructura `mobile/` sugerida en `arquitectura-flutter.md`
- `pubspec.yaml`, análisis, README del módulo
- Capa `core/api` con envelope GEN-20 y headers según MONO/MULTI
- Pantalla config + health
- Login según overlay tenancy
- Placeholder menú + un feature kardex de ejemplo
- `test/` + un `integration_test` mínimo
- **No** crear `backend/` ni `frontend/` si perfil = `mobile-flutter` y backend es externo

## Identidad visual e icono de la aplicación

Todo scaffold `mobile-flutter` debe instalar el logo de la aplicación,
corporativo y común a todos los hosts, desde el repositorio BASE:

1. Copiar:

```text
<BASE_ROOT>/.cursor/assets/mobile/app_icon.png
```

a:

```text
<host>/Mobile/assets/icon/app_icon.png
```

El archivo base es el **logo de la aplicación**: un PNG cuadrado de
1024 × 1024 px, sin texto de marca, preparado para launcher Android/iOS. No
reemplazarlo por el icono por defecto de Flutter ni por un logotipo con texto
pequeño.

`<BASE_ROOT>` es la raíz local de `PaqSuite-IA-BASE`; resolverla antes de
copiar. El recurso no pertenece a un producto concreto y no debe quedar
almacenado únicamente dentro de un host.

2. Agregar en `Mobile/pubspec.yaml`:

```yaml
dev_dependencies:
  flutter_launcher_icons: ^0.14.4

flutter_launcher_icons:
  android: launcher_icon
  ios: true
  image_path: assets/icon/app_icon.png
  min_sdk_android: 21
  remove_alpha_ios: true
```

Si `dev_dependencies` ya existe, incorporar solo la dependencia sin duplicar
la sección.

3. Generar los recursos nativos después de `flutter pub get`:

```powershell
cd Mobile
dart run flutter_launcher_icons
```

4. Confirmar antes del cierre que fueron reemplazados los recursos de
`android/app/src/main/res/mipmap-*` y de
`ios/Runner/Assets.xcassets/AppIcon.appiconset/`, y que el APK/IPA no conserva
el icono de Flutter.

El scaffold debe dejar documentados el origen del archivo, la ruta copiada y
el comando de regeneración. Si el host tiene branding propio aprobado, ese
archivo puede reemplazar al base, pero debe conservar las mismas dimensiones,
la ruta `Mobile/assets/icon/app_icon.png` y la configuración para que el
proceso SDD no cambie. Si el host existente usa `mobile/` por compatibilidad
histórica, conservar esa carpeta y aplicar el destino equivalente
`mobile/assets/icon/app_icon.png`.

## Compatibilidad con generador futuro

Perfiles previstos en `@paqsuite/create-app`:

`web-fullstack` | `web-capacitor` | `mobile-flutter` | `fullstack-web-flutter`

La opción histórica «Mobile (Capacitor)» **no cambia de significado**.

## Checklist de cierre

- [ ] Reglas Flutter y testing referenciadas en `.cursor/rules` del producto (symlink BASE)
- [ ] `docs/06-operacion/` con URL API y smoke mobile
- [ ] Sin dependencia a `@paqsuite/react-core`
- [ ] SPEC/HU/TR con metadatos `superficie` y `TR-MOB` si hay trabajo formal