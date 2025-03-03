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

Docker Compose es una herramienta para definir y gestionar aplicaciones multi-contenedor. Nos permite desplegar todos los componentes de nuestra aplicación (cliente, servidor, base de datos) de manera consistente y reproducible a través de un archivo de configuración YAML.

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
│   ├── Dockerfile         # Producción
│   ├── Dockerfile.dev     # Desarrollo
│   ├── package.json
│   ├── tsconfig.json
│   └── src                # Código fuente Next.js
├── db                     # Base de datos
│   ├── Dockerfile
│   ├── dev-config         # Configuración PostgreSQL para desarrollo
│   └── init-scripts       # Scripts de inicialización
├── server                 # Backend (Go/Gin)
│   ├── Dockerfile         # Producción
│   ├── Dockerfile.dev     # Desarrollo  
│   ├── go.mod
│   └── main.go
├── docker-compose.dev.yml # Configuración de desarrollo
├── docker-compose.yml     # Configuración de producción
├── .env                   # Variables de entorno
└── Makefile               # Comandos automatizados
```

## Configuración de Servicios

### Archivos YAML para el Despliegue

En nuestro proyecto utilizamos dos archivos principales para configurar los entornos:

1.  **docker-compose.yml**: Configuración para el entorno de producción
2.  **docker-compose.dev.yml**: Configuración para el entorno de desarrollo

### Explicación de Servicios

#### Cliente (Next.js)

El servicio `client` está basado en Next.js 15 con React 19 y se encarga de la interfaz de usuario. En el entorno de desarrollo, se despliega con hot-reloading habilitado para que los cambios en el código se reflejen inmediatamente sin necesidad de reiniciar el contenedor.

```yaml
# Ejemplo de configuración del cliente en docker-compose.dev.yml
client:
  build:
    context: ./client
    dockerfile: Dockerfile.dev
  volumes:
    - ./client:/app
    - /app/node_modules
    - /app/.next
  ports:
    - "${CLIENT_PORT:-3000}:3000"
  environment:
    - NODE_ENV=development
    - NEXT_PUBLIC_API_URL=http://localhost:${SERVER_PORT:-8080}
  command: npm run dev
```

#### Servidor (Go/Gin)

El servicio `server` implementa nuestra API REST en Go utilizando el framework Gin. Se comunica directamente con el cliente y la base de datos sin necesidad de un proxy intermedio.

```yaml
# Ejemplo de configuración del servidor en docker-compose.dev.yml
server:
  image: golang:1.21-alpine
  working_dir: /app
  volumes:
    - ./server:/app:cached
    - server_go_mod_cache:/go/pkg/mod
    - server_go_build_cache:/root/.cache/go-build
  ports:
    - "${SERVER_PORT:-8080}:${SERVER_PORT:-8080}"
    - "2345:2345"  # Puerto para depuración
  environment:
    - APP_ENV=development
    - GIN_MODE=debug
    - DB_HOST=db
    - DB_USER=${DB_USER}
    - DB_PASSWORD=${DB_PASSWORD}
    - DB_NAME=${DB_NAME}
    - DB_PORT=${DB_PORT}
    - SERVER_PORT=${SERVER_PORT:-8080}
  command: >
    sh -c "apk add --no-cache git && cd /app && go mod download && go build -o ./tmp/main . && ./tmp/main"
```

#### Base de Datos (PostgreSQL)

El servicio `db` proporciona una base de datos PostgreSQL para almacenar datos de la aplicación. Los scripts de inicialización en `db/init-scripts/` se ejecutan automáticamente la primera vez que se crea el contenedor.

```yaml
# Ejemplo de configuración de la base de datos
db:
  build:
    context: ./db
    dockerfile: Dockerfile
  environment:
    - POSTGRES_USER=${DB_USER}
    - POSTGRES_PASSWORD=${DB_PASSWORD}
    - POSTGRES_DB=${DB_NAME}
  volumes:
    - postgres_data:/var/lib/postgresql/data
    - ./db/init-scripts:/docker-entrypoint-initdb.d
    - ./db/dev-config/postgresql.conf:/etc/postgresql/postgresql.conf:ro
  command: postgres -c config_file=/etc/postgresql/postgresql.conf
