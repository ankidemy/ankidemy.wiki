<html><head></head><body><h1>Guía de Docker Compose para el Equipo de Desarrollo Ankidemy</h1>
<h2>Índice</h2>
<ul>
<li><a href="#introducci%C3%B3n">Introducción</a></li>
<li><a href="#instalaci%C3%B3n-de-docker-compose">Instalación de Docker Compose</a></li>
<li><a href="#estructura-del-proyecto">Estructura del Proyecto</a></li>
<li><a href="#configuraci%C3%B3n-de-servicios">Configuración de Servicios</a></li>
<li><a href="#entorno-de-desarrollo">Entorno de Desarrollo</a></li>
<li><a href="#entorno-de-producci%C3%B3n">Entorno de Producción</a></li>
<li><a href="#comandos-de-makefile">Comandos de Makefile</a></li>
<li><a href="#comandos-%C3%BAtiles-de-docker-compose">Comandos Útiles de Docker Compose</a></li>
<li><a href="#integraci%C3%B3n-con-vs-code-devcontainers">Integración con VS Code DevContainers</a></li>
<li><a href="#resoluci%C3%B3n-de-problemas-comunes">Resolución de Problemas Comunes</a></li>
</ul>
<h2>Introducción</h2>
<p>Docker Compose es una herramienta para definir y gestionar aplicaciones multi-contenedor. Nos permite desplegar todos los componentes de nuestra aplicación (cliente, servidor, base de datos, etc.) de manera consistente y reproducible a través de un archivo de configuración YAML.</p>
<p>En Ankidemy, utilizamos Docker Compose para garantizar que todos los miembros del equipo trabajen en un entorno idéntico, evitando problemas como "funciona en mi máquina". Además, facilita enormemente la transición entre entornos de desarrollo y producción.</p>
<h2>Instalación de Docker Compose</h2>
<p>Para instalar Docker Compose, sigue la <a href="https://docs.docker.com/compose/install/">guía oficial de instalación</a>.</p>
<blockquote>
<p><strong>Nota para usuarios de Linux:</strong> Para evitar tener que usar <code>sudo</code> con cada comando de Docker, agrega tu usuario al grupo docker:</p>
<pre><code class="language-bash">sudo usermod -aG docker $USER
</code></pre>
<p>Cierra la sesión y vuelve a iniciarla para que los cambios surtan efecto.</p>
</blockquote>
<p>Para gestionar el daemon de Docker:</p>
<pre><code class="language-bash"># Iniciar Docker
sudo systemctl start docker

# Detener Docker
sudo systemctl stop docker &amp;&amp; systemctl stop docker.socket
</code></pre>
<h2>Estructura del Proyecto</h2>
<p>Nuestro proyecto tiene la siguiente estructura de directorios:</p>
<pre><code>.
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
</code></pre>
<h2>Configuración de Servicios</h2>
<h3>Archivos YAML para el Despliegue</h3>
<p>En nuestro proyecto utilizamos dos archivos principales para configurar los entornos:</p>
<ol>
<li><strong>docker-compose.yml</strong>: Configuración para el entorno de producción</li>
<li><strong>docker-compose.dev.yml</strong>: Configuración para el entorno de desarrollo</li>
</ol>
<h3>Explicación de Servicios</h3>
<h4>Cliente (Next.js)</h4>
<p>El servicio <code>client</code> está basado en Next.js y se encarga de la interfaz de usuario. En el entorno de desarrollo, se despliega con hot-reloading habilitado para que los cambios en el código se reflejen inmediatamente sin necesidad de reiniciar el contenedor.</p>
<pre><code class="language-yaml"># Ejemplo de configuración del cliente en docker-compose.dev.yml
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
</code></pre>
<h4>Servidor (Go)</h4>
<p>El servicio <code>server</code> implementa nuestra API REST en Go. Se comunica con la base de datos y expone endpoints para que el cliente pueda interactuar con ellos.</p>
<pre><code class="language-yaml"># Ejemplo de configuración del servidor en docker-compose.dev.yml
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
</code></pre>
<h4>Base de Datos (PostgreSQL)</h4>
<p>El servicio <code>db</code> proporciona una base de datos PostgreSQL para almacenar datos de la aplicación. Los scripts de inicialización en <code>db/init-scripts/</code> se ejecutan automáticamente la primera vez que se crea el contenedor.</p>
<pre><code class="language-yaml"># Ejemplo de configuración de la base de datos
db:
  image: postgres:13
  volumes:
    - db-data:/var/lib/postgresql/data
    - ./db/init-scripts:/docker-entrypoint-initdb.d
  environment:
    - POSTGRES_USER=postgres
    - POSTGRES_PASSWORD=postgres
    - POSTGRES_DB=ankidemy
