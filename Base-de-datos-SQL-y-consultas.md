# Base de datos SQL y consultas

Scripts en la carpeta `base-de-datos` del repositorio:

| # | Archivo | Contenido | Cómo se ejecuta |
|---|---|---|---|
| 1 | `01_ProyectoIntegrador.sql` | Base de datos, 15 tablas, datos de prueba y consultas | Completo |
| 2 | `02_Entrega3_LenguajeProcedimental.sql` | Objetos procedimentales de la Entrega 3 | Completo |
| 3 | `03_Entrega4_Backend.sql` | Auditoría, triggers de reglas, procedimientos de operación y vistas | Completo |
| 4 | `04_Pruebas_Entrega3_y_4.sql` | Pruebas de los objetos de las Entregas 3 y 4 | Una por una |

Ver [[Objetos procedimentales]] para el detalle de los scripts 2 a 4.

## Organización del script 01

1. `CREATE DATABASE ProyectoIntegrador`
2. Creación de las 15 tablas con sus llaves primarias, foráneas, `NOT NULL` y `UNIQUE`
3. Datos de prueba
4. Consultas

## Datos de prueba

| Tabla | Registros |
|---|---|
| Comuna | 12 |
| Barrio | 22 |
| Usuario | 20 |
| Cliente | 12 |
| Domiciliario | 10 (8 activos y 2 inactivos; 2 también son clientes) |
| Direccion | 16 |
| Establecimiento | 12 |
| Solicitud | 20 (en los 5 estados; 3 con recogida externa) |
| Incidente | 15 |

## Consultas

| Tipo | Ejemplo en el script | Qué muestra |
|---|---|---|
| `INNER JOIN` | Domiciliario + Usuario | Datos personales de cada domiciliario |
| `INNER JOIN` con 3 tablas | Domiciliario + Cliente + Usuario | Usuarios que son cliente y domiciliario a la vez |
| `LEFT JOIN` | Domiciliario + Solicitud | Domiciliarios sin solicitudes (los dos inactivos) |
| `RIGHT JOIN` | Solicitud + EstadoSolicitud | Todos los estados, aunque no tengan solicitudes |
| `COUNT` y `GROUP BY` | Solicitudes por estado | Cantidad de solicitudes en cada estado |
| `MAX` y `MIN` | `montoTotal` | Monto mayor y menor |
| `WHERE` con `AND` y `OR` | Monto y estado o método de pago | Filtros combinados |
| `LIKE` | `nombreComercial LIKE '%Farmacia%'` | Establecimientos que son farmacias |
| `ORDER BY` | Monto ascendente y descendente | Solicitudes ordenadas |
| Subconsulta con `IN` | Clientes con solicitudes de más de $100.000 | |
| Subconsulta escalar | Solicitud con el monto máximo | |
| `EXISTS` | Clientes que tienen solicitudes | Equivalente a `IN`, evaluado por cada fila |
| Varias tablas + filtro + orden | Solicitud + Establecimiento + Estado + Método de pago | Reporte de solicitudes electrónicas de más de $50.000 |

## Consultas que usa el backend

Cada pestaña de la interfaz ejecuta una consulta con `JOIN` para mostrar nombres en lugar de códigos. Ejemplo, el listado de solicitudes:

```sql
SELECT s.numeroSolicitud, s.descripcion, s.montoTotal,
       CONCAT(uc.nombre, ' ', uc.apellido_Paterno) AS nombreCliente,
       COALESCE(e.nombreComercial, s.direccionRecogidaExterna) AS lugarRecogida,
       CONCAT(ud.nombre, ' ', ud.apellido_Paterno) AS nombreDomiciliario,
       es.nombreEstadoSolicitud
FROM Solicitud s
INNER JOIN Usuario uc ON uc.numeroIdentificacion = s.idCliente
INNER JOIN Direccion d ON d.idDireccion = s.idDireccion
LEFT JOIN Establecimiento e ON e.idEstablecimiento = s.idEstablecimiento
LEFT JOIN Usuario ud ON ud.numeroIdentificacion = s.idDomiciliario
INNER JOIN EstadoSolicitud es ON es.idEstadoSolicitud = s.idEstadoSolicitud;
```

Se usa `LEFT JOIN` para el establecimiento y el domiciliario porque pueden ser `NULL`: una solicitud con recogida externa no tiene establecimiento, y una solicitud recién creada no tiene domiciliario.