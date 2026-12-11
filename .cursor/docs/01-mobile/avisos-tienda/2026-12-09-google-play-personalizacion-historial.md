# Aviso Google — Personalización e Historial de Play (2026-12-09)

Correo de Google (`google-noreply@google.com`) a `paq@paqsystems.com.ar`, recibido el 9 de diciembre de 2026. Copia impresa: [Correo de PaqSystems - Actualizaciones sobre cómo funciona la configuración de privacidad en Google Play.pdf](./Correo%20de%20PaqSystems%20-%20Actualizaciones%20sobre%20c%C3%B3mo%20funciona%20la%20configuraci%C3%B3n%20de%20privacidad%20en%20Google%20Play.pdf).

Vigencia anunciada: **15 de diciembre de 2026**. A partir de esa fecha Google envía el mismo aviso a los usuarios finales.

## Qué cambia en la Cuenta de Google

Personalización de Play e Historial de Play dejan de depender del parámetro **Actividad web y en aplicaciones (WAA)**. Pasan a administrarse en el propio servicio, en **Personalización en Play**.

| Situación | Efecto anunciado |
|-----------|------------------|
| Cuenta existente con WAA activa en la transición | Personalización de Play e Historial de Play quedan activos |
| Cuenta existente con WAA inactiva | Ambos quedan inactivos |
| Uso de apps dentro del Historial de Play | Solo si, en la transición, WAA y todos los parámetros complementarios de actividad estaban activados |
| Cuenta nueva | Personalización e Historial desactivados por defecto |
| Cuenta de Google Workspace designada como menor de 18 años | Controles desactivados; el usuario no puede activarlos |
| Después de la transición | Play y WAA quedan independientes: un cambio en uno no altera el otro |

El usuario puede elegir cuánto tiempo se conserva el Historial de Play y borrarlo a mano o en forma automática. Quien tiene Google Play desactivado conserva el acceso limitado que Google ya documenta para ese caso.

## Qué no cambia en PaqSuite

Google indica que **no hay acción de administrador**, que **no hay controles nuevos en la Consola del administrador** y que **no hay parámetros nuevos** que la organización deba configurar.

Este aviso no modifica:

- el contrato de programación mobile (Capacitor, login con tenant, config de URL, kardex, exclusiones, push);
- el manifiesto, los permisos ni la ficha de la app en Play Console (Data safety, política de privacidad, target API);
- el código de los hosts ni del Framework.

Si soporte o un usuario recibe el correo de Google sobre esta transición, la respuesta es que se trata de un ajuste de la **Cuenta de Google en Play**, no de un cambio de la app PaqSuite.

## Cuando se pidan las publicaciones en tienda

Pendiente de operación: cuando estén abonadas la cuenta de **Google Play Console** y el **Apple Developer Program**, hay que armar las publicaciones de Google Play y de App Store. Antes de redactar fichas, Data safety o la etiqueta de privacidad de Apple, releer este aviso.

En esa tarea:

- Tratar este correo como contexto de la **Cuenta de Google del usuario**, no como un requisito de la ficha ni como un control de Play Console.
- No inventar en la app un interruptor de Personalización de Play o de Historial de Play.
- No copiar este texto a la política de privacidad de PaqSuite ni a la etiqueta de privacidad de Apple. App Store tiene su propia declaración (datos que la app recoge); este aviso no la sustituye ni la amplía.
- Si para esa fecha los usuarios ya recibieron el mail de Google (a partir del 15/12/2026), la respuesta de soporte sigue siendo la de la sección anterior.
- La ficha de cada tienda sí debe incluir lo que la app hace de verdad: permisos del manifiesto, política de privacidad pública, Data safety en Play y Privacy Nutrition Labels en App Store.
