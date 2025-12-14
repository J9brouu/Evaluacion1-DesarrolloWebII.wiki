# GameInventory — Guía completa (Wiki)

## 1. Resumen del proyecto
Aplicación web Java (Spring Boot + Thymeleaf + JPA) para gestionar juegos, usuarios y pedidos. Incluye autenticación por email, roles (`admin`, `user`), CRUD de juegos, flujo de pedidos con control de stock y vistas Thymeleaf.

## 2. Arquitectura y stack
- Java 17, Spring Boot MVC, Spring Data JPA, Thymeleaf.
- Maven Wrapper (`mvnw`, `mvnw.cmd`).
- Capas: `controller`, `service`/`service.impl`, `dao` (Spring Data JPA), `entity`, plantillas en `src/main/resources/templates` y estáticos en `src/main/resources/static`.

## 3. Prerrequisitos
- JDK 17.
- Maven (opcional: se incluye wrapper).
- Base de datos MySQL/TiDB accesible por JDBC con permisos de CREATE/INSERT/UPDATE/DELETE.

## 4. Configuración de base de datos (TiDB/MySQL)
Variables de entorno recomendadas (evitar contraseñas en el repo):

```
SPRING_DATASOURCE_URL=jdbc:mysql://<host>:<port>/<db>?sslMode=VERIFY_IDENTITY
SPRING_DATASOURCE_USERNAME=<user>
SPRING_DATASOURCE_PASSWORD=<password>
SPRING_JPA_HIBERNATE_DDL_AUTO=update
SPRING_JPA_DATABASE_PLATFORM=org.hibernate.dialect.MySQLDialect
SERVER_PORT=8081
```

Notas TiDB:
- Para pruebas, `sslMode=VERIFY_CA` puede ser más flexible; en producción usar `VERIFY_IDENTITY` con CA instalada.
- Asegura que el esquema `<db>` exista y coincide con la URL.

## 5. Semilla de datos con `import.sql`
Para ejecutar automáticamente `src/main/resources/import.sql` al iniciar:

```
spring.sql.init.mode=always
spring.jpa.defer-datasource-initialization=true
```

Diagnóstico si no inserta datos:
- Revisa logs `org.hibernate.SQL=debug` para ver si se ejecutan los INSERT.
- Confirma permisos INSERT del usuario y que el schema de la URL es el correcto.
- Verifica que `ddl-auto` no está creando el schema en otro nombre.

## 6. Ejecución (Windows / PowerShell)
```
# compilar sin tests
./mvnw.cmd -DskipTests package

# ejecutar en modo desarrollo
./mvnw.cmd spring-boot:run

# o con el JAR ya construido
java -jar target/evaluacion1-desarrolloweb-0.0.1-SNAPSHOT.jar
```
Abrir: http://localhost:8081 (ajustable con `SERVER_PORT`).

## 7. Endpoints principales
- Auth/UI: `/`, `/login`, `/registro`, `/index`.
- Juegos: `/juegos/{id}`, `/juegos/guardar`, `/juegos/editar`, `/juegos/eliminar/{id}`.
- Pedidos: `/pedidos/crear`, `/pedidos/save`, `/pedidos/mis`, `/pedidos/listar`, `/pedidos/{id}/delete`.
- Usuarios: `/user/profile`, `/user/update`, `/user/list`, `/user/{id}` (GET), `/user/{id}/delete`, `/user/delete`.
- APIs JSON: `/user/json`, `/pedidos/json`.

## 8. Modelo de datos (resumen)
- `Usuarios`: id, nombre, email, password, rol.
- `Juegos`: id, título, descripción, precio, stock, imagen.
- `Pedidos`: id, usuario, juego, cantidad, total, fecha.
- `Roles`: referencia para permisos (admin/user).

## 9. Roles y seguridad
- `admin`: gestiona juegos y usuarios; ve todos los pedidos.
- `user`: crea pedidos, gestiona su perfil y pedidos propios.
- Contraseñas aún en texto plano → pendiente migrar a BCrypt (`BCryptPasswordEncoder`).
- Si activas Spring Security completa, añade token CSRF a formularios.

## 10. Pruebas y comprobaciones rápidas
- [ ] Variables de entorno de DB configuradas y probadas.
- [ ] `import.sql` cargó datos en tu entorno.
- [ ] Registro y login verificados.
- [ ] CRUD de juegos probado (admin).
- [ ] Creación de pedido reduce stock y lista en `/pedidos/mis`.
- [ ] Perfil y edición de usuario.
- [ ] Migración de contraseñas a BCrypt implementada.

## 11. Problemas frecuentes y soluciones
- No se insertan datos de `import.sql`: habilitar propiedades de inicialización y revisar permisos/esquema.
- Errores de certificado con TiDB: usar `sslMode=VERIFY_CA` en pruebas o instalar CA para `VERIFY_IDENTITY`.
- Puerto ocupado: cambiar `server.port` o `SERVER_PORT`.
- 404 en POST: revisar `th:action` y que exista el mapping en el controlador.

## 12. Estructura de carpetas útil
- Código: `src/main/java/com/example/evaluacion1_desarrolloweb/...`
- Vistas: `src/main/resources/templates` (subcarpetas `pedido/`, `user/`).
- Estáticos: `src/main/resources/static` y `assets`.
- Configuración: `src/main/resources/application.properties`, `src/main/resources/import.sql`.

## 13. Siguientes pasos sugeridos
- Migrar contraseñas a BCrypt y limpiar contraseñas en texto plano.
- Añadir tests (p. ej., controladores de usuario y pedidos con Spring Boot Test).
- Documentar credenciales de prueba en entorno seguro (no en el repo).
- Opcional: contenerizar con Docker y perfilar para despliegue en la nube.

