🐳 WordPress + MariaDB con Docker Compose

Este proyecto levanta un entorno completo de WordPress utilizando MariaDB como base de datos, ideal para desarrollo o pruebas locales.
Incluye configuraciones de volúmenes persistentes y healthchecks para asegurar que ambos servicios se encuentren funcionando correctamente.

🚀 Requisitos previos

Antes de comenzar, asegúrate de tener instalado:

Docker

Docker Compose

⚙️ Configuración del proyecto

El stack consta de dos servicios principales:

1. 🗄️ Base de datos (MariaDB)
db:
  image: mariadb:11
  environment:
    - MYSQL_ROOT_PASSWORD=12345
    - MYSQL_DATABASE=wordpress
    - MYSQL_USER=wordpress
    - MYSQL_PASSWORD=wordpress123
  volumes:
    - wp_db:/var/lib/mysql
  restart: unless-stopped
  healthcheck:
    test: ["CMD-SHELL", "mariadb-admin ping -uroot -p12345 || exit 1"]
    interval: 5s
    timeout: 3s
    retries: 10


Detalles:

Usa la imagen oficial de MariaDB versión 11.

Crea automáticamente una base de datos llamada wordpress.

El usuario wordpress tendrá acceso con la contraseña wordpress123.

Los datos se guardan en el volumen wp_db para persistencia.

Incluye healthcheck para validar que la base de datos esté lista antes de que WordPress intente conectarse.

2. 🌐 WordPress
wordpress:
  image: wordpress:6-apache
  ports:
    - "8082:80"
  environment:
    - WORDPRESS_DB_TYPE=mysql
    - WORDPRESS_DB_NAME=wordpress
    - WORDPRESS_DB_USER=wordpress
    - WORDPRESS_DB_PASSWORD=wordpress123
    - WORDPRESS_DB_HOST=db
    - WORDPRESS_ADMIN_USERNAME=admin
    - WORDPRESS_ADMIN_PASSWORD=admin123
    - WORDPRESS_DOMAIN=localhost
  volumes:
    - wp_file:/mnt/data
  restart: unless-stopped
  healthcheck:
    test: ["CMD-SHELL", "curl -f http://localhost:80 || exit 1"]
    interval: 5s
    timeout: 3s
    retries: 10


Detalles:

Usa la imagen oficial wordpress:6-apache.

Expone el sitio en el puerto 8082 → accede desde: http://localhost:8082

Configura la conexión con el servicio db.

Define credenciales para el administrador (admin / admin123).

Monta el volumen wp_file para persistir los archivos de WordPress.

Incluye un healthcheck básico para verificar disponibilidad HTTP.

💾 Volúmenes
volumes:
  wp_db:
  wp_file:


Estos volúmenes permiten que:

Los datos de la base de datos (wp_db) no se pierdan al reiniciar los contenedores.

Los archivos del sitio (wp_file) permanezcan persistentes (subidas, plugins, temas, etc).

🧠 Uso
Iniciar el entorno
docker-compose up -d


Esto descargará las imágenes (si no están presentes) y levantará los contenedores en segundo plano.

Ver los logs
docker-compose logs -f

Detener los contenedores
docker-compose down

Eliminar todo (contenedores + volúmenes)
docker-compose down -v

🧩 Acceso

Una vez que el entorno esté listo, puedes ingresar a WordPress en tu navegador:

👉 http://localhost:8082

Credenciales por defecto:

Usuario: admin

Contraseña: admin123

🩺 Verificación de estado

Puedes comprobar el estado de salud de los contenedores con:

docker ps


En la columna STATUS deberías ver algo como:

healthy (healthy)


para ambos servicios (wordpress y db).

🧱 Estructura general
project/
│
├── docker-compose.yml
└── README.md  ← este archivo

🧹 Notas

Este entorno no está pensado para producción, ya que las contraseñas son públicas y los volúmenes locales no están optimizados.

Puedes modificar las variables de entorno según tus necesidades antes de levantar los contenedores.

Evidencias: 

Elegimos idioma
![alt text](<images/WhatsApp Image 2025-11-08 at 1.57.12 PM.jpeg>)
![alt text](<images/WhatsApp Image 2025-11-08 at 1.59.40 PM.jpeg>)
![alt text](<images/WhatsApp Image 2025-11-08 at 1.59.59 PM.jpeg>)
![alt text](<images/WhatsApp Image 2025-11-08 at 2.00.24 PM.jpeg>)
![alt text](<images/WhatsApp Image 2025-11-08 at 2.01.04 PM.jpeg>)
![alt text](<images/WhatsApp Image 2025-11-08 at 2.01.15 PM.jpeg>)
![alt text](<images/WhatsApp Image 2025-11-08 at 2.13.15 PM.jpeg>)