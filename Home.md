# Pruebas E2E en Ghost

## Funcionalidades
* Gestor de usuarios 
* Gestor de Posts
* Gestor de Páginas
* Gestor de Staff (Miembros)
* Gestor de Tags

## Escenarios
A continuación se detalla en la siguiente tabla los escenarios creados por funcionalidad en Kraken:

| Funcionalidad | Escenario | 
|-|-|
|Gestor de usuarios| |
| | 1. Inicio de sesión|
| | 2. Cambiar contraseña|
| | 3. Cambiar nombre de usuario|
| | 4. Cerrar Sesión|
| Gestor de Posts| |
| | 5. Crear post al instante|
| | 6. Crear borrador de Post|
| | 7. Programar publicación de post |
| | 8. Visualizar post |
| Gestor de Páginas||
| |9. Crear página con publicación al instante | 
| |10. Crear página con publicación programada | 
| |11. Previsualización de una página que se está creando | 
| |12. Editar página | 
| |13. Des-publicar página  | 
| Gestor de Staff (Miembros)|| 
| |14. Borrar un miembro | 
| |15. Crear miembro fallido (No se llena formulario) |
| |16. Crear miembro exitoso  |
| |17. Crear miembro fallido (Correo ya existente de un miembro) |
| Gestor de Tags||
| |18. Crear un Tag fallido (No se llena el formulario) |
| |19. Crear un Tag exitoso (Público) |
| |20. Crear un Tag exitoso (interno) |
| |21. Crear un Tag exitoso (Con meta-data) |

A continuación se detalla en la siguiente tabla los escenarios creados por funcionalidad en Puppeteer:

| Funcionalidad | Escenario | 
|-|-|
|Gestor de usuarios| |
| | 1. Inicio de sesión|
| | 2. Inicio de sesión fallido (En blanco)|
| | 3. Inicio de sesión fallido (Datos erronéos)|
| | 4. Cerrar Sesión|
| Gestor de Posts| |
| | 5. Crear post al instante|
| | 6. Crear borrador de Post|
| | 7. Programar publicación de post |
| | 8. Visualizar post |
| Gestor de Páginas||
| |9. Crear página con publicación al instante | 
| |10. Crear página con publicación programada | 
| |11. Previsualización de una página que se está creando | 
| |12. Editar página | 
| |13. Des-publicar página  | 
| Gestor de Staff (Miembros)|| 
| |14. Borrar un miembro | 
| |15. Crear miembro fallido (No se llena formulario) |
| |16. Crear miembro exitoso  |
| |17. Crear miembro fallido (Correo ya existente de un miembro) |
| Gestor de Tags||
| |18. Crear un Tag fallido (No se llena el formulario) |
| |19. Crear un Tag exitoso (Público) |
| |20. Crear un Tag exitoso (interno) |
| |21. Crear un Tag exitoso (Con meta-data) |
| |22. Crear un Tag exitoso (Con Facebook) |
| |23. Crear un Tag exitoso (Con X card) |
| |24. Eliminar Tag |

## Ventajas y desventajas del uso de Kraken & Puppeter
Las dos herramientas implementadas para la ejecución de pruebas sobre el sitio web de ghost fueron: Kraken & Puppeter. 

|Herramienta| Ventajas| Desventajas|
|-|-|-|
|Kraken| * La lógica para el buscado de etiquetas se puede reutilizar, evitando la duplicación de código | * Para los archivos .feature se pueden crear varios pero a la hora de correr los test genera un error, esto provoca que todos los escenarios se encuentren en un solo archivo|
| | | * Se crean múltiples flujos simultáneas que puede generar alta concurrencia de ventanas llegando a generar problemas|

|Herramienta| Ventajas| Desventajas|
|-|-|-|
|Puppeteer| * La logica empleada para el Query selector es intutíva y facil de usar. | * Query all puede llegar a ser confuso para seleccionar los hijos de una seccion | 
| |* El uso de screenshots para la el seguimiento ayuda a conocer el status actual del flujo|* La carencia de reporte implica mayor trabajo humano durante el periodo de pruebas |


