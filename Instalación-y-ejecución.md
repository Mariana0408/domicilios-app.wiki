 I# Instalación y ejecución

## Requisitos

- Java JDK 17 o superior
- MySQL 8 y MySQL Workbench
- Visual Studio Code con **Extension Pack for Java** y **Spring Boot Extension Pack** (o IntelliJ IDEA)
- Postman (aplicación de escritorio)

## Pasos

1. **Clonar el repositorio:** en VS Code, *Clone Repository* y pegar la URL del repositorio. Abrir la carpeta `domicilios-app`, la que contiene `pom.xml`.
2. **Crear la base de datos:** en MySQL Workbench ejecutar completos, en orden, `base-de-datos/01_ProyectoIntegrador.sql`, `02_Entrega3_LenguajeProcedimental.sql` y `03_Entrega4_Backend.sql`. El archivo `04_Pruebas_Entrega3_y_4.sql` es para probar los objetos, una sentencia a la vez.
3. **Configurar la conexión:** en `src/main/resources/application.properties` poner el usuario y la contraseña de MySQL:
   ```properties
   spring.datasource.username=root
   spring.datasource.password=SU_CONTRASEÑA
   ```
   No se debe subir la contraseña real a GitHub.
4. **Ejecutar:** abrir `DomiciliosApplication.java` y dar clic en **Run**. Esperar el mensaje `Started DomiciliosApplication`.
5. **Abrir la interfaz:** http://localhost:8080

## Problemas comunes

| Mensaje | Solución |
|---|---|
| `Access denied for user 'root'` | Contraseña incorrecta en `application.properties`. Corregirla y reiniciar la aplicación |
| `Unknown database 'ProyectoIntegrador'` | Ejecutar `01_ProyectoIntegrador.sql` |
| "Faltan objetos en MySQL…" en Reportes o Historial | Ejecutar `02_…` y `03_…` |
| `Communications link failure` | MySQL está apagado |
| `Port 8080 was already in use` | Detener la otra instancia de la aplicación |
| La interfaz dice "No hay conexión con el servidor" | La aplicación Spring Boot no está corriendo |
