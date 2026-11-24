# Sistema de gestión de operaciones de domicilios · Cali

**Proyecto Integrador · Bases de Datos 1 · Universidad Autónoma de Occidente**

Sistema para organizar y controlar la información de los establecimientos aliados, los clientes, los domiciliarios, las solicitudes de domicilio y los incidentes que se atienden diariamente en Cali.

## Integrantes

| Nombre | Usuario de GitHub |
|---|---|
| Daniela Cabrera Ospina |
| Laura Elena Correa Duque | 
| Mariana Vivero Aristizabal |
| Mariana Pineda Yacup |

## Tecnologías

| Capa | Tecnología |
|---|---|
| Base de datos | MySQL 8 (tablas, triggers, funciones, procedimientos, cursor y vistas) |
| Backend | Java 17 · Spring Boot 3.3 (Spring Web + Spring JDBC) |
| Interfaz gráfica | HTML, CSS y JavaScript servidos por Spring Boot |
| Pruebas | Postman (61 peticiones y 106 verificaciones) y pruebas SQL en MySQL Workbench |
| Control de versiones y documentación | GitHub y GitHub Wiki |

## Arquitectura general

```
Interfaz web (navegador)  →  API REST (Spring Boot)  →  MySQL (ProyectoIntegrador)
       index.html / app.js       /api/solicitudes, ...       15 tablas + AuditoriaSolicitud
                                       ↑
                                Postman (pruebas)
```

## Entregas

| Entrega | Contenido | Página |
|---|---|---|
| 1 | Modelado de la base de datos (MER y MR) | [[Modelo de datos]] |
| 2 | Script SQL y consultas | [[Base de datos SQL y consultas]] |
| 3 | Objetos procedimentales | [[Objetos procedimentales]] |
| 4 | Backend, interfaz, pruebas y documentación | [[Backend y API REST]] · [[Interfaz Gráfica]] · [[Pruebas con Postman]] |

## Estructura del repositorio

```
domicilios-app/
├── base-de-datos/                         scripts SQL 01 a 04 (tablas, Entrega 3, Entrega 4 y pruebas)
├── postman/                               colección de pruebas
├── src/main/java/co/edu/uao/domicilios/   backend Spring Boot
├── src/main/resources/static/             interfaz gráfica
├── src/main/resources/application.properties   conexión a MySQL
└── README.md
```
