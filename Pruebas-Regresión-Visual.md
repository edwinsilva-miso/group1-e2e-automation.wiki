# Semana 6: Pruebas de regresión visual


## Funcionalidades implementadas

Ghost representa una potente aplicación diseñada para permitir a los editores profesionales crear, compartir y expandir sus negocios en torno al contenido que producen. Dotada de herramientas modernas, esta plataforma facilita la creación de sitios web, la publicación de contenido, el envío de boletines y la implementación de suscripciones pagas para los miembros. A continuación, detallaremos algunas de las funcionalidades proporcionadas por este sitio que se han tenido en cuenta durante las pruebas de regresión visual:

1. **Gestor de usuarios**: Ghost proporciona un robusto gestor de usuarios que otorga a administradores y editores la capacidad de controlar y personalizar la experiencia de los usuarios en el sitio. Entre las características clave de esta gestión se incluyen la creación de usuarios, gestión de contraseñas, control de accesos, entre otros aspectos fundamentales para la administración eficiente de la plataforma.
2. **Gestor de Posts**: La creación de posts en la herramienta de Ghost tiene como objetivo principal la publicación y compartición de contenido en un sitio web. Estos posts constituyen entradas individuales que forman parte del blog o la sección de noticias de un sitio basado en Ghost. Algunas funciones esenciales y propósitos de crear posts en Ghost abarcan la publicación de contenido, la interacción con usuarios a través de comentarios, así como la capacidad de etiquetar y categorizar para una organización eficiente del contenido.
3. **Gestor de Páginas**: Con el propósito de brindar contenido a los miembros del sitio web, se proporciona la oportunidad de crear, editar, consultar y eliminar páginas. Estas páginas ofrecen una herramienta enriquecida para su construcción, que incluye la incorporación de imágenes, enlaces, vídeos, edición de colores y diversas características adicionales.
4. **Gestor de Staff (Miembros):** Una funcionalidad adicional proporcionada por el sitio web Ghost es la administración de los miembros que forman parte de la plataforma. Dentro de las capacidades de gestión que un administrador tiene sobre ellos, se incluyen la creación, edición, consulta de detalles y eliminación. Es importante destacar que la creación de miembros puede llevarse a cabo individualmente o mediante la carga masiva de un grupo de miembros a través de un archivo CSV.
5. **Gestor de Tags:** Implica la gestión completa de etiquetas en el sitio web de Ghost, abarcando su creación, edición, consulta y eliminación. Es importante señalar que estas etiquetas no se limitan únicamente a su aplicación en las publicaciones, sino que también pueden ser implementadas en otros elementos como páginas, publicaciones y perfiles de miembros.

A continuación se detalla en la siguiente tabla los escenarios creados por cada funcionalidad y en que versión se realizaron:
| Funcionalidad | Escenario |  Versión 5.7 | Versión 4.4 | Versión 3.42|
|-|-|- |- |- |
| Gestor de usuarios| | | | |
| | Inicio y cerrar sesión| ✔️| |✔️|
| | Visualizar mi perfil| ✔️| ✔️| |
| Gestor de Posts| | | | |
| | Crear post al instante| ✔️| | ✔️|
| | Crear borrador de Post| ✔️| ✔️ | ✔️|
| | Programar publicación de post | ✔️| ✔️| |
| | Visualizar post | ✔️| ✔️| |
| | Editar un post | ✔️| | ✔️|
| Gestor de Páginas| | | | |
| | Crear página con publicación al instante |  ✔️| ✔️|  ✔️|
| | Crear página con publicación programada |  ✔️| ✔️| |
| | Crear página solo para miembros |  ✔️| | |
| | Crear página en borrador | ✔️ | |  ✔️|
| | Crear página solo para miembros pagos|  ✔️| | |
| | Editar página página en borrador | ✔️ | |  ✔️|
| | Previsualización de una página que se está creando |  ✔️| | |
| | Previsualización de una página en mobile que se está creando |  ✔️| | |
| Gestor de Staff (Miembros)| | | | |
| |Borrar un miembro |  ✔️| | |
| |Crear miembro fallido (No se llena formulario) | ✔️| | |
| |Crear miembro exitoso  | ✔️| ✔️| |
| |Crear miembro fallido (Correo ya existente de un miembro) | ✔️| | |
| Gestor de Tags||| | |
| | Crear un Tag fallido (No se llena el formulario) | ✔️| ✔️| |
| | Crear un Tag exitoso (Público) | ✔️| ✔️| ✔️|
| | Crear un Tag exitoso (interno) | ✔️| ✔️| |
| | Crear un Tag exitoso (Con meta-data) | ✔️| ✔️| ✔️|
| | Crear un Tag exitoso (Con X) | ✔️| | ✔️|
| | Crear un Tag exitoso (Con Facebook) | ✔️| | ✔️|
| | Crear un Tag exitoso (Con inyección de código) | ✔️| | |
| | Editar un Tag exitoso (Público) | ✔️| | ✔️|
| | Eliminar un Tag exitoso (Público) | ✔️| | ✔️|

