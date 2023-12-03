# Semana 8: Presupuesto final


## Funcionalidades implementadas

Ghost representa una potente aplicación diseñada para permitir a los editores profesionales crear, compartir y expandir sus negocios en torno al contenido que producen. Dotada de herramientas modernas, esta plataforma facilita la creación de sitios web, la publicación de contenido, el envío de boletines y la implementación de suscripciones pagas para los miembros. A continuación, detallaremos algunas de las funcionalidades proporcionadas por este sitio que se han tenido en cuenta durante las pruebas de regresión visual:

1. **Gestor de Perfil**: Ghost proporciona un robusto gestor de usuarios que otorga a administradores y editores la capacidad de controlar y personalizar la experiencia de los usuarios en el sitio. Entre las características clave de esta gestión se incluyen la creación de usuarios, gestión de contraseñas, control de accesos, entre otros aspectos fundamentales para la administración eficiente de la plataforma.
2. **Gestor de Staff (Miembros):** Una funcionalidad adicional proporcionada por el sitio web Ghost es la administración de los miembros que forman parte de la plataforma. Dentro de las capacidades de gestión que un administrador tiene sobre ellos, se incluyen la creación, edición, consulta de detalles y eliminación. Es importante destacar que la creación de miembros puede llevarse a cabo individualmente o mediante la carga masiva de un grupo de miembros a través de un archivo CSV.
3. **Gestor de Tags:** Implica la gestión completa de etiquetas en el sitio web de Ghost, abarcando su creación, edición, consulta y eliminación. Es importante señalar que estas etiquetas no se limitan únicamente a su aplicación en las publicaciones, sino que también pueden ser implementadas en otros elementos como páginas, publicaciones y perfiles de miembros.


Nota: La funcionalidad de Gestor de Profile será trabajada con Kraken pero haciendo uso del patrón Page Object. Las Funcionalidades de Memebers y tag será desarrollado con Puppeteer haciendo uso del patrón GivenWhenThen.