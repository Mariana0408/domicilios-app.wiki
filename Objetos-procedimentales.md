# Objetos procedimentales (Entregas 3 y 4)

Scripts en la carpeta `base-de-datos` del repositorio:

- `02_Entrega3_LenguajeProcedimental.sql`: objetos de la Entrega 3.
- `03_Entrega4_Backend.sql`: auditoría, reglas de negocio, procedimientos de operación y vistas.
- `04_Pruebas_Entrega3_y_4.sql`: pruebas de todos los objetos, con el resultado esperado de cada una.

Los scripts 02 y 03 solo **crean** objetos (cada uno con `DROP ... IF EXISTS` antes), así que se ejecutan completos. Las pruebas del 04 se ejecutan **una por una**, porque varias deben fallar a propósito para demostrar que la regla funciona.

Los errores de negocio se lanzan con `SIGNAL SQLSTATE '45000'`. El backend de Spring Boot los recibe y los devuelve como error `400` con el mismo mensaje.

---

## Entrega 3

### Procedimiento con JOIN

| Objeto | Descripción |
|---|---|
| `sp_solicitudes_por_fecha(p_fecha)` | Lista las solicitudes de una fecha con cliente, origen (establecimiento o recogida externa), barrio y comuna de entrega, domiciliario, estado, método de pago e incidentes. Une 9 tablas (`INNER JOIN` y `LEFT JOIN`). |

### Funciones

| Función | Retorna | Descripción |
|---|---|---|
| `fn_nombre_completo(p_documento)` | VARCHAR | Nombre completo de un usuario, o `'No registrado'` |
| `fn_solicitudes_cliente(p_idCliente)` | INT | Solicitudes finalizadas de un cliente |
| `fn_total_movilizado_domiciliario(p_idDomiciliario)` | DECIMAL | Suma de los montos finalizados por un domiciliario |
| `fn_solicitudes_activas(p_idDomiciliario)` | INT | Solicitudes Asignadas o En curso de un domiciliario |
| `fn_minutos_asignacion(fechas y horas)` | INT | Minutos entre la creación y la asignación (`DETERMINISTIC`) |

Todas, menos la última, son `READS SQL DATA` porque consultan tablas.

### Procedimiento de resumen

| Objeto | Descripción |
|---|---|
| `sp_resumen_domiciliario(p_idDomiciliario)` | Nombre, código, transporte, estado, total de solicitudes, finalizadas, canceladas, activas, total movilizado, incidentes y promedio de minutos de asignación. Usa las funciones anteriores. Si el domiciliario no existe lanza `'El domiciliario no existe'`. |

### Triggers

| Trigger | Momento | Reglas |
|---|---|---|
| `trg_validar_domiciliario` | `BEFORE UPDATE ON Solicitud` | Al asignar o cambiar el domiciliario: no puede estar Inactivo, no puede ser el mismo cliente y no puede tener ya 2 solicitudes activas |
| `trg_validar_solicitud_insert` | `BEFORE INSERT ON Solicitud` | Monto mayor que 0; un solo lugar de recogida; la dirección de entrega pertenece al cliente; la solicitud nace Creada y sin domiciliario |

### Cursor

| Objeto | Descripción |
|---|---|
| `sp_reporte_desempeno_domiciliarios()` | Recorre con un cursor todos los domiciliarios, calcula solicitudes atendidas, incidentes y tasa de incidentes, y los clasifica: 0 = Excelente, ≤ 0,5 = Bueno, ≤ 1 = Regular, > 1 = Por mejorar, sin solicitudes = Sin solicitudes. Usa una tabla temporal y un `CONTINUE HANDLER FOR NOT FOUND`. |

```sql
DECLARE cur_domiciliarios CURSOR FOR
    SELECT idDomiciliario, codigoUnico FROM Domiciliario ORDER BY codigoUnico;
DECLARE CONTINUE HANDLER FOR NOT FOUND SET fin = 1;

OPEN cur_domiciliarios;
ciclo: LOOP
    FETCH cur_domiciliarios INTO v_id, v_codigo;
    IF fin THEN LEAVE ciclo; END IF;
    -- cálculo de atendidas, incidentes, tasa y clasificación
END LOOP;
CLOSE cur_domiciliarios;
```

---

## Entrega 4

### A. Auditoría

Tabla `AuditoriaSolicitud` (`idAuditoria` AUTO_INCREMENT, `numeroSolicitud` FK, `accion`, `estadoAnterior`, `estadoNuevo`, `domiciliarioAnterior`, `domiciliarioNuevo`, `usuarioBD`, `fechaCambio`).

