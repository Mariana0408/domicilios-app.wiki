# Modelo de datos

## Universo del discurso (resumen)

- Los **establecimientos aliados** tienen código, nombre comercial, tipo (restaurante, farmacia, supermercado o tienda especializada), dirección (ubicación, barrio y comuna), teléfono y, opcionalmente, correo.
- Los **clientes** se registran con identificación, nombre completo, teléfono y correo, y pueden tener **una o varias direcciones de entrega**.
- Los **domiciliarios** tienen código único, identificación, nombre, teléfono, correo, medio de transporte y estado (activo o inactivo).
- Cada **solicitud** pertenece a un cliente, tiene una única dirección de entrega (que debe ser del mismo cliente) y un único lugar de recogida (un establecimiento aliado **o** una dirección externa, nunca ambos). Puede quedar sin domiciliario un tiempo; cuando se asigna, se registra la fecha y la hora.
- Una solicitud puede tener **ninguno, uno o varios incidentes**.

## Modelo entidad-relación (MER)

[Pegue aquí la imagen del MER]

## Modelo relacional (MR)

[Pegue aquí la imagen del modelo relacional]

## Tablas

La base de datos `ProyectoIntegrador` tiene **15 tablas** en el modelo (7 principales, 2 geográficas y 6 catálogos). En la Entrega 4 se agregó la tabla de apoyo `AuditoriaSolicitud`, que guarda el historial de cada solicitud.

### Tablas principales

| Tabla | Llave primaria | Descripción |
|---|---|---|
| `Usuario` | `numeroIdentificacion` | Datos personales comunes de clientes y domiciliarios |
| `Cliente` | `idCliente` (FK a Usuario) | Subtipo de Usuario que solicita domicilios |
| `Domiciliario` | `idDomiciliario` (FK a Usuario) | Subtipo de Usuario que atiende domicilios. `codigoUnico` es UNIQUE |
| `Direccion` | `idDireccion` | Direcciones de entrega de cada cliente |
| `Establecimiento` | `idEstablecimiento` | Establecimientos aliados |
| `Solicitud` | `numeroSolicitud` | Solicitudes de domicilio |
| `Incidente` | `codigoIncidente` | Incidentes ocurridos durante una solicitud |

### Tablas geográficas

| Tabla | Descripción |
|---|---|
| `Comuna` | Comunas de Cali |
| `Barrio` | Barrios, cada uno pertenece a una comuna |

### Tablas catálogo

| Tabla | Valores |
|---|---|
| `TipoEstablecimiento` | Restaurante, Farmacia, Supermercado, Tienda especializada |
| `MetodoPago` | Efectivo, Electrónico |
| `EstadoSolicitud` | Creada, Asignada, En curso, Finalizada, Cancelada |
| `EstadoDomiciliario` | Activo, Inactivo |
| `MedioTransporte` | Bicicleta, Motocicleta, Automóvil |
| `TipoIncidente` | Retraso, Dirección incorrecta, Cliente no responde, Establecimiento no entrega |

## Relaciones principales

| Relación | Cardinalidad | Implementación |
|---|---|---|
| Usuario – Cliente / Domiciliario | 1 : 0..1 (especialización solapada) | La PK del subtipo es FK a `Usuario`. Una persona puede ser cliente y domiciliario a la vez |
| Cliente – Direccion | 1 : 1..* | `Direccion.idCliente` |
| Comuna – Barrio | 1 : * | `Barrio.idComuna` |
| Barrio – Direccion / Establecimiento | 1 : * | `idBarrio` |
| Cliente – Solicitud | 1 : * | `Solicitud.idCliente` |
| Direccion – Solicitud | 1 : * | `Solicitud.idDireccion` |
| Establecimiento – Solicitud | 0..1 : * | `Solicitud.idEstablecimiento` admite NULL |
| Domiciliario – Solicitud | 0..1 : * | `Solicitud.idDomiciliario` admite NULL mientras no se asigna |
| Solicitud – Incidente | 1 : 0..* | `Incidente.numeroSolicitud` |

## Normalización

- **1FN:** todos los atributos son atómicos. El nombre completo se separa en `nombre`, `apellido_Paterno` y `apellido_Materno`, y las direcciones múltiples del cliente se llevan a la tabla `Direccion`.
- **2FN:** todas las llaves primarias son simples, así que no hay dependencias parciales.
- **3FN:** barrio y comuna se separan (la comuna depende del barrio), y los valores repetidos (tipos, estados, métodos y medios) pasan a tablas catálogo.

## Reglas de negocio

| Regla | Dónde se garantiza |
|---|---|
| Una solicitud tiene un único lugar de recogida: establecimiento **o** dirección externa | Trigger `trg_validar_solicitud_insert` y backend |
| La dirección de entrega debe pertenecer al cliente de la solicitud | Trigger `trg_validar_solicitud_insert` y backend |
| El monto debe ser mayor que 0 y toda solicitud nueva queda Creada y sin domiciliario | Trigger `trg_validar_solicitud_insert` y backend |
| Solo se asignan domiciliarios activos, que no sean el mismo cliente y con menos de 2 solicitudes activas | Trigger `trg_validar_domiciliario` y backend |
| El estado avanza Creada → Asignada → En curso → Finalizada, o Cancelada antes de finalizar | Trigger `trg_flujo_estado_solicitud` y backend |
| Al asignar un domiciliario se registran la fecha y la hora de asignación | Trigger `trg_flujo_estado_solicitud` y backend |
| Un incidente solo se registra en solicitudes con domiciliario y no puede ser anterior a la solicitud | Trigger `trg_validar_incidente` y backend |
| No se puede inactivar un domiciliario con solicitudes activas | Trigger `trg_validar_inactivar_domiciliario` y backend |
| No se borran registros que tienen datos relacionados | MySQL (llaves foráneas) |
