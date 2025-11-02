# GameInventory — Documentación del proyecto

Resumen
-------
Proyecto web Spring Boot que implementa un CRUD para gestionar una colección de juegos, con autenticación básica en memoria, subida simple de imágenes y una interfaz construida con Thymeleaf + Bootstrap. Diseñado como entrega académica: datos en memoria, plantillas en `src/main/resources/templates` y recursos estáticos en `src/main/resources/static`.

Tecnologías
----------
- Java 17
- Spring Boot 3.5.x (Web, Thymeleaf)
- Bootstrap 5 (CDN)
- BCrypt (spring-security-crypto) para hashing de contraseñas
- Thymeleaf para vistas server-side
- Maven (wrapper incluido)

Estructura principal del proyecto
-------------------------------
- src/main/java/com/example/evaluacion1_desarrolloweb
  - controller/
    - ViewController.java  — Rutas de vistas (/, /index, /login, /form-crear, /form-editar, /registro)
    - AuthController.java  — Login / Registro / Logout (usa UserService)
    - GameController.java  — Endpoints para crear/editar/ver/eliminar juegos y subir imágenes
  - service/
    - GameService.java     — Lógica CRUD en memoria para juegos
    - UserService.java     — Gestión de usuarios en memoria (BCrypt)
  - model/
    - Game.java            — Modelo juego (id, título, genero, plataforma, stock, precio, imagen)
    - User.java            — Modelo usuario (id, username, email, passwordHash, role)
  - config/
    - SecurityBeans.java   — Bean BCryptPasswordEncoder
    - DataInitializer.java — Crea usuarios iniciales (admin/user) al arrancar
- src/main/resources/templates
  - index.html, form-crear.html, form-editar.html, detalle.html, login.html, registro.html
- src/main/resources/static
  - css/styles.css
  - assets/ (imágenes subidas y fallbacks)

Arranque local (rápido)
-----------------------
Requisitos:
- JDK 17 instalado y configurado en JAVA_HOME
- Conexión a Internet para descargar dependencias la primera vez (maven wrapper)

Desde la raíz del proyecto:
- Windows PowerShell:
  .\mvnw.cmd spring-boot:run
- Linux / macOS:
  ./mvnw spring-boot:run

Accede en el navegador:
- Login: http://localhost:8080/login
- Después de iniciar sesión: http://localhost:8080/index

Credenciales iniciales (creadas por DataInitializer)
- Admin: username `admin`, password `admin123` (role = ADMIN)
- Usuario demo: username `user`, password `user123` (role = USER)

Rutas principales (vistas)
--------------------------
- GET /login            — Formulario de inicio de sesión
- POST /login           — Procesa login (guarda user en HttpSession)
- GET /registro         — Formulario de registro
- POST /registro        — Crea usuario (role=USER) y crea sesión
- GET /logout           — Cierra sesión (invalida HttpSession)

- GET /index            — Lista de juegos (requiere sesión)
- GET /form-crear       — Formulario para crear juego (requiere sesión)
- POST /juegos/guardar  — Guarda nuevo juego (multipart para imagen)
- GET /form-editar?id=  — Formulario para editar (precarga datos)
- POST /juegos/editar   — Actualiza juego existente
- POST /juegos/{id}/eliminar — Elimina juego
- GET /juegos/{id}      — Muestra detalle del juego

Modelo de datos (resumen)
-------------------------
Game
- id: Long
- titulo: String
- genero: String
- plataforma: String
- stock: Integer
- precio: Long (CLP, entero)
- imagen: String (ruta relativa, p.ej. `/assets/nombre.png`)

User
- id: Long
- username: String
- email: String
- passwordHash: String (BCrypt)
- role: String ("ADMIN" o "USER")

Detalles técnicos importantes
----------------------------
1. Persistencia
   - Actualmente el CRUD es en memoria (GameService usa `LinkedHashMap` + `AtomicLong`).
   - Los datos se pierden al reiniciar la aplicación.
   - Recomendación: integrar Spring Data JPA + H2 para persistencia entre reinicios (puedo hacerlo si lo solicitas).

2. Subida de imágenes
   - Las imágenes subidas via formulario se guardan en:
     `src/main/resources/static/assets/<timestamp>-<nombre>`
   - En la UI se referencian como `/assets/<filename>`.
   - Nota: guardar dentro del classpath funciona en desarrollo; en JAR empaquetado conviene almacenar fuera o en servicio de objetos.

3. Seguridad
   - Autenticación simple en memoria con BCrypt.
   - No se usa Spring Security completo — la autorización se controla manualmente en los controladores (comprobación de `HttpSession`).
   - Para producción: integrar Spring Security, CSRF, protección por roles y persistencia de usuarios.

4. Formato de precio (CLP)
   - El campo precio en formularios muestra formato con puntos de miles en cliente; antes de enviar se limpia a número entero (sin separadores) para el backend.

Cómo funciona el CRUD (flujo)
-----------------------------
- Crear:
  - /form-crear → completar campos + subir imagen opcional → POST /juegos/guardar → GameService.create → redirige a /index
- Leer:
  - /index muestra la lista (GameService.findAll)
  - /juegos/{id} muestra detalle
- Actualizar:
  - /form-editar?id={id} → formulario precargado → POST /juegos/editar → GameService.update
- Eliminar:
  - POST /juegos/{id}/eliminar → GameService.delete → redirige a /index

Pruebas rápidas
---------------
- Abrir /login y entrar con admin/admin123
- Ir a /form-crear y crear un juego (subir imagen opcional)
- Editar un juego desde /index usando “Editar”
- Ver un juego con “Ver”
- Eliminar con “Eliminar” (envía POST)

Errores comunes y soluciones
----------------------------
- Whitelabel Error (404 / 500):
  - 404 al pedir /form-crear: falta un controlador que devuelva la vista; ViewController ya mapea /form-crear.
  - 500 con Thymeleaf: revisar trazas; causas frecuentes: expresión `${juego.id}` cuando `juego` es null. Plantillas usan operadores seguros (`juego != null ? juego.id : ''`).
- Imagen no visible:
  - Asegurarse de reiniciar la app o limpiar caché (Ctrl+F5).
  - Verificar que la imagen exista en `src/main/resources/static/assets` y que la URL `/assets/nombre` devuelva 200.

Mejoras recomendadas (próximos pasos)
------------------------------------
- Integrar H2 + Spring Data JPA para persistencia persistente.
- Reemplazar autenticación manual por Spring Security (roles y protección de endpoints).
- Guardar imágenes fuera del JAR o en almacenamiento dedicado (S3).
- Añadir validación con `@Valid` y mostrar errores en las vistas con Thymeleaf.
- Internacionalización (i18n) y mejora de accesibilidad.

Comandos útiles
---------------
- Ejecutar:
  - Windows: `.\mvnw.cmd spring-boot:run`
  - Linux/macOS: `./mvnw spring-boot:run`
- Build:
  - `.\mvnw.cmd clean package` → genera `.jar` en `target/`
