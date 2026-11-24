# Backend y API REST

Backend en **Spring Boot 3.3 (Java 17)** que expone una API REST para gestionar la base de datos `ProyectoIntegrador` en MySQL.

## Arquitectura

```
Petición HTTP (interfaz o Postman)
        ↓
Controlador REST (@RestController)  → valida los datos y las reglas de negocio
        ↓
JdbcTemplate                         → ejecuta el SQL con parámetros (?) o llama procedimientos (CALL)
        ↓
MySQL                                → aplica PK, FK, UNIQUE, NOT NULL y los triggers de las Entregas 3 y 4
        ↓
Respuesta JSON
```

## Estructura del código

| Archivo | Responsabilidad |
|---|---|
| `DomiciliosApplication.java` | Punto de entrada: levanta la API y la interfaz en el puerto 8080 |
| `controlador/CatalogoController.java` | Devuelve todas las tablas catálogo en una sola llamada |
| `controlador/ClienteController.java` | CRUD de clientes (Usuario + Cliente) |
| `controlador/DomiciliarioController.java` | CRUD de domiciliarios (Usuario + Domiciliario) |
| `controlador/EstablecimientoController.java` | CRUD de establecimientos |
| `controlador/DireccionController.java` | CRUD de direcciones; filtro por cliente |
| `controlador/SolicitudController.java` | CRUD de solicitudes, asignación de domiciliario, cambio de estado e historial, con las reglas de negocio |
| `controlador/IncidenteController.java` | CRUD de incidentes; filtro por solicitud |
| `controlador/ReporteController.java` | Reportes con los procedimientos, el cursor y las vistas de las Entregas 3 y 4 |
| `soporte/Campos.java` | Lee y valida los datos del JSON (obligatorios, números, fechas) |
| `soporte/Usuarios.java` | Lógica común de Usuario para clientes y domiciliarios |
| `soporte/Ids.java` | Calcula el siguiente código (`MAX + 1`) |
| `soporte/ManejadorErrores.java` | Convierte los errores en respuestas JSON con mensajes en español (incluye los `SIGNAL '45000'` de los triggers) |
| `soporte/Filas.java` | Da formato a fechas y horas de los reportes |
| `resources/application.properties` | Conexión a MySQL |

## Endpoints

| Método | Ruta | Descripción |
|---|---|---|
| GET | `/api/catalogos` | Barrios, tipos, estados, métodos de pago, medios de transporte y tipos de incidente |
| GET · POST | `/api/clientes` | Listar · crear |
| GET · PUT · DELETE | `/api/clientes/{id}` | Ver · editar · eliminar |
| GET · POST | `/api/domiciliarios` | Listar · crear |
| GET · PUT · DELETE | `/api/domiciliarios/{id}` | Ver · editar · eliminar |
| GET · POST | `/api/establecimientos` | Listar · crear |
| GET · PUT · DELETE | `/api/establecimientos/{id}` | Ver · editar · eliminar |
| GET · POST | `/api/direcciones?cliente={id}` | Listar (opcionalmente de un cliente) · crear |
| GET · PUT · DELETE | `/api/direcciones/{id}` | Ver · editar · eliminar |
| GET · POST | `/api/solicitudes` | Listar · crear (queda en estado Creada con la fecha y hora actuales) |
| GET · PUT · DELETE | `/api/solicitudes/{numero}` | Ver · editar · eliminar (también borra sus incidentes e historial) |
| PUT | `/api/solicitudes/{numero}/asignar` | Asigna un domiciliario y guarda la fecha y hora de asignación |
| PUT | `/api/solicitudes/{numero}/estado` | Cambia el estado según el flujo permitido |
| GET | `/api/solicitudes/{numero}/historial` | Historial de auditoría (`sp_historial_solicitud`) |
| GET · POST | `/api/incidentes?solicitud={n}` | Listar (opcionalmente de una solicitud) · registrar |
| GET · PUT · DELETE | `/api/incidentes/{codigo}` | Ver · editar · eliminar |

### Reportes (usan objetos de las Entregas 3 y 4)

