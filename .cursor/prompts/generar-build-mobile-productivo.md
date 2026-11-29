# Generar builds productivos para Android e iOS

## Objetivo

Generar los artefactos **release firmados** de una aplicación mobile para
instalación o distribución productiva:

- Android: `.apk` release firmado. Si el canal es Google Play, generar también
  `.aab` cuando la TR o el usuario lo solicite.
- iOS: `.ipa` release firmado.

Este prompt **no** ejecuta emuladores, simuladores, `flutter run`,
`npx cap open` ni publica automáticamente en Google Play, TestFlight o App
Store.

## Invocación

```text
Generá los builds productivos Android e iOS del proyecto [RUTA_PROYECTO].
Perfil: [mobile-flutter | web-capacitor | fullstack-web-flutter].
Usá y actualizá `VERSION-MOBILE` en la raíz del host.
Generá APK Android y IPA iOS.
Al finalizar informá la carpeta y el nombre exacto de cada artefacto.
```

Si falta la ruta, el perfil o el objetivo de distribución, solicitar esos
datos antes de ejecutar.

## Reglas obligatorias

1. Confirmar que el objetivo es **release/productivo**, no debug, desarrollo,
   emulador ni simulador.
2. Leer el perfil, `pubspec.yaml` o `package.json`, configuración nativa,
   documentación de firma y la TR relacionada si existe.
3. No imprimir ni guardar en Git contraseñas, tokens, certificados privados,
   keystores ni archivos de provisioning.
4. No crear credenciales de firma nuevas sin autorización explícita.
5. No publicar en tiendas ni crear releases remotos salvo pedido explícito.
6. No ejecutar `flutter run`, `npm run dev`, `npx cap open android`,
   `npx cap open ios`, Android Studio Run ni Xcode Run.
7. Antes de informar éxito, comprobar que cada archivo existe, es release,
   corresponde a la versión solicitada y está firmado cuando la plataforma lo
   exige.
8. Buscar los artefactos realmente generados y no asumir únicamente la ruta
   típica. Informar siempre:
   - plataforma;
   - tipo de artefacto;
   - ruta absoluta de carpeta;
   - nombre exacto;
   - tamaño;
   - versión/build;
   - estado de firma;
   - hash SHA-256 si está disponible.
9. Resolver la versión y los números de build desde `VERSION-MOBILE`, ubicado
   en la raíz de `[RUTA_PROYECTO]`. Nunca usar el archivo de BASE, Framework u
   otro host.
10. `VERSION-MOBILE` debe tener como mínimo este formato:

```text
version=1.0.0
androidBuildNumber=1
iosBuildNumber=1
```

11. Leer y validar el archivo antes de construir. Si no existe, está mal
    formado o alguno de sus valores no es válido, detenerse e informar el
    bloqueo; no inventar valores durante el build.
12. Android usa `version` como `versionName` y `androidBuildNumber` como
    `versionCode`. iOS usa `version` como `MARKETING_VERSION` e
    `iosBuildNumber` como `CURRENT_PROJECT_VERSION`.
13. Incrementar de forma independiente el número de build de cada plataforma
    que se genere. No reutilizar un número ya consumido.
14. Persistir el nuevo número en `VERSION-MOBILE` únicamente después de
    verificar que la plataforma correspondiente fue generada correctamente.
    Si Android falla, no actualizar `androidBuildNumber`; lo mismo aplica a
    iOS.
15. No ejecutar dos builds productivos concurrentes del mismo host con el
    mismo `VERSION-MOBILE`. Ante riesgo de concurrencia, detenerse e informar.

## Prerrequisitos

### Android

- SDK Android y Java/Gradle compatibles;
- configuración release;
- keystore y alias disponibles por variables o configuración segura;
- contraseña del keystore y de la clave disponibles sin escribirlas en el
  repositorio;
- `versionName` y `versionCode` / build number definidos.

Si falta la firma release, detenerse e informar qué dato o secreto falta. No
entregar un `.apk` debug como si fuera productivo.