</code></pre>
<h4>Nginx (Servidor Proxy)</h4>
<p>En el entorno de producción, utilizamos Nginx como proxy inverso para dirigir el tráfico a los servicios adecuados y servir contenido estático de manera eficiente.</p>
<pre><code class="language-yaml"># Ejemplo de configuración de Nginx en docker-compose.yml
nginx:
  build:
    context: ./nginx
    dockerfile: Dockerfile
  ports:
    - "80:80"
  depends_on:
    - client
    - server
</code></pre>
<h3>Comunicación entre Servicios</h3>
<p>Los servicios se comunican entre sí a través de la red interna que Docker Compose crea automáticamente. Cada servicio puede acceder a otro utilizando el nombre del servicio como nombre de host. Por ejemplo, el cliente puede acceder al servidor mediante <code>http://server:5000</code>.</p>
<h2>Entorno de Desarrollo</h2>
<h3>Ventajas del Entorno de Desarrollo</h3>
<ul>
<li><strong>Hot-reloading</strong>: Los cambios en el código se reflejan inmediatamente sin reiniciar los contenedores.</li>
<li><strong>Volúmenes montados</strong>: Los archivos locales se montan en los contenedores, permitiendo editar el código directamente.</li>
<li><strong>Depuración facilitada</strong>: Se exponen puertos para facilitar la depuración.</li>
<li><strong>Integración con VS Code</strong>: Posibilidad de desarrollar directamente dentro de los contenedores.</li>
</ul>
<h3>Ejecución del Entorno de Desarrollo</h3>
<p>Para iniciar el entorno de desarrollo:</p>
<pre><code class="language-bash">make dev
</code></pre>
<p>O directamente con Docker Compose:</p>
<pre><code class="language-bash">docker compose -f docker-compose.dev.yml up
</code></pre>
<h3>Acceso a los Servicios en Desarrollo</h3>
<ul>
<li><strong>Cliente</strong>: <a href="http://localhost:3000">http://localhost:3000</a></li>
<li><strong>Servidor</strong>: <a href="http://localhost:5000">http://localhost:5000</a></li>
<li><strong>Base de datos</strong>: Accesible en <code>localhost:5432</code></li>
</ul>
<blockquote>
<p><strong>Nota</strong>: Estos puertos pueden cambiar según las necesidades del equipo. Siempre consulta el archivo <code>docker-compose.dev.yml</code> para confirmar los puertos actuales.</p>
</blockquote>
<h2>Entorno de Producción</h2>
<h3>Ventajas del Entorno de Producción</h3>
<ul>
<li><strong>Multi-stage building</strong>: Las imágenes finales son más ligeras al descartar dependencias de desarrollo.</li>
<li><strong>Optimización</strong>: Las aplicaciones se compilan y optimizan para rendimiento.</li>
<li><strong>Seguridad</strong>: Menor superficie de ataque al no exponer servicios innecesarios.</li>
<li><strong>Nginx como proxy</strong>: Mejora el rendimiento y la seguridad.</li>
</ul>
<h3>Ejecución del Entorno de Producción</h3>
<p>Para iniciar el entorno de producción:</p>
<pre><code class="language-bash">make prod
</code></pre>
<p>O directamente con Docker Compose:</p>
<pre><code class="language-bash">docker compose up
</code></pre>
<h3>Acceso a los Servicios en Producción</h3>
<ul>
<li><strong>Aplicación web</strong>: <a href="http://localhost:80">http://localhost:80</a></li>
<li><strong>API</strong>: <a href="http://localhost:80/api">http://localhost:80/api</a></li>
</ul>
<blockquote>
<p><strong>Nota</strong>: Estos puertos pueden cambiar según las necesidades del equipo. Siempre consulta el archivo <code>docker-compose.yml</code> para confirmar los puertos actuales.</p>
</blockquote>
<h2>Comandos de Makefile</h2>
<p>Nuestro proyecto incluye un Makefile para simplificar las operaciones comunes:</p>

