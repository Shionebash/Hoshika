# Privacidad y componentes

Hoshika utiliza un perfil HoshikaAlpha independiente. La telemetría de Firefox está desactivada. Las visitas a sitios, las búsquedas, los servicios de protección y la instalación de extensiones pueden generar comunicaciones de red. La navegación privada no te hace anónimo ante los sitios ni ante la red.

Los espacios de trabajo sirven para organizar pestañas. Para separar sesiones de un sitio usa contenedores. Evita adjuntar perfiles, historiales o capturas sin revisar al informar de errores.

## Servicios externos

Una ventana normal visible puede consultar la última entrega pública de Shionebash/Hoshika en api.github.com. La comprobación omite las cookies y compara la versión localmente. GitHub recibe la dirección IP y los encabezados de la conexión. Para desactivar los avisos, establece `hoshika.updates.notify` en `false` en `about:config`. La fecha de consulta queda en el perfil. Las ventanas privadas no realizan esta comprobación.

El icono de Ko-fi está incluido en la aplicación. Al pulsarlo se abre la página de donaciones externa en una pestaña.

## Componentes

- [Firefox ESR 153.9.0esr](https://archive.mozilla.org/pub/firefox/releases/153.9.0esr/source/) y Gecko. Consulta las licencias de terceros en `about:license`.
- [uBlock Origin](https://github.com/gorhill/uBlock) se instala mediante una política cuando hay conexión. Puedes gestionarlo en `about:addons`.
- [Licencia MPL 2.0 y aviso de marcas](../LICENSE). Hoshika es independiente de Mozilla.

Este repositorio público reúne documentación, licencia y notas de versión. Cada entrega publicada adjunta `Hoshika-<versión>-mpl-source.zip` con el overlay, los parches y la configuración de Hoshika bajo MPL 2.0 (excluyendo activos visuales de marca), junto con el enlace al código fuente oficial de Firefox ESR `153.9.0esr`.