### iOS

- macOS;
- Xcode y CocoaPods si corresponden;
- Apple Developer válido;
- certificado de distribución;
- provisioning profile o configuración automática de firma;
- bundle identifier correcto;
- versión y build number definidos.

Un Windows local no puede producir normalmente el `.ipa` firmado. Si el
entorno actual es Windows, generar Android si sus prerrequisitos están
disponibles y dejar iOS pendiente para un runner macOS o CI macOS. No simular
que el `.ipa` fue generado.

## Flujo Flutter nativo

Aplicar cuando el perfil sea `mobile-flutter` o el código esté en `mobile/`.

1. Resolver el `directorioTrabajo` real.
2. Ejecutar dependencias y validaciones:

```powershell
cd [directorioTrabajo]
flutter pub get
flutter analyze
```

3. Resolver `version` y `androidBuildNumber` desde `VERSION-MOBILE`.
4. Generar Android:

```powershell
flutter build apk --release
```

Si el canal requiere Google Play y fue solicitado:

```powershell
flutter build appbundle --release
```

5. En macOS con firma iOS configurada, resolver `version` e
   `iosBuildNumber` desde `VERSION-MOBILE` y generar:

```bash
flutter build ipa --release
```

6. Localizar y verificar los artefactos dentro del directorio del proyecto.
   Rutas habituales, sujetas a comprobación:

```text
build/app/outputs/flutter-apk/app-release.apk
build/app/outputs/bundle/release/app-release.aab
build/ios/ipa/*.ipa
```

## Flujo Capacitor

Aplicar cuando el perfil sea `web-capacitor` o la aplicación use
`frontend/android/` y `frontend/ios/`.

1. Resolver `frontend/` y verificar Node, npm, Android SDK y configuración de
   firma.
2. Resolver `version` y los números de build aplicables desde
   `VERSION-MOBILE` antes de sincronizar las plataformas.
3. Generar el frontend productivo según el script del proyecto:

```powershell
cd frontend
npm run build:mobile
npx cap sync android
npx cap sync ios
```

4. Generar Android release desde `frontend/android/`, usando `version` y
   `androidBuildNumber`:

```powershell
cd android
.\gradlew assembleRelease
```

Si el canal Google Play requiere AAB y fue solicitado:

```powershell
.\gradlew bundleRelease
```

5. Para iOS, continuar únicamente en macOS/Xcode o CI macOS con firma
   configurada. Archivar y exportar la aplicación como distribución, no como
   desarrollo. Usar `version` e `iosBuildNumber` de `VERSION-MOBILE`; el
   resultado esperado es un `.ipa`.
6. Localizar y verificar los artefactos. Rutas habituales, sujetas a
   comprobación:

```text
frontend/android/app/build/outputs/apk/release/app-release.apk
frontend/android/app/build/outputs/bundle/release/app-release.aab
frontend/ios/**/build/**/*.ipa
```

## Cierre obligatorio

Responder con este formato:

```text
Build productivo finalizado

Proyecto: [ruta]
Perfil: [perfil]
Versión/build: [versión] / [build]

Android
- Artefacto: APK release firmado
- Carpeta: [ruta absoluta]
- Nombre: [nombre exacto]
- Tamaño: [tamaño]
- SHA-256: [hash o N/A]

iOS
- Artefacto: IPA release firmado
- Carpeta: [ruta absoluta]
- Nombre: [nombre exacto]
- Tamaño: [tamaño]
- SHA-256: [hash o N/A]

Publicación en tiendas: no realizada por este prompt.
VERSION-MOBILE: [ruta absoluta]
Valores utilizados: version=[versión], androidBuildNumber=[número o N/A],
iosBuildNumber=[número o N/A]
Pendientes/bloqueos: [detalle o "ninguno"]
```

Si una plataforma no pudo generarse, no usar “finalizado” sin aclaración:
indicar `Android generado / iOS pendiente` o `iOS generado / Android
pendiente`, con la causa concreta y el próximo paso.
