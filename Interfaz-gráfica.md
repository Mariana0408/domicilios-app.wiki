# Interfaz gráfica

Interfaz web servida por el mismo backend en **http://localhost:8080**. Cada acción llama a la API REST, y la API ejecuta el SQL correspondiente en MySQL. Después de cada cambio la tabla se vuelve a consultar, así que siempre muestra lo que hay en la base de datos.

[Pegue aquí una captura de la pantalla principal]

## Pestañas

| Pestaña | Tablas | Acciones |
|---|---|---|
| Solicitudes | Solicitud (+ catálogos, Usuario, Direccion, Establecimiento) | Crear, editar, eliminar, **asignar domiciliario**, **cambiar estado**, **ver incidentes**, **ver historial** |
| Clientes | Usuario + Cliente | Crear, editar, eliminar |
| Direcciones | Direccion | Crear, editar, eliminar |
| Domiciliarios | Usuario + Domiciliario | Crear, editar, eliminar |
| Establecimientos | Establecimiento | Crear, editar, eliminar |
| Incidentes | Incidente | Crear, editar, eliminar |
| Reportes | Vistas, procedimientos y cursor de las Entregas 3 y 4 | Consultar 8 reportes |

Las tablas catálogo (`Comuna`, `Barrio`, `TipoEstablecimiento`, `MetodoPago`, `EstadoSolicitud`, `EstadoDomiciliario`, `MedioTransporte`, `TipoIncidente`) aparecen como **listas desplegables** en los formularios y como **nombres** en las tablas.

## Funciones destacadas

- **Direcciones dependientes:** al crear una solicitud, la lista de direcciones muestra solo las del cliente elegido.
- **Solo domiciliarios disponibles** en la lista para asignar: activos y con menos de 2 solicitudes activas.
- **Historial** de cada solicitud: muestra la auditoría registrada por los triggers.
- **Reportes:** detalle de solicitudes, solicitudes por fecha, resumen de un domiciliario, desempeño de domiciliarios (cursor), domiciliarios disponibles, resumen por cliente, reporte por establecimiento y auditoría.
- **Estados con colores** para identificar cada solicitud de un vistazo.
- **Buscador** en cada tabla.
- **Mensajes de error claros:** cuando se incumple una regla, el formulario muestra el motivo en rojo.

[Pegue aquí capturas del formulario de nueva solicitud, de un mensaje de error, de la pestaña Reportes y del Historial]

## Archivos

| Archivo | Contenido |
|---|---|
| `static/index.html` | Estructura de la página |
| `static/estilos.css` | Estilos |
| `static/app.js` | Llamadas a la API, tablas y formularios |