Comando | Descripción
-- | --
make dev | Inicia el entorno de desarrollo con hot-reloading
make prod | Inicia el entorno de producción
make build | Construye todas las imágenes para producción
make clean | Detiene y elimina todos los contenedores
make rebuild | Reconstruye todas las imágenes sin usar caché
make logs | Muestra los logs de todos los servicios
make test | Ejecuta pruebas en todos los servicios
make shell-client | Abre una shell en el contenedor del cliente
make shell-server | Abre una shell en el contenedor del servidor
make db-shell | Abre una shell SQL en la base de datos


<h2>Comandos Útiles de Docker Compose</h2>
<p>Además de los comandos del Makefile, estos comandos de Docker Compose pueden ser útiles:</p>
<h3>Construcción y Ejecución</h3>
<pre><code class="language-bash"># Construir las imágenes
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
</code></pre>
<h3>Administración de Contenedores</h3>
<pre><code class="language-bash"># Ver logs de todos los servicios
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
</code></pre>
<h3>Depuración</h3>
<pre><code class="language-bash"># Listar contenedores en ejecución
docker ps

# Listar todos los contenedores
docker ps -a

# Detener un contenedor específico
docker stop &lt;container_id&gt;

# Eliminar forzosamente un contenedor
docker rm -f &lt;container_id&gt;

# Limpiar todo el sistema Docker (¡usar con precaución!)
docker system prune -a
</code></pre>
<h2>Integración con VS Code DevContainers</h2>
<p>VS Code permite desarrollar directamente dentro de los contenedores mediante la extensión Remote - Containers.</p>
<h3>Configuración Previa</h3>
<ol>
<li>Instala la extensión <strong>Remote - Containers</strong> en VS Code.</li>
<li>Crea un directorio <code>.devcontainer</code> en la raíz del proyecto.</li>
</ol>
<h3>Estructura Recomendada</h3>
<pre><code>.devcontainer/
├── client/
│   └── devcontainer.json
└── server/
    └── devcontainer.json
