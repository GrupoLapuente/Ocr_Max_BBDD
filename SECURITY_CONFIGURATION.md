# Configuración segura

La aplicación necesita estas variables de entorno para arrancar:

- `SPRING_DATASOURCE_URL`: URL JDBC completa de la base de datos.
- `SPRING_DATASOURCE_USERNAME`: usuario de la base de datos.
- `SPRING_DATASOURCE_PASSWORD`: contraseña de la base de datos.

No guardes valores reales en este repositorio. Configúralos en el entorno de despliegue o en su gestor de secretos.

La contraseña que anteriormente aparecía en `application.properties` debe rotarse en la base de datos. Eliminarla de la versión actual del archivo no la elimina del historial de Git.