```

### Comunicación entre Servicios

Los servicios se comunican entre sí a través de la red interna que Docker Compose crea automáticamente. Cada servicio puede acceder a otro utilizando el nombre del servicio como nombre de host. Por ejemplo, el servidor puede acceder a la base de datos mediante `db:5432`.

Al eliminar Nginx, la comunicación entre el cliente y el servidor es directa: el cliente web se comunica con el backend a través de la URL configurada (`NEXT_PUBLIC_API_URL`).

## Entorno de Desarrollo

### Ventajas del Entorno de Desarrollo

*   **Hot-reloading**: Los cambios en el código se reflejan inmediatamente sin reiniciar los contenedores.
*   **Volúmenes montados**: Los archivos locales se montan en los contenedores, permitiendo editar el código directamente.
*   **Depuración facilitada**: Se exponen puertos para facilitar la depuración (puerto 2345 para Go).
*   **Integración con VS Code**: Posibilidad de desarrollar directamente dentro de los contenedores.
*   **pgAdmin**: Interfaz web para administrar la base de datos PostgreSQL en desarrollo.

### Ejecución del Entorno de Desarrollo

Para iniciar el entorno de desarrollo:

```
make up-dev
```

O para ver los logs mientras se ejecuta:

```
make up-dev-logs
```

### Acceso a los Servicios en Desarrollo

*   **Cliente**: [http://localhost:3000](http://localhost:3000)
*   **Servidor**: [http://localhost:8080](http://localhost:8080)
*   **Base de datos**: Accesible en `localhost:5432`
*   **pgAdmin**: [http://localhost:5050](http://localhost:5050)

**Nota**: Estos puertos pueden cambiar según la configuración en el archivo `.env`. Siempre consulta el archivo `docker-compose.dev.yml` para confirmar los puertos actuales.

## Entorno de Producción

### Ventajas del Entorno de Producción

*   **Multi-stage building**: Las imágenes finales son más ligeras al descartar dependencias de desarrollo.
*   **Optimización**: Las aplicaciones se compilan y optimizan para rendimiento.
*   **Seguridad**: Uso de imágenes distroless para reducir la superficie de ataque.
*   **Comunicación directa**: El cliente se comunica directamente con el servidor sin proxies innecesarios.

### Ejecución del Entorno de Producción

Para iniciar el entorno de producción:

```
make up
```

O para reconstruir todas las imágenes:

```
make up-build
```

### Acceso a los Servicios en Producción

*   **Cliente web**: [http://localhost:3000](http://localhost:3000)
*   **API**: [http://localhost:8080](http://localhost:8080)

**Nota**: Estos puertos pueden cambiar según la configuración en el archivo `.env`. Siempre consulta el archivo `docker-compose.yml` para confirmar los puertos actuales.

## Comandos de Makefile

Nuestro proyecto incluye un Makefile completo para simplificar las operaciones comunes:

| Comando | Descripción |
| --- | --- |
| `make up` | Inicia todos los servicios (optimizado para velocidad) |
| `make up-build` | Inicia todos los servicios con compilaciones nuevas |
| `make down` | Detiene todos los servicios |
| `make restart` | Reinicia todos los servicios (sin reconstruir) |
| `make logs` | Muestra los logs de todos los servicios |
| `make logs-%` | Muestra los logs de un servicio específico (ej: `make logs-server`) |
| `make up-dev` | Inicia los servicios en modo desarrollo |
| `make up-dev-logs` | Inicia los servicios en modo desarrollo con logs |
| `make down-dev` | Detiene los servicios en modo desarrollo |
| `make dev-%` | Inicia un servicio específico en modo desarrollo (ej: `make dev-client`) |
| `make server-logs` | Muestra los logs del servidor |
| `make client-logs` | Muestra los logs del cliente |
| `make restart-server` | Reinicia el servidor para el desarrollo |
| `make build-run-server` | Compila y ejecuta el servidor con salida |
| `make debug-up` | Inicia con salida de depuración habilitada |
| `make debug-%` | Depura un servicio específico (reconstruye sin caché) |
| `make rebuild-server` | Reconstruye el servicio del servidor (sin caché) |
| `make rebuild-client` | Reconstruye el servicio del cliente (sin caché) |
| `make reset-db` | Solicita confirmación antes de reiniciar la base de datos |
| `make clean` | Limpia solo los contenedores |
| `make clean-all` | Limpia contenedores e imágenes |
| `make purge` | Limpia todo incluyendo volúmenes (PELIGROSO) |
| `make nuke` | Opción nuclear - limpia completamente todo el entorno de Docker (MUY PELIGROSO) |
| `make status` | Muestra el estado de los contenedores |
| `make stats` | Muestra el uso de recursos de los contenedores |
| `make setup` | Crea la estructura de directorios del proyecto (si es necesario) |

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
docker compose exec server sh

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

```json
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

```json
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
    "forwardPorts": [8080, 2345]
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

### El cliente no puede conectarse al servidor

Si el cliente no puede conectarse al servidor:

1. Verifica que la variable de entorno `NEXT_PUBLIC_API_URL` esté correctamente configurada en el cliente.
2. Confirma que el servidor esté en ejecución y respondiendo en el puerto correcto.
3. Comprueba la configuración CORS en el servidor para permitir solicitudes desde el dominio del cliente.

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

# Para una limpieza completa y radical (usar con extrema precaución)
make nuke
```