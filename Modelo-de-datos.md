# Modelo de datos

## Universo del discurso (resumen)

- Los **establecimientos aliados** tienen código, nombre comercial, tipo (restaurante, farmacia, supermercado o tienda especializada), dirección (ubicación, barrio y comuna), teléfono y, opcionalmente, correo.
- Los **clientes** se registran con identificación, nombre completo, teléfono y correo, y pueden tener **una o varias direcciones de entrega**.
- Los **domiciliarios** tienen código único, identificación, nombre, teléfono, correo, medio de transporte y estado (activo o inactivo).
- Cada **solicitud** pertenece a un cliente, tiene una única dirección de entrega (que debe ser del mismo cliente) y un único lugar de recogida (un establecimiento aliado **o** una dirección externa, nunca ambos). Puede quedar sin domiciliario un tiempo; cuando se asigna, se registra la fecha y la hora.
- Una solicitud puede tener **ninguno, uno o varios incidentes**.

## Modelo entidad-relación (MER)

<img width="2359" height="1148" alt="bd1" src="https://github.com/user-attachments/assets/4a5d4cbf-8a5f-45f3-b81c-1d8659226612" />

## Modelo relacional (MR)

<img width="2261" height="821" alt="bd2" src="https://github.com/user-attachments/assets/91399cfc-a4ab-4c7a-bc71-b157eb1ddd4a" />


## Tablas

<img width="658" height="117" alt="bd7" src="https://github.com/user-attachments/assets/3879fde0-efe7-4371-bd97-a521179f3977" />
<img width="160" height="228" alt="bd6" src="https://github.com/user-attachments/assets/54284215-15d9-414f-8a35-0240691bce76" />
<img width="658" height="91" alt="bd5" src="https://github.com/user-attachments/assets/937d7d8d-f5fe-4a57-b48f-5b48410cdd28" />
<img width="658" height="205" alt="bd4" src="https://github.com/user-attachments/assets/cb8ae959-d01a-430a-9699-7683865ac7ba" />
<img width="658" height="287" alt="bd3" src="https://github.com/user-attachments/assets/a89926b9-019d-4b70-b3db-8bbedd3e3748" />

La base de datos `ProyectoIntegrador` tiene **18 tablas**.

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
| Una solicitud tiene un único lugar de recogida: establecimiento **o** dirección externa | Backend (`SolicitudController`) |
| La dirección de entrega debe pertenecer al cliente de la solicitud | Backend (`SolicitudController`) |
| Al asignar un domiciliario se registran la fecha y la hora de asignación | Backend (`/asignar`) |
| Solo se asignan domiciliarios activos | Backend (`/asignar`) |
| El estado avanza Creada → Asignada → En curso → Finalizada, o Cancelada antes de finalizar | Backend (`/estado`) |
| Un incidente no puede ser anterior a la creación de la solicitud | Backend (`IncidenteController`) |
| No se borran registros que tienen datos relacionados | MySQL (llaves foráneas) |
