# Interfaz gráfica

Interfaz web servida por el mismo backend en **http://localhost:8080**. Cada acción llama a la API REST, y la API ejecuta el SQL correspondiente en MySQL. Después de cada cambio la tabla se vuelve a consultar, así que siempre muestra lo que hay en la base de datos.


<img width="1365" height="640" alt="Captura de pantalla 2026-11-24 145755" src="https://github.com/user-attachments/assets/b8e3dc94-a4dd-44d2-888f-b567562de00f" />

## Pestañas

| Pestaña | Tablas | Acciones |
|---|---|---|
| Solicitudes | Solicitud (+ catálogos, Usuario, Direccion, Establecimiento) | Crear, editar, eliminar, **asignar domiciliario**, **cambiar estado**, **ver incidentes** |
| Clientes | Usuario + Cliente | Crear, editar, eliminar |
| Direcciones | Direccion | Crear, editar, eliminar |
| Domiciliarios | Usuario + Domiciliario | Crear, editar, eliminar |
| Establecimientos | Establecimiento | Crear, editar, eliminar |
| Incidentes | Incidente | Crear, editar, eliminar |

Las tablas catálogo (`Comuna`, `Barrio`, `TipoEstablecimiento`, `MetodoPago`, `EstadoSolicitud`, `EstadoDomiciliario`, `MedioTransporte`, `TipoIncidente`) aparecen como **listas desplegables** en los formularios y como **nombres** en las tablas.

## Funciones destacadas

- **Direcciones dependientes:** al crear una solicitud, la lista de direcciones muestra solo las del cliente elegido.
- **Solo domiciliarios activos** en la lista para asignar.
- **Estados con colores** para identificar cada solicitud de un vistazo.
- **Buscador** en cada tabla.
- **Mensajes de error claros:** cuando se incumple una regla, el formulario muestra el motivo en rojo.

<img width="513" height="573" alt="Captura de pantalla 2026-11-24 150033" src="https://github.com/user-attachments/assets/deec022b-2fdf-4651-a72c-4dc48c5c1675" />
<img width="468" height="41" alt="Captura de pantalla 2026-11-24 150047" src="https://github.com/user-attachments/assets/64731a01-3ca8-4b67-93de-9ab22a91f4e0" />


## Archivos

| Archivo | Contenido |
|---|---|
| `static/index.html` | Estructura de la página |
| `static/estilos.css` | Estilos |
| `static/app.js` | Llamadas a la API, tablas y formularios |
