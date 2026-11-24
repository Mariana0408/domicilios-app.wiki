# Pruebas con Postman

Colección: [`postman/Domicilios.postman_collection.json`](../tree/main/postman)

## Resultado

**39 peticiones · 63 verificaciones · 63 aprobadas · 0 fallidas**


## Cómo ejecutarlas

1. Ejecutar la aplicación Spring Boot.
2. En Postman: **Import** → seleccionar el archivo de la colección.
3. Clic derecho sobre la colección → **Run** → **Start run**.

La colección crea sus propios datos de prueba (cliente `1000000099`, domiciliario `1000000098`, un establecimiento, una dirección y dos solicitudes) y al final los elimina, así que se puede ejecutar varias veces sin dañar la base de datos.

## Casos de prueba

| # | Caso | Esperado | Qué valida |
|---|---|---|---|
| 1 | Listar catálogos | 200 | Lectura de las tablas catálogo |
| 2 | Crear cliente | 201 | Inserción en Usuario + Cliente |
| 3 | Crear cliente duplicado | 409 | Llave primaria |
| 4 | Crear cliente sin nombre | 400 | Campo obligatorio |
| 5 | Actualizar teléfono del cliente | 200 | UPDATE |
| 6 | Listar clientes | 200 | Consulta con JOIN |
| 7 | Buscar cliente inexistente | 404 | Manejo de registro no encontrado |
| 8 | Crear dirección del cliente | 201 | Inserción |
| 9 | Crear dirección con barrio inexistente | 409 | Llave foránea |
| 10 | Direcciones de un cliente | 200 | Filtro por cliente |
| 11 | Crear domiciliario | 201 | Código único generado automáticamente |
| 12 | Crear establecimiento | 201 | Inserción |
| 13 | Listar domiciliarios | 200 | Consulta con JOIN |
| 14 | Crear solicitud desde establecimiento | 201 | Estado inicial Creada |
| 15 | Crear solicitud con recogida externa | 201 | Recogida externa |
| 16 | Establecimiento **y** dirección externa | 400 | Regla: único lugar de recogida |
| 17 | Sin lugar de recogida | 400 | Regla: único lugar de recogida |
| 18 | Dirección de otro cliente | 400 | Regla: dirección del cliente |
| 19 | Monto negativo | 400 | Validación de datos |
| 20 | Pasar a En curso sin domiciliario | 400 | Flujo de estados |
| 21 | Asignar domiciliario inactivo | 400 | Solo domiciliarios activos |
| 22 | Asignar domiciliario | 200 | Estado Asignada y fecha/hora de asignación |
| 23 | Finalizar sin pasar por En curso | 400 | Flujo de estados |
| 24 | Pasar a En curso | 200 | Flujo de estados |
| 25 | Registrar incidente | 201 | Fecha y hora actuales |
| 26 | Incidente anterior a la solicitud | 400 | Validación de fecha |
| 27 | Incidentes de la solicitud | 200 | Filtro por solicitud |
| 28 | Finalizar solicitud | 200 | Flujo de estados |
| 29 | Cambiar estado de una finalizada | 400 | Flujo de estados |
| 30 | Cancelar la solicitud externa | 200 | Cancelación |
| 31 | Eliminar cliente con solicitudes | 409 | Integridad referencial |
| 32 | Eliminar establecimiento con solicitudes | 409 | Integridad referencial |
| 33–39 | Limpieza | 204 / 404 | Eliminación de los datos de prueba |