**NOTA**: Es importante destacar que las pruebas de escenario para la versión 4.44 fueron ejecutadas mediante Kraken y se encuentran en el directorio ./src/kraken/feature. Los archivos de estas pruebas llevan el sufijo _v4.feature (por ejemplo: crear_borrador_post_v4.feature).

![image](https://github.com/edwinsilva-miso/group1-e2e-automation/assets/139934363/314c1da6-5d4a-459c-9b56-ee1a9a536e96)


En cambio, las pruebas de escenario para la versión 3.42 se desarrollaron utilizando Puppeteer y se hallan en el directorio ./src/puppeteer. Estas pruebas están organizadas en carpetas por funcionalidad, y los nombres de dichas carpetas finalizan con la palabra "Old" (por ejemplo: testPagesOld).

![image](https://github.com/edwinsilva-miso/group1-e2e-automation/assets/139934363/b03d2231-08df-4797-b9fa-d0698f24ad38)


## Ventajas y desventajas de Backstop y Resemble

| | Ventajas| Desventajas|
|-|-|-|
|Backstop| Esta herramienta incluye una característica esencial conocida como "scrubber" que facilita la comparación de imágenes, especialmente en el desarrollo de la actividad de la semana 6 con un contexto comparativo entre versiones de Ghost. Esta función permite deslizar una imagen sobre otra, proporcionando así una comparación más detallada y precisa entre las dos. | **Dependencia de la ABP en ejecución**: BackstopJS se basa principalmente en la representación actual de la aplicación en ejecución (ABP) en lugar de utilizar screenshots previamente capturados durante la ejecución de pruebas automatizadas. Esta dependencia puede afectar la coherencia de las comparaciones y la precisión de los resultados.|
||**Fácil instalación**: BackstopJS se destaca por su proceso de instalación sencillo, facilitando su implementación en proyectos sin complicaciones adicionales.| **Necesidad de múltiples ejecuciones para generar el reporte**: Para generar un informe completo, BackstopJS requiere más de una ejecución de pruebas. Esta característica puede ralentizar el proceso y requerir más tiempo para obtener un análisis completo de las diferencias visuales entre las versiones.|
||**Bajo uso de lógica de programación**: BackstopJS minimiza la necesidad de una lógica de programación extensa al basarse principalmente en el formato JSON. Este enfoque simplificado hace que la herramienta sea accesible incluso para aquellos que no son expertos en programación, permitiéndoles aprovechar las pruebas de regresión visual de manera efectiva. | **Generación de archivos temporales**: Debido a la necesidad de múltiples ejecuciones, BackstopJS tiende a generar numerosos archivos temporales en el sistema de archivos. Esta acumulación de archivos puede afectar la organización y el rendimiento del sistema.|
||**Estructura organizada**: En comparación con otras herramientas, como ResembleJS, BackstopJS presenta una estructura más organizada. Esta característica contribuye a una gestión más eficiente de las configuraciones y resultados de las pruebas, lo que es esencial para proyectos complejos con múltiples escenarios de prueba. | **Limitaciones en interacciones de selectores**: La herramienta realiza ejecuciones de pruebas con interacciones de selectores, lo que la hace menos adecuada para explorar a fondo pantallas que requieren múltiples clics o acciones específicas. Esta limitación puede afectar la capacidad de examinar en detalle ciertos flujos de usuario.|
||**Configuración para varias resoluciones**: BackstopJS ofrece la versatilidad de ser configurado para ejecutarse en diversas resoluciones de pantalla. Esta capacidad es crucial para abordar las variaciones en los entornos de usuario y garantizar una cobertura exhaustiva de las pruebas en diferentes dispositivos y tamaños de pantalla. | **Redundancia en la toma de screenshots**: BackstopJS crea automáticamente screenshots durante las ejecuciones de prueba, lo que hace innecesaria la captura de screenshots mediante herramientas como Puppeteer o Kraken. Esto puede redundar en esfuerzos y recursos innecesarios.|
||**Manejo de cookies de sesión**: BackstopJS sobresale al ofrecer un manejo eficaz de las cookies de sesión. Esta característica es especialmente valiosa en situaciones donde se requiere la simulación de interacciones de usuario realistas, como el inicio de sesión. La capacidad de parametrizar variables para el inicio de sesión permite una personalización precisa de las pruebas de regresión visual. | **Umbral de error bajo por defecto**: La configuración predeterminada de BackstopJS tiene un umbral de error bastante bajo. Esto puede requerir que los usuarios ajusten el umbral a un nivel más alto para detectar cambios significativos, lo que implica una mayor personalización y ajuste fino.|


| | Ventajas| Desventajas|
|-|-|-|
|ResembleJs| Resemble.js ofrece una ventaja significativa al mantener una imagen base de la pantalla y compararla con la captura de pantalla actual durante la ejecución de la prueba. Si se identifica cualquier discrepancia visual que supere el porcentaje de tolerancia establecido, la prueba se considera fallida. Esta característica garantiza una detección precisa de cambios visuales en cada ejecución de prueba, asegurando así la integridad visual del sistema.| Con el objetivo de abordar problemas de rendimiento, esta herramienta ha sido diseñada para que, de forma predeterminada, el algoritmo de comparación omita píxeles cuando el ancho o alto de la imagen es superior a 1200 píxeles. Esto mejora la eficiencia en la evaluación visual, especialmente en imágenes de mayor tamaño, garantizando un proceso más rápido y eficaz. Esto provocando que imágenes que superen esta cantidad de pixeles no tengan una comparación óptima |
| ResembleJs |Durante la implementación de esta herramienta, hemos experimentado una versatilidad única en la generación de informes finales. Al ser construido en código HTML, Resemble brinda la flexibilidad de editar el informe, permitiendo una personalización completa de la visualización. Esto significa que los resultados de comparación pueden presentarse de manera específica, adaptándose a las necesidades individuales del usuario. Esta capacidad de personalización no solo mejora la presentación de los informes, sino que también proporciona una experiencia más rica y adaptada a los requisitos específicos de cada usuario. | |
| | Resemble hace muy fácil la generación de reportes al permitir que las imágenes puedan ser tomadas previamente a la ejecución del script, y posteriormente leerlas y poder pasárselas como parámetro, a los métodos expuestos por su API. También, estos métodos permiten escribir las imágenes comparativas generadas, para que así puedan ser usadas fácilmente por el programador y que la curva de aprendizaje de la herramienta sea muy baja.  |

## Video

En el presente [video](https://drive.google.com/file/d/1sybsRGxM9uHKnwTU9v1BeBmszDSZx7s8/view) se explican los resultados obtenidos de las actividades ejecutadas para las pruebas de regresión visual.