| Método | Ruta | Objeto de MySQL |
|---|---|---|
| GET | `/api/reportes/solicitudes-detalle` | Vista `vw_solicitudes_detalle` |
| GET | `/api/reportes/solicitudes-por-fecha?fecha=AAAA-MM-DD` | `sp_solicitudes_por_fecha` |
| GET | `/api/reportes/resumen-domiciliario/{id}` | `sp_resumen_domiciliario` |
| GET | `/api/reportes/desempeno-domiciliarios` | Cursor `sp_reporte_desempeno_domiciliarios` |
| GET | `/api/reportes/domiciliarios-disponibles` | Vista `vw_domiciliarios_disponibles` |
| GET | `/api/reportes/clientes` | Vista `vw_resumen_clientes` |
| GET | `/api/reportes/establecimientos?inicio=...&fin=...` | `sp_reporte_establecimientos` |
| GET | `/api/reportes/auditoria` | Tabla `AuditoriaSolicitud` |

### Ejemplo: crear una solicitud

`POST /api/solicitudes`

```json
{
  "idCliente": 1000000001,
  "idDireccion": 1,
  "idEstablecimiento": 2,
  "descripcion": "Pedido #5001 - 2 pizzas",
  "montoTotal": 45000,
  "idMetodoPago": 2
}
```

Respuesta `201 Created` con la solicitud completa, incluido el `numeroSolicitud` generado y el estado `Creada`.

## Códigos de respuesta

| Código | Cuándo |
|---|---|
| 200 OK | Consulta o edición exitosa |
| 201 Created | Registro creado |
| 204 No Content | Registro eliminado |
| 400 Bad Request | Dato obligatorio vacío, formato inválido o regla de negocio incumplida (también los `SIGNAL '45000'` de triggers y procedimientos) |
| 404 Not Found | El registro no existe |
| 409 Conflict | MySQL rechazó la operación: llave duplicada o llave foránea |

Los errores se devuelven así:

```json
{ "error": "La solicitud no puede tener a la vez un establecimiento y una dirección externa de recogida." }
```

## Reglas de negocio implementadas

Las reglas se validan en dos niveles: el backend las revisa primero para responder con un mensaje claro, y los triggers de MySQL las vuelven a aplicar para proteger los datos aunque se modifiquen desde otra herramienta.

| Regla | Endpoint | Trigger en MySQL | Respuesta |
|---|---|---|---|
| Un único lugar de recogida | POST/PUT `/api/solicitudes` | `trg_validar_solicitud_insert` | 400 |
| La dirección de entrega pertenece al cliente | POST/PUT `/api/solicitudes` | `trg_validar_solicitud_insert` | 400 |
| El monto debe ser mayor que 0 | POST/PUT `/api/solicitudes` | `trg_validar_solicitud_insert` | 400 |
| Solo domiciliarios activos, que no sean el cliente y con menos de 2 solicitudes activas; solo a solicitudes Creadas o Asignadas | PUT `/asignar` | `trg_validar_domiciliario` | 400 |
| Flujo de estados | PUT `/estado` | `trg_flujo_estado_solicitud` | 400 |
| Incidente solo con domiciliario y no anterior a la solicitud | POST/PUT `/api/incidentes` | `trg_validar_incidente` | 400 |
| No inactivar un domiciliario con solicitudes activas | PUT `/api/domiciliarios/{id}` | `trg_validar_inactivar_domiciliario` | 400 |
| No se puede borrar un registro con datos relacionados | DELETE | Llaves foráneas | 409 |

Al eliminar una solicitud se borran también sus incidentes y su historial de auditoría, en una sola transacción.

## Decisiones de diseño

- **JdbcTemplate con SQL explícito (no JPA):** cada operación corresponde a un `INSERT`, `UPDATE` o `DELETE` visible en el código, lo que facilita relacionarlo con el modelo de la base de datos.
- **Consultas parametrizadas (`?`):** evitan la inyección SQL.
- **Transacciones (`@Transactional`):** las operaciones que escriben en dos tablas, como Usuario + Cliente, se guardan completas o no se guardan.
- **Especialización de Usuario:** al crear un domiciliario con la identificación de un cliente existente, se reutiliza su registro en `Usuario`.
- **Registro de SQL en consola:** `logging.level.org.springframework.jdbc.core.JdbcTemplate=DEBUG` muestra cada sentencia ejecutada.