</code></pre>
<h3>Ejemplo de Configuración para el Cliente</h3>
<pre><code class="language-json">{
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
</code></pre>
<h3>Ejemplo de Configuración para el Servidor</h3>
<pre><code class="language-json">{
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
</code></pre>
<p>Para iniciar el desarrollo con DevContainers:</p>
<ol>
<li>Presiona <code>F1</code> y selecciona <strong>Remote-Containers: Open Folder in Container...</strong></li>
<li>Selecciona la carpeta del proyecto que contiene el <code>.devcontainer</code>.</li>
</ol>
<h2>Resolución de Problemas Comunes</h2>
<h3>Problemas de Permisos</h3>
<p>Si encuentras problemas de permisos al acceder a archivos creados dentro de los contenedores:</p>
<pre><code class="language-bash"># Solución temporal
sudo chown -R $USER:$USER .

# Solución permanente (añadir a docker-compose.yml)
user: "${UID}:${GID}"
</code></pre>
<h3>Problemas de Red</h3>
<p>Si los servicios no pueden comunicarse entre sí:</p>
<ol>
<li>Verifica que los nombres de host coincidan con los nombres de los servicios.</li>
<li>Asegúrate de que los servicios dependientes estén iniciados correctamente.</li>
<li>Verifica la configuración de red en los archivos docker-compose.</li>
</ol>
<h3>Contenedores que No Inician</h3>
<pre><code class="language-bash"># Ver logs detallados
docker compose logs --tail=50 &lt;service_name&gt;

# Verificar el estado de los contenedores
docker ps -a

# Reconstruir sin caché
docker compose build --no-cache &lt;service_name&gt;
</code></pre>
<h3>Limpieza de Sistema</h3>
<p>Si el sistema se vuelve inestable o hay demasiadas imágenes/contenedores ocupando espacio:</p>
<pre><code class="language-bash"># Eliminar todos los contenedores detenidos, redes no utilizadas, imágenes colgantes y caché de construcción
docker system prune

# Lo mismo, pero incluye imágenes no utilizadas
docker system prune -a
</code></pre></body></html># Guía de Docker Compose para el Equipo de Desarrollo Ankidemy

## Índice
- [[Introducción](https://github.com/ankidemy/ankidemy/wiki/Docker-Compose#introducci%C3%B3n)](#introducción)
- [[Instalación de Docker Compose](https://github.com/ankidemy/ankidemy/wiki/Docker-Compose#instalaci%C3%B3n-de-docker-compose)](#instalación-de-docker-compose)
- [[Estructura del Proyecto](https://github.com/ankidemy/ankidemy/wiki/Docker-Compose#estructura-del-proyecto)](#estructura-del-proyecto)
- [[Configuración de Servicios](https://github.com/ankidemy/ankidemy/wiki/Docker-Compose#configuraci%C3%B3n-de-servicios)](#configuración-de-servicios)
- [[Entorno de Desarrollo](https://github.com/ankidemy/ankidemy/wiki/Docker-Compose#entorno-de-desarrollo)](#entorno-de-desarrollo)
- [[Entorno de Producción](https://github.com/ankidemy/ankidemy/wiki/Docker-Compose#entorno-de-producci%C3%B3n)](#entorno-de-producción)
- [[Comandos de Makefile](https://github.com/ankidemy/ankidemy/wiki/Docker-Compose#comandos-de-makefile)](#comandos-de-makefile)
- [[Comandos Útiles de Docker Compose](https://github.com/ankidemy/ankidemy/wiki/Docker-Compose#comandos-%C3%BAtiles-de-docker-compose)](#comandos-útiles-de-docker-compose)
- [[Integración con VS Code DevContainers](https://github.com/ankidemy/ankidemy/wiki/Docker-Compose#integraci%C3%B3n-con-vs-code-devcontainers)](#integración-con-vs-code-devcontainers)
- [[Resolución de Problemas Comunes](https://github.com/ankidemy/ankidemy/wiki/Docker-Compose#resoluci%C3%B3n-de-problemas-comunes)](#resolución-de-problemas-comunes)

## Introducción

Docker Compose es una herramienta para definir y gestionar aplicaciones multi-contenedor. Nos permite desplegar todos los componentes de nuestra aplicación (cliente, servidor, base de datos, etc.) de manera consistente y reproducible a través de un archivo de configuración YAML.

En Ankidemy, utilizamos Docker Compose para garantizar que todos los miembros del equipo trabajen en un entorno idéntico, evitando problemas como "funciona en mi máquina". Además, facilita enormemente la transición entre entornos de desarrollo y producción.

## Instalación de Docker Compose

Para instalar Docker Compose, sigue la [[guía oficial de instalación](https://docs.docker.com/compose/install/)](https://docs.docker.com/compose/install/).

> **Nota para usuarios de Linux:** Para evitar tener que usar `sudo` con cada comando de Docker, agrega tu usuario al grupo docker:
> 
> ```bash
> sudo usermod -aG docker $USER
> ```
> 
> Cierra la sesión y vuelve a iniciarla para que los cambios surtan efecto.

Para gestionar el daemon de Docker:

```bash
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

1. **docker-compose.yml**: Configuración para el entorno de producción
2. **docker-compose.dev.yml**: Configuración para el entorno de desarrollo

### Explicación de Servicios

#### Cliente (Next.js)

El servicio `client` está basado en Next.js y se encarga de la interfaz de usuario. En el entorno de desarrollo, se despliega con hot-reloading habilitado para que los cambios en el código se reflejen inmediatamente sin necesidad de reiniciar el contenedor.

```yaml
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

```yaml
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

```yaml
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

```yaml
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

- **Hot-reloading**: Los cambios en el código se reflejan inmediatamente sin reiniciar los contenedores.
- **Volúmenes montados**: Los archivos locales se montan en los contenedores, permitiendo editar el código directamente.
- **Depuración facilitada**: Se exponen puertos para facilitar la depuración.
- **Integración con VS Code**: Posibilidad de desarrollar directamente dentro de los contenedores.

### Ejecución del Entorno de Desarrollo

Para iniciar el entorno de desarrollo:

```bash
make dev
```

O directamente con Docker Compose:

```bash
docker compose -f docker-compose.dev.yml up
```

### Acceso a los Servicios en Desarrollo

- **Cliente**: [http://localhost:3000/](http://localhost:3000)
- **Servidor**: [http://localhost:5000/](http://localhost:5000)
- **Base de datos**: Accesible en `localhost:5432`

> **Nota**: Estos puertos pueden cambiar según las necesidades del equipo. Siempre consulta el archivo `docker-compose.dev.yml` para confirmar los puertos actuales.

## Entorno de Producción

### Ventajas del Entorno de Producción

- **Multi-stage building**: Las imágenes finales son más ligeras al descartar dependencias de desarrollo.
- **Optimización**: Las aplicaciones se compilan y optimizan para rendimiento.
- **Seguridad**: Menor superficie de ataque al no exponer servicios innecesarios.
- **Nginx como proxy**: Mejora el rendimiento y la seguridad.

### Ejecución del Entorno de Producción

Para iniciar el entorno de producción:

```bash
make prod
```

O directamente con Docker Compose:

```bash
docker compose up
```

### Acceso a los Servicios en Producción

- **Aplicación web**: [[http://localhost:80](http://localhost/)](http://localhost:80)
- **API**: [[http://localhost:80/api](http://localhost/api)](http://localhost:80/api)

> **Nota**: Estos puertos pueden cambiar según las necesidades del equipo. Siempre consulta el archivo `docker-compose.yml` para confirmar los puertos actuales.

## Comandos de Makefile

Nuestro proyecto incluye un Makefile para simplificar las operaciones comunes:

| Comando | Descripción |
|---------|-------------|
| `make dev` | Inicia el entorno de desarrollo con hot-reloading |
| `make prod` | Inicia el entorno de producción |
| `make build` | Construye todas las imágenes para producción |
| `make clean` | Detiene y elimina todos los contenedores |
| `make rebuild` | Reconstruye todas las imágenes sin usar caché |
| `make logs` | Muestra los logs de todos los servicios |
| `make test` | Ejecuta pruebas en todos los servicios |
| `make shell-client` | Abre una shell en el contenedor del cliente |
| `make shell-server` | Abre una shell en el contenedor del servidor |
| `make db-shell` | Abre una shell SQL en la base de datos |

## Comandos Útiles de Docker Compose

Además de los comandos del Makefile, estos comandos de Docker Compose pueden ser útiles:

### Construcción y Ejecución

```bash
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

```bash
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

```bash
# Listar contenedores en ejecución
docker ps

# Listar todos los contenedores
docker ps -a

# Detener un contenedor específico
docker stop <container_id>

# Eliminar forzosamente un contenedor
docker rm -f <container_id>

# Limpiar todo el sistema Docker (¡usar con precaución!)
docker system prune -a
```

## Integración con VS Code DevContainers

VS Code permite desarrollar directamente dentro de los contenedores mediante la extensión Remote - Containers.

### Configuración Previa

1. Instala la extensión **Remote - Containers** en VS Code.
2. Crea un directorio `.devcontainer` en la raíz del proyecto.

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
    "forwardPorts": [5000]
}
```

Para iniciar el desarrollo con DevContainers:

1. Presiona `F1` y selecciona **Remote-Containers: Open Folder in Container...**
2. Selecciona la carpeta del proyecto que contiene el `.devcontainer`.

## Resolución de Problemas Comunes

### Problemas de Permisos

Si encuentras problemas de permisos al acceder a archivos creados dentro de los contenedores:

```bash
# Solución temporal
sudo chown -R $USER:$USER .

# Solución permanente (añadir a docker-compose.yml)
user: "${UID}:${GID}"
```

### Problemas de Red

Si los servicios no pueden comunicarse entre sí:

1. Verifica que los nombres de host coincidan con los nombres de los servicios.
2. Asegúrate de que los servicios dependientes estén iniciados correctamente.
3. Verifica la configuración de red en los archivos docker-compose.

### Contenedores que No Inician

```bash
# Ver logs detallados
docker compose logs --tail=50 <service_name>

# Verificar el estado de los contenedores
docker ps -a

# Reconstruir sin caché
docker compose build --no-cache <service_name>
```

### Limpieza de Sistema

Si el sistema se vuelve inestable o hay demasiadas imágenes/contenedores ocupando espacio:

```bash
# Eliminar todos los contenedores detenidos, redes no utilizadas, imágenes colgantes y caché de construcción
docker system prune

# Lo mismo, pero incluye imágenes no utilizadas
docker system prune -a
```