| Trigger | Momento | Qué registra |
|---|---|---|
| `trg_auditar_creacion_solicitud` | `AFTER INSERT ON Solicitud` | La creación (acción `CREACION`) |
| `trg_auditar_cambio_solicitud` | `AFTER UPDATE ON Solicitud` | Cada cambio de estado o de domiciliario (acción `ACTUALIZACION`) |

### B. Reglas de negocio

| Trigger | Momento | Reglas |
|---|---|---|
| `trg_flujo_estado_solicitud` | `BEFORE UPDATE ON Solicitud` | Flujo Creada → Asignada → En curso → Finalizada (o Cancelada); Finalizada y Cancelada no se modifican; Asignada, En curso y Finalizada exigen domiciliario; no se cambia el domiciliario En curso; guarda fecha y hora de asignación |
| `trg_validar_incidente` | `BEFORE INSERT ON Incidente` | La solicitud existe, tiene domiciliario y el incidente no es anterior a su creación |
| `trg_validar_inactivar_domiciliario` | `BEFORE UPDATE ON Domiciliario` | No se inactiva un domiciliario con solicitudes activas |

### C. Procedimientos de operación

| Procedimiento | Descripción |
|---|---|
| `sp_registrar_cliente` | Usuario + Cliente en una transacción (`START TRANSACTION`, `ROLLBACK` y `RESIGNAL` si falla) |
| `sp_registrar_domiciliario` | Usuario + Domiciliario en una transacción; queda Activo |
| `sp_registrar_direccion` | Valida cliente y barrio; devuelve el id con un parámetro `OUT` |
| `sp_registrar_solicitud` | Crea la solicitud en estado Creada; devuelve el número con `OUT` |
| `sp_asignar_domiciliario` | Asigna o reasigna (solo Creada o Asignada) |
| `sp_cambiar_estado_solicitud` | Cambia el estado por nombre |
| `sp_registrar_incidente` | Registra con la fecha y hora actual; devuelve el código con `OUT` |
| `sp_cambiar_estado_domiciliario` | Activa o inactiva por código único |

### D. Vistas y reportes

| Objeto | Tipo | Descripción |
|---|---|---|
| `vw_solicitudes_detalle` | Vista | Detalle completo de cada solicitud, con minutos de asignación e incidentes |
| `vw_domiciliarios_disponibles` | Vista | Domiciliarios activos con menos de 2 solicitudes activas |
| `vw_resumen_clientes` | Vista | Direcciones, solicitudes, finalizadas y total pagado por cliente |
| `sp_historial_solicitud` | Procedimiento | Historial de auditoría de una solicitud |
| `sp_reporte_establecimientos` | Procedimiento | Solicitudes, finalizadas, canceladas y monto por establecimiento en un rango de fechas |

---

## Uso desde la aplicación

| Objeto | Dónde se usa |
|---|---|
| Triggers de validación | Protegen todas las operaciones de la interfaz y de Postman |
| Triggers de auditoría | Botón **Historial** de cada solicitud |
| `sp_historial_solicitud` | `GET /api/solicitudes/{numero}/historial` |
| `sp_solicitudes_por_fecha` | `GET /api/reportes/solicitudes-por-fecha` |
| `sp_resumen_domiciliario` | `GET /api/reportes/resumen-domiciliario/{id}` |
| `sp_reporte_desempeno_domiciliarios` | `GET /api/reportes/desempeno-domiciliarios` |
| `sp_reporte_establecimientos` | `GET /api/reportes/establecimientos` |
| Vistas | `GET /api/reportes/solicitudes-detalle`, `/domiciliarios-disponibles`, `/clientes` |

---

## Pruebas (`04_Pruebas_Entrega3_y_4.sql`)

| Grupo | Pruebas | Ejemplos |
|---|---|---|
| Entrega 3 | E3-01 a E3-21 | Procedimiento por fecha, funciones, resumen (incluido domiciliario inexistente), trigger de domiciliario (inactivo, propio cliente, 2 activas), trigger de inserción (monto negativo, doble recogida, dirección ajena, estado inicial) y cursor |
| Entrega 4 | P01 a P28 | Registro de cliente y domiciliario, rollback por código duplicado, direcciones, solicitudes, asignación, flujo de estados, incidentes, activar e inactivar domiciliarios, historial y reportes |

[Pegue aquí las capturas de MySQL Workbench de las pruebas E3-12 y P04]
