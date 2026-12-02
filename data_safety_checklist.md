# Data Safety — Google Play Console · Block Climb

> Preparado el **2 de diciembre de 2026** a partir de la documentación oficial de Google:
> - [Provide information for Google Play's Data safety section](https://support.google.com/googleplay/android-developer/answer/10787469)
> - [User Data policy](https://support.google.com/googleplay/android-developer/answer/10144311)
> - [Prepare your app for review (App content)](https://support.google.com/googleplay/android-developer/answer/9859455)
> - [UMP SDK (developers.google.com)](https://developers.google.com/admob/android/privacy) · [AdMob Privacy & messaging](https://support.google.com/admob/answer/10107561)
>
> Basado en los hechos reales del proyecto (auditoría del 1/12/2026): sin analítica, sin cuentas, sin servidores, sin mediación de anuncios; única red = SDK de AdMob en la versión gratis (`permissions/internet=true` solo en el preset Gratis).

---

## Dónde está el formulario

**Play Console → tu app → Monitorear y mejorar → Políticas y programas → Contenido de la app (App content)**
→ bloque **«Seguridad de los datos» (Data safety)** → **Iniciar declaración**.

⚠️ **Es por paquetes**: tienes **2 apps = 2 formularios** (`com.rosarioinc.bpplus` y `com.rosarioinc.bpplus.pro`).

---

## APP 1 — Block Climb (GRATIS) · `com.rosarioinc.bpplus`

### Paso A — Recopilación y seguridad (Data collection and security)

| Pregunta | RESPUESTA |
|---|---|
| ¿La app recopila o comparte algún tipo de datos del usuario? | **Sí** |
| ¿Todos los datos recopilados o compartidos están cifrados en tránsito? | **Sí** (el SDK de Google usa TLS/HTTPS) |
| ¿La app ofrece a los usuarios la posibilidad de solicitar la eliminación de sus datos? | **No** |

**¿Por qué «No» en eliminación?** No hay cuentas, ni servidores, ni datos nuestros que borrar: la app no tiene mecanismo de solicitud de borrado. Es la respuesta honesta y **no es una violación de política** (el requisito de eliminación de cuenta solo aplica a apps que crean cuentas). Consecuencia: solo no aparece el badge «Puedes pedir la eliminación de tus datos» en la ficha. *(Alternativa: si prefieres el badge, habría que añadir un mecanismo real de contacto en la app y responder «Sí» — no lo recomiendo mientras no exista.)*

### Paso B — Tipos de datos (casillas a marcar)

Marcar **SOLO** estos 4 (el resto, **No**):

| Marcar | Tipo (ES / EN) | Motivo de la declaración conservadora |
|---|---|---|
| ✅ | **Ubicación aproximada** / Approximate location | Google deriva ubicación de la IP que viaja en cada petición de anuncio; el artículo oficial dice textualmente que la ubicación inferida por IP **debe** declararse |
| ✅ | **Identificadores del dispositivo u otros** / Device or other IDs | El Google Advertising ID viaja al servidor de AdMob en cada petición |
| ✅ | **Interacciones con la app** / App interactions | El SDK transmite eventos de anuncio (impresiones, clics) y señales de uso asociadas |
| ✅ | **Registros de errores** / Crash logs | El SDK de Google Mobile Ads incluye recogida de errores activada por defecto (API `disable_sdk_crash_reporting()` existe para apagarla; no la usamos) |

**NO marcar**: Ubicación precisa, Nombre, Correo, IDs de usuario, Dirección, Teléfono, Información financiera, Salud, Mensajes, Fotos/Videos, Audio, Archivos, Calendario, Contactos, Historial de búsqueda, Apps instaladas, Otros contenidos generados por el usuario, Otras acciones, Historial de navegación, Otros datos de rendimiento.

### Paso C — Uso y manipulación (tabla por tipo)

Responder **una fila por cada uno de los 4 tipos**:

| Tipo de dato | ¿Recopilado, compartido o ambos? | Procesamiento efímero | Requerido u opcional | ¿Por qué se recopila? | ¿Por qué se comparte? |
|---|---|---|---|---|---|
| **Identificadores del dispositivo u otros** | **Recopilado y compartido** | **No** | **Requerido** (el usuario no puede desactivar la recogida, solo restablecer el ID) | ☑ Publicidad o marketing ☑ Prevención de fraude, seguridad y cumplimiento | ☑ Publicidad o marketing ☑ Prevención de fraude, seguridad y cumplimiento |
| **Interacciones con la app** | **Recopilado y compartido** | **No** | **Requerido** | ☑ Publicidad o marketing | ☑ Publicidad o marketing |
| **Ubicación aproximada** | **Recopilado y compartido** | **No** | **Requerido** (la IP viaja siempre) | ☑ Publicidad o marketing | ☑ Publicidad o marketing |
| **Registros de errores** | **Recopilado y compartido** | **No** | **Requerido** (el usuario no puede desactivarlos) | ☑ Analítica | ☑ Analítica |

Notas:
- **Compartido** = se transmite a un tercero (Google LLC) — en los cuatro casos es correcto.
- **No** marcar «efímero»: Google usa estos datos para medición y perfiles publicitarios (el propio artículo dice que construir perfiles publicitarios *no* es procesamiento efímero).
- No marques nunca «Solo recopilado»: sería incoherente con «compartido» y Google lo detecta como discrepancia.

### Paso D — Prácticas de seguridad (Security practices)

| Pregunta | RESPUESTA |
|---|---|
| ¿Datos cifrados en tránsito? | **Sí** |
| ¿Mecanismo de eliminación? | **No** (coherente con el Paso A) |
| Revisión de seguridad independiente (MASA) | **No** (opcional, de pago — no procede) |

### Paso E — Vista previa (lo que verán los usuarios)

Debería salir: lista con *Ubicación aproximada · Identificadores del dispositivo · Interacciones con la app · Registros de errores* + el badge **«Los datos se cifran durante la transmisión»**. Sin badge de eliminación. Revisar y **Enviar**.

---

## APP 2 — Block Climb (DE PAGO) · `com.rosarioinc.bpplus.pro`

| Pregunta | RESPUESTA |
|---|---|
| ¿La app recopila o comparte algún tipo de datos del usuario? | **No** |

Y nada más. El paquete de pago **no tiene permiso `INTERNET`** (audado en `export_presets.cfg`: `permissions/internet=false`), no muestra anuncios, no hay red: **cero recogida**. Aun así el formulario es obligatorio (Google lo exige para todas las apps) y **la política de privacidad sigue siendo obligatoria**.

---

## Política de privacidad — dónde pegar la URL

Archivo: `staging/privacy_policy_20261202/politica_de_privacidad.html`
(rellenar los 3 huecos `[COMPLETAR: …]`: nombre del desarrollador, correo de contacto ×2).

**Requisitos de Google para la URL** (del artículo oficial): http/https con certificado SSL válido, accesible en todo el mundo (sin geofencing ni login), página web normal y no editable (**nada de PDF**), específica de tu app.

**Dónde introducirla (2 sitios + 1 obligación en el código):**

1. **Play Console** → Contenido de la app → **Política de privacidad** → Iniciar declaración → pegar URL → Guardar. *(Hacerlo en **cada una de las 2 apps**.)*
2. **AdMob** → **Privacidad y mensajería** → Configuración → URL de la política de privacidad. *(Google la exige para crear los mensajes de consentimiento.)*
3. **DENTRO DEL JUEGO**: Play exige también un enlace a la política *dentro de la propia app* (requisito explícito, incluso si la app no recoge datos). **Falta implementar → ver tareas de código.**

### Alojamiento (elige uno)

- **GitHub Pages (recomendado, gratis)**: crear repo público → subir `politica_de_privacidad.html` renombrado a `index.html` → Settings → Pages → rama `main` → URL tipo `https://TU-USUARIO.github.io/NOMBRE-REPO/`.
- **Netlify Drop (sin registro previo)**: arrastrar el archivo en <https://app.netlify.com/drop> → te da una URL pública al instante (luego puedes reclamarla y personalizarla).
- Cualquier hosting propio: solo hace falta que sea HTTPS público y permanente.

⚠️ **Cambiar todos los `[COMPLETAR: …]` antes de publicar** y usar la **misma URL** en Play Console, AdMob y el enlace interno del juego.

---

## Tareas de código PENDIENTES antes de publicar (hallazgos de la investigación UMP)

1. **Enlace a la política de privacidad DENTRO del juego** — obligatorio por política de Play. Botón «Política de privacidad» en Ajustes que abra la URL (`OS.shell_open()`). Afecta a ambas versiones. *(Hay que decidir el texto en i18n.)*
2. **Botón «Opciones de privacidad» (privacy options entry point)** — UMP lo exige cuando `ConsentInformation.getPrivacyOptionsRequirementStatus() == REQUIRED` (caso EEA/UK). Debe abrir `UserMessagingPlatform.show_privacy_options_form()`. Sin él, Google puede retirar los mensajes de consentimiento a los usuarios europeos. *(La política de privacidad ya lo promete: debe existir sí o sí antes de publicar.)*
3. **Gate `canRequestAds()` antes de cargar anuncios** — el flujo oficial de Google es: `requestConsentInfoUpdate` → consentimiento → comprobar `canRequestAds()` → solo entonces inicializar/cargar. Hoy inicializamos directamente tras el formulario.
4. **QA en dispositivo real con geografía de prueba EEA** (`ConsentDebugSettings` + `setDebugGeography`) para verificar el formulario de consentimiento.
5. *(Opcional)* `MobileAds.disable_sdk_crash_reporting()` si prefieres eliminar «Registros de errores» del formulario (1 línea en `admob_backend.gd`); mantenerlo activado + declararlo (lo actual) es válido y ayuda a Google a detectar fallos del SDK.

## Tareas tuyas (cuenta/consola)

1. Rellenar los 3 huecos de la política → alojarla → pegar la URL en Play Console (×2 apps) y en AdMob.
2. AdMob → **Privacidad y mensajería**: crear los **mensajes de privacidad** (consentimiento GDPR) por app y asociarles la política.
3. Mientras estés en Contenido de la app, completar el resto de bloques vecinos: **Clasificación por edades** (cuestionario), **Audiencia objetivo** (¿incluye niños? → condiciona Familias de Play), **Anuncios** (Sí en la gratis / No en la de pago), **Datos de contacto**.
