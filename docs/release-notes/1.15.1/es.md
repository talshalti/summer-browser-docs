# Summer Browser 1.15.1

Publicado el 20 de julio de 2026

Summer Browser 1.15.1 amplía las aplicaciones de Summer con ajustes y widgets y añade un sistema completo de «En reproducción». El navegador incorpora el autocompletado de pagos y de perfiles en varios idiomas. Summer se prepara para distribuirse mediante Mac App Store.

## Novedades destacadas

- Se añadió el widget «En reproducción». Sigue el audio y el vídeo activos entre pestañas, muestra ilustraciones o una vista previa de vídeo en directo y permite controlar la reproducción, la posición, el volumen, el cambio de fuente y el enfoque.
- Se añadieron widgets proporcionados por aplicaciones con ejecución aislada, acciones mediadas por el anfitrión, tamaños adaptables predefinidos, arrastre, flotación, acoplamiento, separación, persistencia y control automático de visibilidad.
- Se añadieron ajustes declarativos para las aplicaciones de Summer, con secciones, campos condicionales, validación, valores secretos, controles de restablecimiento y configuración integrada en la información de la aplicación.
- Se añadió el autocompletado de tarjetas de pago guardadas con almacenamiento local seguro, gestión de tarjetas, detección de campos e interfaz de ajustes.
- Se añadieron el empaquetado para Mac App Store, permisos de aplicación, un entorno de ejecución compatible con el aislamiento y herramientas automáticas de publicación.

## Aplicaciones de Summer y widgets

- Las aplicaciones pueden incluir uno o más widgets y ofrecerlos en el apartado «Aplicaciones y widgets» de los ajustes.
- Se añadió un SDK reutilizable para widgets con contexto de aplicación, acciones del anfitrión, arrastre, aspecto en reposo y transmisión de fotogramas del lienzo.
- Se incorporaron límites de permisos en los widgets y se valida el HTML, los scripts, los estilos, los recursos y los comandos del anfitrión suministrados por las aplicaciones.
- Se añadieron documentación específica de widgets, cobertura del esquema, ejemplos y pruebas automatizadas del ciclo de vida, el acoplamiento, el aislamiento y los medios.
- Se añadieron ajustes configurables a CaptainWord y se migraron sus opciones al contrato de ajustes de las aplicaciones de Summer.
- Se añadió la pestaña «Ajustes» a la información de la aplicación. Las descripciones, los metadatos, los distintivos de estado, las acciones, las vistas previas de imágenes y los ajustes integrados se leen completamente en modo claro.

## Autocompletado e importación desde el navegador

- Se añadieron perfiles de tarjetas de pago, presentación de la marca de la tarjeta, funciones de edición y eliminación, y autocompletado de formularios de tarjeta de crédito.
- Se amplió el reconocimiento de campos de nombre, dirección, contacto y pago a más tipos de formularios reales.
- Se mejoró el autocompletado de formularios en inglés, hebreo y árabe, con etiquetas de campos traducidas, orden de la dirección y presentación de perfiles.
- Se simplificó la gestión de perfiles guardados y se añadieron avatares más claros, resúmenes, vistas sin datos y diseños adaptables.
- Se añadió la importación de datos de otros navegadores a la configuración inicial y se muestran opciones de importación cuando no hay marcadores.

## macOS y Mac App Store

- Se añadieron destinos de compilación para Mac App Store, compatibilidad con aprovisionamiento y permisos de aplicación, paquetes universales, validación y documentación de publicación.
- Se incorporaron descargas, sesiones y acceso a archivos compatibles con el aislamiento y gestión de marcadores con alcance de seguridad limitado.
- Se mejoraron la migración de marcadores de Safari y sus diagnósticos.
- Se añadió la integración con el navegador predeterminado de macOS y una identidad de navegador completa compatible con Chromium.
- Se reforzaron la búsqueda en la página, la restauración de pestañas, el comportamiento de los widgets y la cobertura de la configuración inicial en paquetes para macOS.

## Mejoras en el navegador y los medios

- Se añadió la página integrada `summer://error` para fallos de navegación.
- Se mejoraron el seguimiento de sesiones multimedia y los controles del navegador al cambiar de pestaña activa o de página.
- Los accesos directos de escritorio creados por la tienda se conservan al actualizar la aplicación y se abren con mayor fiabilidad.
- Se añadió un apartado «Aplicaciones y widgets» específico en los ajustes para aplicaciones instaladas y widgets activos.

## Correcciones

- Se corrigió la detección de actualizaciones que podía ofrecer una actualización para la versión ya instalada.
- Se corrigió el contraste del icono de autocompletado de contraseñas guardadas.
- Se corrigió el contraste con tema claro de la información de las aplicaciones de Summer. Se añadió un color de primer plano que se adapta al tema para las acciones principales destacadas.
- Se corrigieron el orden y la presentación de perfiles de autocompletado en idiomas de izquierda a derecha y de derecha a izquierda.
- Se corrigieron los accesos directos de escritorio para que las instalaciones gestionadas mediante la tienda sigan abriendo el destino previsto tras actualizarse.

## Desarrollo y publicación

- Se documentaron los contratos de ajustes y widgets de las aplicaciones de Summer y se amplió el esquema de los manifiestos.
- Se añadieron pruebas específicas para tarjetas, perfiles de autocompletado, widgets, ajustes de aplicaciones, CaptainWord, controles multimedia, integración de macOS, migración de Safari, políticas de actualización y procesos de publicación.
- Se corrigió la configuración de comprobación de tipos de la interfaz de publicación para poder ejecutar todos los controles de calidad desde una copia de trabajo limpia.
