# Backend y API REST

Backend en **Spring Boot 3.3 (Java 17)** que expone una API REST para gestionar la base de datos `ProyectoIntegrador` en MySQL.

## Arquitectura

```
Petición HTTP (interfaz o Postman)
        ↓
Controlador REST (@RestController)  → valida los datos y las reglas de negocio
        ↓
JdbcTemplate                         → ejecuta el SQL con parámetros (?)
        ↓
MySQL                                → aplica PK, FK, UNIQUE y NOT NULL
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
| `controlador/SolicitudController.java` | CRUD de solicitudes, asignación de domiciliario y cambio de estado, con las reglas de negocio |
| `controlador/IncidenteController.java` | CRUD de incidentes; filtro por solicitud |
| `soporte/Campos.java` | Lee y valida los datos del JSON (obligatorios, números, fechas) |
| `soporte/Usuarios.java` | Lógica común de Usuario para clientes y domiciliarios |
| `soporte/Ids.java` | Calcula el siguiente código (`MAX + 1`) |
| `soporte/ManejadorErrores.java` | Convierte los errores en respuestas JSON con mensajes en español |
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
| GET · PUT · DELETE | `/api/solicitudes/{numero}` | Ver · editar · eliminar (también borra sus incidentes) |
| PUT | `/api/solicitudes/{numero}/asignar` | Asigna un domiciliario y guarda la fecha y hora de asignación |
| PUT | `/api/solicitudes/{numero}/estado` | Cambia el estado según el flujo permitido |
| GET · POST | `/api/incidentes?solicitud={n}` | Listar (opcionalmente de una solicitud) · registrar |
| GET · PUT · DELETE | `/api/incidentes/{codigo}` | Ver · editar · eliminar |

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
| 400 Bad Request | Dato obligatorio vacío, formato inválido o regla de negocio incumplida |
| 404 Not Found | El registro no existe |
| 409 Conflict | MySQL rechazó la operación: llave duplicada o llave foránea |

Los errores se devuelven así:

```json
{ "error": "La solicitud no puede tener a la vez un establecimiento y una dirección externa de recogida." }
```

## Reglas de negocio implementadas

| Regla | Endpoint | Respuesta si se incumple |
|---|---|---|
| Un único lugar de recogida | POST/PUT `/api/solicitudes` | 400 |
| La dirección de entrega pertenece al cliente | POST/PUT `/api/solicitudes` | 400 |
| El monto no puede ser negativo | POST/PUT `/api/solicitudes` | 400 |
| Solo se asignan domiciliarios activos, y solo a solicitudes Creadas o Asignadas | PUT `/asignar` | 400 |
| Un domiciliario no puede atender su propia solicitud | PUT `/asignar` | 400 |
| Flujo de estados: no volver a Creada, no pasar a En curso sin domiciliario, finalizar solo desde En curso, no cambiar una Finalizada o Cancelada | PUT `/estado` | 400 |
| Un incidente no puede ser anterior a la creación de la solicitud | POST/PUT `/api/incidentes` | 400 |
| No se puede borrar un registro con datos relacionados | DELETE | 409 |

## Decisiones de diseño

- **JdbcTemplate con SQL explícito (no JPA):** cada operación corresponde a un `INSERT`, `UPDATE` o `DELETE` visible en el código, lo que facilita relacionarlo con el modelo de la base de datos.
- **Consultas parametrizadas (`?`):** evitan la inyección SQL.
- **Transacciones (`@Transactional`):** las operaciones que escriben en dos tablas, como Usuario + Cliente, se guardan completas o no se guardan.
- **Especialización de Usuario:** al crear un domiciliario con la identificación de un cliente existente, se reutiliza su registro en `Usuario`.
- **Registro de SQL en consola:** `logging.level.org.springframework.jdbc.core.JdbcTemplate=DEBUG` muestra cada sentencia ejecutada.
