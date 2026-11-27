Práctica: Despliegue y administración de un servidor LAMP
Alumno (Iniciales): M.S.O.O.


¿Qué significa LAMP?
LAMP es el acrónimo de un conjunto de software libre utilizado para desplegar servidores y aplicaciones web:
- L inux (sistema operativo)
- A pache (servidor web HTTP)
- M ySQL / MariaDB (sistema gestor de bases de datos)
- P HP (lenguaje de programación del lado del servidor)
Estructura del proyecto
docker-compose.yml:Define los servicios (contenedores), puertos, redes, variables de entorno y volúmenes del entorno LAMP.
sample.env:Plantilla de variables de entorno (puertos, versiones y contraseñas) que se copia como `.env`.
www:Carpeta raíz del servidor web Apache donde se alojan los archivos HTML, CSS y PHP.
bin:Contiene los `Dockerfile` y configuraciones para construir las imágenes personalizadas de los servicios.
config:Almacena los archivos de configuración de los servicios (vhost de Apache, `php.ini`, `my.cnf`, etc.).
data:Directorio local donde MySQL guarda los datos de forma persistente.
logs:Guarda los archivos de registro (logs) de actividad y errores de Apache, PHP y MySQL.
gitignore:Indica a Git qué archivos y carpetas debe ignorar para no subirlos al repositorio (como `.env`, logs o datos internos).
Despliegue y servicios activos
| Apache/PHP | Servidor web que procesa código PHP y sirve las páginas HTML. | 80 (y 443) | 8081 (y 443) |
|MySQL| Sistema gestor de bases de datos relacionales. | 3306 | 3306 |
| phpMyAdmin | Interfaz web para administrar la base de datos MySQL. | 80 (y 443) | 8082 (y 8443) |
| Redis | Base de datos en memoria para caché y almacenamiento rápido. | 6379 | 6379 |

Preguntas sobre la infraestructura
- ¿Qué diferencia hay entre imagen y contenedor? Una imagen es una plantilla inmutable que contiene el sistema base, librerías y configuración necesarias; un contenedor es una instancia en ejecución creada a partir de esa imagen.
- ¿Qué diferencia hay entre puerto interno y externo? El puerto interno es el puerto en el que escucha el servicio dentro de la red privada de Docker, mientras que el puerto externo es el puerto de la máquina anfitriona (Windows) desde el cual accedemos a ese servicio.
- ¿Por qué Apache funciona sin instalarlo directamente en Windows? Porque se ejecuta aislado dentro de un contenedor Linux gestionado por Docker Desktop (sobre WSL2), con sus propias dependencias independientes de Windows.

Comunicación entre contenedores
- ¿Por qué `database` y no `localhost`? Porque dentro del contenedor `webserver`, `localhost` apunta al propio contenedor de Apache/PHP, no al de MySQL. Docker Compose incluye un DNS interno que resuelve el nombre del servicio (`database`) a la IP del contenedor de MySQL.
- ¿Qué contenedores se comunican? El contenedor `webserver` (Apache/PHP) se comunica con el contenedor `database` (MySQL) a través de la red interna de Docker Compose.
- ¿Por qué usar variables de entorno para las credenciales? Para no escribir contraseñas en claro dentro del código fuente PHP, evitando que se filtren al subir el proyecto a GitHub y facilitando cambiarlas desde `.env`.
- ¿Qué ocurre si MySQL deja de funcionar? La conexión `new mysqli(...)` falla y `servicios.php` devuelve un error de conexión, aunque `smr.php` sigue cargando porque no depende de la base de datos.

Ciclo de vida y persistencia
- ¿Qué diferencia hay entre `stop` y `down`? `docker compose stop` solo detiene los contenedores en ejecución, pero los mantiene creados para poder arrancarlos rápidamente con `start`. En cambio, `docker compose down` detiene y elimina los contenedores y la red interna creada por Compose (respetando los volúmenes si no se usa `-v`).
- ¿Se conservan los archivos PHP y los registros de MySQL? Sí, tanto los archivos PHP como los 5 registros de la base de datos se conservan intactos tras ejecutar `down` y volver a levantar con `up -d`.
- ¿Dónde se almacenan los datos? Los archivos PHP se almacenan en la carpeta local `www/` y los datos de MySQL en la carpeta local `data/` de la máquina anfitriona.
- ¿Qué función cumple `volumes` en `docker-compose.yml`? Vincula carpetas del equipo anfitrión con rutas internas de los contenedores para garantizar que los archivos y los datos de la base de datos persistan aunque los contenedores se eliminen o recreen.
Capturas de la práctica

 1. Contenedores activos en Docker Desktop
![Contenedores activos](capturas/docker.png)

 2. Página de información del servidor (`smr.php`)
![Información del servidor](capturas/servidor.png)

 3. Tabla `servicios` en phpMyAdmin
![Base de datos MySQL](capturas/mysql.png)

 4. Directorio de servicios conectado a MySQL (`servicios.php`)
![Directorio de servicios](capturas/servicios.png)