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