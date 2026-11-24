# Pruebas con Postman

Colección: `postman/Domicilios.postman_collection.json` (carpeta `domicilios-app` del repositorio)

**61 peticiones · 106 verificaciones automáticas · 9 carpetas**

**Resultado: 106 verificaciones aprobadas, 0 fallidas (duración aproximada: 7 segundos).**

[Pegue aquí la captura del resumen del Runner]

## Cómo ejecutarlas

1. MySQL con los scripts `01`, `02` y `03` ejecutados.
2. Ejecutar la aplicación Spring Boot.
3. En Postman: **Import** → seleccionar el archivo de la colección.
4. Clic derecho sobre la colección → **Run** → **Start run**.

La colección crea sus propios datos de prueba (cliente `1000000099`, domiciliario activo `1000000098`, domiciliario inactivo `1000000097`, un establecimiento, una dirección y tres solicitudes) y al final los elimina. Así se puede ejecutar varias veces sin dañar la base de datos.

Cada petición tiene *tests* que verifican el código de respuesta y, cuando aplica, el contenido: por ejemplo, que la solicitud quede en estado Creada, que el historial tenga 4 movimientos o que el reporte del cliente sume $45.000.

## Casos de prueba

### 1. Catálogos
| Caso | Esperado |
|---|---|
| Listar catálogos | 200 |

### 2. Clientes
| Caso | Esperado | Qué valida |
|---|---|---|
| Crear cliente | 201 | Inserción en Usuario + Cliente |
| Cliente duplicado | 409 | Llave primaria |
| Cliente sin nombre | 400 | Campo obligatorio |
| Actualizar teléfono | 200 | UPDATE |
| Listar clientes | 200 | Consulta con JOIN |
| Cliente inexistente | 404 | Registro no encontrado |

### 3. Direcciones
| Caso | Esperado | Qué valida |
|---|---|---|
| Crear dirección | 201 | Inserción |
| Barrio inexistente | 409 | Llave foránea |
| Direcciones de un cliente | 200 | Filtro |

### 4. Domiciliarios y establecimientos
| Caso | Esperado |
|---|---|
| Crear domiciliario (código automático) | 201 |
| Crear domiciliario inactivo | 201 |
| Crear establecimiento | 201 |
| Listar domiciliarios (con solicitudes activas) | 200 |

### 5. Solicitudes: reglas de negocio
| Caso | Esperado | Regla |
|---|---|---|
| Crear desde establecimiento | 201 | Estado inicial Creada |
| Crear con recogida externa | 201 | Recogida externa |
| Crear tercera solicitud | 201 | |
| Establecimiento **y** dirección externa | 400 | Único lugar de recogida |
| Sin lugar de recogida | 400 | Único lugar de recogida |
| Dirección de otro cliente | 400 | Dirección del cliente |
| Monto negativo | 400 | Monto mayor que 0 |
| Monto en cero | 400 | Monto mayor que 0 |
| En curso sin domiciliario | 400 | Flujo de estados |
| Asignar domiciliario inactivo | 400 | Solo activos |
| Asignar domiciliario | 200 | Estado Asignada y fecha/hora de asignación |
| Asignar el mismo domiciliario a otra solicitud | 200 | Queda con 2 activas |
| Domiciliario con 2 solicitudes activas | 400 | Máximo 2 activas |
| Inactivar domiciliario con solicitudes activas | 400 | No inactivar con activas |
| Finalizar sin pasar por En curso | 400 | Flujo de estados |
| Pasar a En curso | 200 | Flujo de estados |

### 6. Incidentes
| Caso | Esperado | Regla |
|---|---|---|
| Incidente en solicitud sin domiciliario | 400 | Incidente con domiciliario |
| Registrar incidente | 201 | Fecha y hora actuales |
| Incidente anterior a la solicitud | 400 | Validación de fecha |
| Incidentes de la solicitud | 200 | Filtro |
| Finalizar solicitud | 200 | Flujo de estados |
| Cambiar estado de una finalizada | 400 | Estados finales |
| Cancelar la solicitud externa | 200 | Cancelación |

### 7. Integridad referencial
| Caso | Esperado |
|---|---|
| Eliminar cliente con direcciones y solicitudes | 409 |
| Eliminar establecimiento con solicitudes | 409 |

### 8. Reportes y auditoría (requiere scripts 02 y 03)
| Caso | Esperado | Objeto de MySQL |
|---|---|---|
| Historial de la solicitud | 200, 4 movimientos | Triggers de auditoría + `sp_historial_solicitud` |
| Historial de la solicitud externa | 200, 3 movimientos | Triggers de auditoría |
| Solicitudes por fecha | 200 | `sp_solicitudes_por_fecha` |
| Fecha con formato inválido | 400 | Validación del backend |
| Resumen del domiciliario de prueba | 200, 2 solicitudes, $45.000 | `sp_resumen_domiciliario` |
| Domiciliario inexistente | 400 | `SIGNAL` del procedimiento |
| Desempeño de domiciliarios | 200 | Cursor |
| Domiciliarios disponibles | 200 | `vw_domiciliarios_disponibles` |
| Resumen por cliente | 200, 3 solicitudes, $45.000 | `vw_resumen_clientes` |
| Reporte por establecimiento | 200, 2 solicitudes | `sp_reporte_establecimientos` |
| Rango de fechas invertido | 400 | `SIGNAL` del procedimiento |
| Detalle de solicitudes | 200 | `vw_solicitudes_detalle` |
| Auditoría general | 200 | `AuditoriaSolicitud` |

### 9. Limpieza
Elimina las tres solicitudes (con sus incidentes e historial), la dirección, el cliente, los dos domiciliarios y el establecimiento de prueba, y verifica que la solicitud ya no existe (404).

## Pruebas SQL en MySQL Workbench

Además de Postman, el archivo `base-de-datos/04_Pruebas_Entrega3_y_4.sql` prueba directamente en MySQL los objetos de las Entregas 3 y 4 (pruebas E3-01 a E3-21 y P01 a P28). Ver [[Objetos procedimentales]].