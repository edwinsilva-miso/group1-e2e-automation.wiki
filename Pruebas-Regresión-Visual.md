# Semana 6: Pruebas de regresión visual


## Funcionalidades implementadas

Ghost representa una potente aplicación diseñada para permitir a los editores profesionales crear, compartir y expandir sus negocios en torno al contenido que producen. Dotada de herramientas modernas, esta plataforma facilita la creación de sitios web, la publicación de contenido, el envío de boletines y la implementación de suscripciones pagas para los miembros. A continuación, detallaremos algunas de las funcionalidades proporcionadas por este sitio que se han tenido en cuenta durante las pruebas de regresión visual:

1. **Gestor de usuarios**: Ghost proporciona un robusto gestor de usuarios que otorga a administradores y editores la capacidad de controlar y personalizar la experiencia de los usuarios en el sitio. Entre las características clave de esta gestión se incluyen la creación de usuarios, gestión de contraseñas, control de accesos, entre otros aspectos fundamentales para la administración eficiente de la plataforma.
2. **Gestor de Posts**: La creación de posts en la herramienta de Ghost tiene como objetivo principal la publicación y compartición de contenido en un sitio web. Estos posts constituyen entradas individuales que forman parte del blog o la sección de noticias de un sitio basado en Ghost. Algunas funciones esenciales y propósitos de crear posts en Ghost abarcan la publicación de contenido, la interacción con usuarios a través de comentarios, así como la capacidad de etiquetar y categorizar para una organización eficiente del contenido.
3. **Gestor de Páginas**: Con el propósito de brindar contenido a los miembros del sitio web, se proporciona la oportunidad de crear, editar, consultar y eliminar páginas. Estas páginas ofrecen una herramienta enriquecida para su construcción, que incluye la incorporación de imágenes, enlaces, vídeos, edición de colores y diversas características adicionales.
4. **Gestor de Staff (Miembros):** Una funcionalidad adicional proporcionada por el sitio web Ghost es la administración de los miembros que forman parte de la plataforma. Dentro de las capacidades de gestión que un administrador tiene sobre ellos, se incluyen la creación, edición, consulta de detalles y eliminación. Es importante destacar que la creación de miembros puede llevarse a cabo individualmente o mediante la carga masiva de un grupo de miembros a través de un archivo CSV.
5. **Gestor de Tags:** Implica la gestión completa de etiquetas en el sitio web de Ghost, abarcando su creación, edición, consulta y eliminación. Es importante señalar que estas etiquetas no se limitan únicamente a su aplicación en las publicaciones, sino que también pueden ser implementadas en otros elementos como páginas, publicaciones y perfiles de miembros.

A continuación se detalla en la siguiente tabla los escenarios creados por cada funcionalidad y en que versión se realizaron:

| Funcionalidad | Escenario |  Versión 5| Versión 4.4 |
|-|-|- |- |
| Gestor de usuarios| | | |
| | Inicio y cerrar sesión| ✔️| |
| | Visualizar mi perfil| ✔️| ✔️|
| Gestor de Posts| | | |
| | Crear post al instante| ✔️| |
| | Crear borrador de Post| ✔️| ✔️ |
| | Programar publicación de post | ✔️| ✔️|
| | Visualizar post | ✔️| ✔️|
| Gestor de Páginas|| | |
| | Crear página con publicación al instante |  ✔️| ✔️|
| | Crear página con publicación programada |  ✔️| ✔️|
| | Crear página solo para miembros |  ✔️| |
| | Crear página solo para miembros pagos|  ✔️| |
| | Previsualización de una página que se está creando |  ✔️| |
| | Previsualización de una página en mobile que se está creando |  ✔️| |
| Gestor de Staff (Miembros)| | | |
| |Borrar un miembro |  ✔️| |
| |Crear miembro fallido (No se llena formulario) | ✔️| |
| |Crear miembro exitoso  | ✔️| ✔️|
| |Crear miembro fallido (Correo ya existente de un miembro) | ✔️| |
| Gestor de Tags|| ✔️| |
| | Crear un Tag fallido (No se llena el formulario) | ✔️| ✔️|
| | Crear un Tag exitoso (Público) | ✔️| ✔️|
| | Crear un Tag exitoso (interno) | ✔️| ✔️|
| | Crear un Tag exitoso (Con meta-data) | ✔️| ✔️|
| | Crear un Tag exitoso (Con X) | ✔️| |
| | Crear un Tag exitoso (Con Facebook) | ✔️| |
| | Crear un Tag exitoso (Con inyección de código) | ✔️| |

## Ventajas y desventajas de Backstop y Resemble

| | Ventajas| Desventajas|
|-|-|-|
|Backstop| | |


| | Ventajas| Desventajas|
|-|-|-|
|Resemble| | |