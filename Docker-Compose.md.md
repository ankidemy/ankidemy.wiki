# Guía de Docker Compose para el Equipo de Desarrollo Ankidemy

## Índice

*   [Introducción](#introducción)
*   [Instalación de Docker Compose](#instalación-de-docker-compose)
*   [Estructura del Proyecto](#estructura-del-proyecto)
*   [Configuración de Servicios](#configuración-de-servicios)
*   [Entorno de Desarrollo](#entorno-de-desarrollo)
*   [Entorno de Producción](#entorno-de-producción)
*   [Comandos de Makefile](#comandos-de-makefile)
*   [Comandos Útiles de Docker Compose](#comandos-útiles-de-docker-compose)
*   [Integración con VS Code DevContainers](#integración-con-vs-code-devcontainers)
*   [Resolución de Problemas Comunes](#resolución-de-problemas-comunes)

## Introducción

Docker Compose es una herramienta para definir y gestionar aplicaciones multi-contenedor. Nos permite desplegar todos los componentes de nuestra aplicación (cliente, servidor, base de datos, etc.) de manera consistente y reproducible a través de un archivo de configuración YAML.

En Ankidemy, utilizamos Docker Compose para garantizar que todos los miembros del equipo trabajen en un entorno idéntico, evitando problemas como "funciona en mi máquina". Además, facilita enormemente la transición entre entornos de desarrollo y producción.

## Instalación de Docker Compose

Para instalar Docker Compose, sigue la [guía oficial de instalación](https://docs.docker.com/compose/install/).

**Nota para usuarios de Linux:** Para evitar tener que usar `sudo` con cada comando de Docker, agrega tu usuario al grupo docker:

```
sudo usermod -aG docker $USER
```

Cierra la sesión y vuelve a iniciarla para que los cambios surtan efecto.

Para gestionar el daemon de Docker:

```
# Iniciar Docker
sudo systemctl start docker

# Detener Docker
sudo systemctl stop docker && systemctl stop docker.socket
```

## Estructura del Proyecto

Nuestro proyecto tiene la siguiente estructura de directorios:

```
.
├── client                 # Frontend (Next.js)
│   ├── Dockerfile
│   ├── .dockerignore
│   ├── next.config.js
│   ├── package.json
│   └── pages
├── db                     # Base de datos
│   ├── Dockerfile
│   └── init-scripts
├── docker-compose.dev.yml # Configuración de desarrollo
├── docker-compose.yml     # Configuración de producción
├── .env                   # Variables de entorno
├── Makefile               # Comandos automatizados
├── nginx                  # Servidor proxy
│   ├── Dockerfile
│   └── nginx.conf
└── server                 # Backend (Go)
    ├── Dockerfile
    ├── go.mod
    └── main.go
```

## Configuración de Servicios

### Archivos YAML para el Despliegue

En nuestro proyecto utilizamos dos archivos principales para configurar los entornos:

1.  **docker-compose.yml**: Configuración para el entorno de producción
2.  **docker-compose.dev.yml**: Configuración para el entorno de desarrollo

### Explicación de Servicios

#### Cliente (Next.js)

El servicio `client` está basado en Next.js y se encarga de la interfaz de usuario. En el entorno de desarrollo, se despliega con hot-reloading habilitado para que los cambios en el código se reflejen inmediatamente sin necesidad de reiniciar el contenedor.

```
# Ejemplo de configuración del cliente en docker-compose.dev.yml
client:
  build:
    context: ./client
    dockerfile: Dockerfile
  volumes:
    - ./client:/app
    - /app/node_modules
  ports:
    - "3000:3000"
  environment:
    - NODE_ENV=development
    - API_URL=http://server:5000
```

#### Servidor (Go)

El servicio `server` implementa nuestra API REST en Go. Se comunica con la base de datos y expone endpoints para que el cliente pueda interactuar con ellos.

```
# Ejemplo de configuración del servidor en docker-compose.dev.yml
server:
  build:
    context: ./server
    dockerfile: Dockerfile
  volumes:
    - ./server:/app
  ports:
    - "5000:5000"
  environment:
    - DB_HOST=db
    - DB_PORT=5432
    - DB_USER=postgres
    - DB_PASSWORD=postgres
    - DB_NAME=ankidemy
  depends_on:
    - db
```

#### Base de Datos (PostgreSQL)

El servicio `db` proporciona una base de datos PostgreSQL para almacenar datos de la aplicación. Los scripts de inicialización en `db/init-scripts/` se ejecutan automáticamente la primera vez que se crea el contenedor.

```
# Ejemplo de configuración de la base de datos
db:
  image: postgres:13
  volumes:
    - db-data:/var/lib/postgresql/data
    - ./db/init-scripts:/docker-entrypoint-initdb.d
  environment:
    - POSTGRES_USER=postgres
    - POSTGRES_PASSWORD=postgres
    - POSTGRES_DB=ankidemy
```

#### Nginx (Servidor Proxy)

En el entorno de producción, utilizamos Nginx como proxy inverso para dirigir el tráfico a los servicios adecuados y servir contenido estático de manera eficiente.

```
# Ejemplo de configuración de Nginx en docker-compose.yml
nginx:
  build:
    context: ./nginx
    dockerfile: Dockerfile
  ports:
    - "80:80"
  depends_on:
    - client
    - server
```

### Comunicación entre Servicios

Los servicios se comunican entre sí a través de la red interna que Docker Compose crea automáticamente. Cada servicio puede acceder a otro utilizando el nombre del servicio como nombre de host. Por ejemplo, el cliente puede acceder al servidor mediante `http://server:5000`.

## Entorno de Desarrollo

### Ventajas del Entorno de Desarrollo

*   **Hot-reloading**: Los cambios en el código se reflejan inmediatamente sin reiniciar los contenedores.
*   **Volúmenes montados**: Los archivos locales se montan en los contenedores, permitiendo editar el código directamente.
*   **Depuración facilitada**: Se exponen puertos para facilitar la depuración.
*   **Integración con VS Code**: Posibilidad de desarrollar directamente dentro de los contenedores.

### Ejecución del Entorno de Desarrollo

Para iniciar el entorno de desarrollo:

```
make dev
```

O directamente con Docker Compose:

```
docker compose -f docker-compose.dev.yml up
```

### Acceso a los Servicios en Desarrollo

*   **Cliente**: [http://localhost:3000](http://localhost:3000)
*   **Servidor**: [http://localhost:5000](http://localhost:5000)
*   **Base de datos**: Accesible en `localhost:5432`

**Nota**: Estos puertos pueden cambiar según las necesidades del equipo. Siempre consulta el archivo `docker-compose.dev.yml` para confirmar los puertos actuales.

## Entorno de Producción

### Ventajas del Entorno de Producción

*   **Multi-stage building**: Las imágenes finales son más ligeras al descartar dependencias de desarrollo.
*   **Optimización**: Las aplicaciones se compilan y optimizan para rendimiento.
*   **Seguridad**: Menor superficie de ataque al no exponer servicios innecesarios.
*   **Nginx como proxy**: Mejora el rendimiento y la seguridad.

### Ejecución del Entorno de Producción

Para iniciar el entorno de producción:

```
make prod
```

O directamente con Docker Compose:

```
docker compose up
```

### Acceso a los Servicios en Producción

*   **Aplicación web**: [http://localhost:80](http://localhost:80)
*   **API**: [http://localhost:80/api](http://localhost:80/api)

**Nota**: Estos puertos pueden cambiar según las necesidades del equipo. Siempre consulta el archivo `docker-compose.yml` para confirmar los puertos actuales.

<html><head></head><body><h2>Comandos de Makefile</h2>
<p>Nuestro proyecto incluye un Makefile para simplificar las operaciones comunes:</p>

Comando | Descripción
-- | --
make up | Inicia todos los servicios (optimizado para velocidad)
make up-build | Inicia todos los servicios con compilaciones nuevas
make down | Detiene todos los servicios
make restart | Reinicia todos los servicios (sin reconstruir)
make logs | Muestra los logs de todos los servicios
make logs-[servicio] | Muestra los logs de un servicio específico
make up-dev | Inicia los servicios en modo desarrollo
make up-dev-logs | Inicia los servicios en modo desarrollo con logs
make down-dev | Detiene los servicios en modo desarrollo
make dev-[servicio] | Inicia un servicio específico en modo desarrollo
make dev-server-watch | Recarga en vivo para desarrollo del servidor
make dev-client-watch | Recarga en vivo para desarrollo del cliente
make debug-up | Inicia con salida de depuración habilitada
make debug-[servicio] | Depura un servicio específico (reconstruye sin caché)
make rebuild-server | Reconstruye el servicio del servidor (sin caché)
make rebuild-client | Reconstruye el servicio del cliente (sin caché)
make reset-db | Solicita confirmación antes de reiniciar la base de datos
make clean | Limpia solo los contenedores
make clean-all | Limpia contenedores e imágenes
make purge | Limpia todo incluyendo volúmenes (PELIGROSO)
make status | Muestra el estado de los contenedores
make stats | Muestra el uso de recursos de los contenedores
make setup | Crea la estructura de directorios del proyecto (si es necesario)

</body></html>

## Comandos Útiles de Docker Compose

Además de los comandos del Makefile, estos comandos de Docker Compose pueden ser útiles:

### Construcción y Ejecución

```
# Construir las imágenes
docker compose build

# Construir sin caché (útil para resolver problemas)
docker compose build --no-cache

# Iniciar los servicios
docker compose up

# Iniciar en modo detached (background)
docker compose up -d

# Iniciar servicios específicos
docker compose up client server

# Iniciar y reconstruir las imágenes
docker compose up --build
```

### Administración de Contenedores

```
# Ver logs de todos los servicios
docker compose logs

# Ver logs de un servicio específico
docker compose logs server

# Seguir logs en tiempo real
docker compose logs -f

# Ejecutar un comando en un servicio
docker compose exec server bash

# Detener todos los servicios
docker compose down

# Detener y eliminar volúmenes
docker compose down -v
```

### Depuración

```
# Listar contenedores en ejecución
docker ps

# Listar todos los contenedores
docker ps -a

# Detener un contenedor específico
docker stop CONTAINER_ID

# Eliminar forzosamente un contenedor
docker rm -f CONTAINER_ID

# Limpiar todo el sistema Docker (¡usar con precaución!)
docker system prune -a
```

## Integración con VS Code DevContainers

VS Code permite desarrollar directamente dentro de los contenedores mediante la extensión Remote - Containers.

### Configuración Previa

1.  Instala la extensión **Remote - Containers** en VS Code.
2.  Crea un directorio `.devcontainer` en la raíz del proyecto.

### Estructura Recomendada

```
.devcontainer/
├── client/
│   └── devcontainer.json
└── server/
    └── devcontainer.json
```

### Ejemplo de Configuración para el Cliente

```
{
    "name": "Client Dev Environment",
    "dockerComposeFile": ["../docker-compose.dev.yml"],
    "service": "client",
    "workspaceFolder": "/app",
    "customizations": {
        "vscode": {
            "extensions": [
                "dbaeumer.vscode-eslint",
                "esbenp.prettier-vscode",
                "ms-vscode.vscode-typescript-next"
            ]
        }
    },
    "forwardPorts": [3000]
}
```

### Ejemplo de Configuración para el Servidor

```
{
    "name": "Server Dev Environment",
    "dockerComposeFile": ["../docker-compose.dev.yml"],
    "service": "server",
    "workspaceFolder": "/app",
    "customizations": {
        "vscode": {
            "extensions": [
                "golang.go",
                "cweijan.vscode-database-client2"
            ]
        }
    },
    "forwardPorts": [5000]
}
```

Para iniciar el desarrollo con DevContainers:

1.  Presiona `F1` y selecciona **Remote-Containers: Open Folder in Container...**
2.  Selecciona la carpeta del proyecto que contiene el `.devcontainer`.

## Resolución de Problemas Comunes

### Problemas de Permisos

Si encuentras problemas de permisos al acceder a archivos creados dentro de los contenedores:

```
# Solución temporal
sudo chown -R $USER:$USER .

# Solución permanente (añadir a docker-compose.yml)
user: "${UID}:${GID}"
```

### Problemas de Red

Si los servicios no pueden comunicarse entre sí:

1.  Verifica que los nombres de host coincidan con los nombres de los servicios.
2.  Asegúrate de que los servicios dependientes estén iniciados correctamente.
3.  Verifica la configuración de red en los archivos docker-compose.

### Contenedores que No Inician

```
# Ver logs detallados
docker compose logs --tail=50 server

# Verificar el estado de los contenedores
docker ps -a

# Reconstruir sin caché
docker compose build --no-cache server
```

### Limpieza de Sistema

Si el sistema se vuelve inestable o hay demasiadas imágenes/contenedores ocupando espacio:

```
# Eliminar todos los contenedores detenidos, redes no utilizadas, imágenes colgantes y caché de construcción
docker system prune

# Lo mismo, pero incluye imágenes no utilizadas
docker system prune -a
```