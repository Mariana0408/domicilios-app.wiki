# Sistema de gestión de operaciones de domicilios · Cali

**Proyecto Integrador · Bases de Datos 1 · Universidad Autónoma de Occidente**

Sistema para organizar y controlar la información de los establecimientos aliados, los clientes, los domiciliarios, las solicitudes de domicilio y los incidentes que se atienden diariamente en Cali.

## Integrantes

| Nombre | Código | Usuario de GitHub |
|---|---|---|
| [COMPLETAR] | [COMPLETAR] | [COMPLETAR] |
| [COMPLETAR] | [COMPLETAR] | [COMPLETAR] |
| [COMPLETAR] | [COMPLETAR] | [COMPLETAR] |

## Tecnologías

| Capa | Tecnología |
|---|---|
| Base de datos | MySQL 8 |
| Backend | Java 17 · Spring Boot 3.3 (Spring Web + Spring JDBC) |
| Interfaz gráfica | HTML, CSS y JavaScript servidos por Spring Boot |
| Pruebas | Postman (colección con 39 peticiones y 63 verificaciones) |
| Control de versiones y documentación | GitHub y GitHub Wiki |

## Arquitectura general

```
Interfaz web (navegador)  →  API REST (Spring Boot)  →  MySQL (ProyectoIntegrador)
       index.html / app.js       /api/solicitudes, ...       18 tablas
                                       ↑
                                Postman (pruebas)
```

## Entregas

| Entrega | Contenido | Página |
|---|---|---|
| 1 | Modelado de la base de datos (MER y MR) | [[Modelo de datos]] |
| 2 | Script SQL y consultas | [[Base de datos SQL y consultas]] |
| 3 | Objetos procedimentales | [[Objetos procedimentales]] |
| 4 | Backend, interfaz, pruebas y documentación | [[Backend y API REST]] · [[Interfaz gráfica]] · [[Pruebas con Postman]] |

## Estructura del repositorio

```
domicilios-app/
├── base-de-datos/ProyectoIntegrador.sql   script de creación, datos y consultas
├── postman/                               colección de pruebas
├── src/main/java/co/edu/uao/domicilios/   backend Spring Boot
├── src/main/resources/static/             interfaz gráfica
├── src/main/resources/application.properties   conexión a MySQL
└── README.md
```
