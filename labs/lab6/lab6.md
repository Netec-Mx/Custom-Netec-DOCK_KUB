---
layout: lab
title: "Práctica 6. Orquestación de servicios con Docker Compose"
permalink: /lab6/lab6/
images_base: /labs/lab6/img
duration: "60 minutos"
objective:
  - Aprender a **orquestar múltiples servicios** con **Docker Compose**, definiendo redes, volúmenes, variables de entorno, dependencias condicionadas por healthchecks y construcción de imágenes en un único archivo declarativo. Levantarás, validarás, inspeccionarás, escalarás y eliminarás un stack completo compuesto por **Nginx + API Node.js + PostgreSQL**.
prerequisites:
  - Visual Studio Code instalado
  - Docker Desktop instalado y en ejecución con Docker Compose v2
  - Git Bash configurado como terminal por defecto en VS Code
  - Conocimientos básicos de Node.js, SQL y Docker
  - Haber completado la Práctica 5 o conocer redes, volúmenes, healthchecks y comunicación entre contenedores
introduction: |
  **Docker Compose** permite representar una aplicación multicontenedor como un modelo declarativo. En lugar de crear manualmente redes, volúmenes y contenedores con múltiples comandos `docker run`, se describe el estado deseado de la aplicación en un archivo Compose.

  En esta práctica migrarás la arquitectura implementada manualmente en la Práctica 5:
  - **PostgreSQL (`db`)** en una red privada con volumen persistente y healthcheck.
  - **API Node.js (`api`)** construida desde `Dockerfile.api`, dependiente de una base saludable.
  - **Nginx (`proxy`)** como único punto publicado hacia el host.
  - **Dos redes**: `frontend-net` y `backend-net`.
  - **Dependencias condicionadas por salud** mediante `depends_on` y `condition: service_healthy`.

  También utilizarás comandos propios de Compose como `docker compose config`, `ps`, `logs`, `exec`, `up`, `down` y escalado de servicios.
slug: lab6
lab_number: 6
final_result: >
  Una aplicación multiservicio declarada y administrada con Docker Compose. PostgreSQL permanecerá en una red privada con volumen persistente, la API iniciará después de que la base esté saludable y Nginx expondrá el stack por el puerto configurado. El participante habrá validado configuración, logs, ejecución de comandos dentro de servicios, healthchecks, redes, volúmenes y escalado de réplicas.
notes: 
  - Docker Compose v2 utiliza el comando `docker compose` integrado en Docker CLI.
  - El archivo `.env` se utilizará para interpolación de variables; no debe considerarse un gestor de secretos.
  - La red `backend-net` se declarará como `internal: true` para reforzar el aislamiento del backend.
  - El escalado con Compose es útil para desarrollo y pruebas, pero no sustituye un orquestador avanzado como Kubernetes.
  - El comando `docker compose down -v` elimina también los volúmenes declarados por el proyecto y, por tanto, los datos persistentes almacenados en ellos.
references:
  - text: Docker Compose
    url: https://docs.docker.com/compose/
  - text: Compose file reference
    url: https://docs.docker.com/reference/compose-file/
  - text: Docker Compose services y depends_on
    url: https://docs.docker.com/reference/compose-file/services/
  - text: PostgreSQL imagen oficial
    url: https://hub.docker.com/_/postgres
  - text: Nginx reverse proxy
    url: https://docs.nginx.com/nginx/admin-guide/web-server/reverse-proxy/
prev: /lab5/lab5
next: /
---

---

### Tarea 1. Crear la estructura del proyecto

Preparar la estructura de archivos que representará el modelo Compose, el código de la API, la inicialización de PostgreSQL y la configuración de Nginx.

#### Tarea 1.1

- {% include step_label.html %} Inicia sesión con el usuario asignado y confirma que **Docker Desktop** se encuentre ejecutándose correctamente.

- {% include step_label.html %} Abre **Visual Studio Code (VS Code)** desde el Escritorio, el menú Inicio o el acceso disponible en el ambiente.

- {% include step_label.html %} Abre la terminal integrada mediante **View → Terminal**.


- {% include step_label.html %} Selecciona **Git Bash** como shell activo para trabajar con los mismos comandos utilizados durante las prácticas anteriores.


- {% include step_label.html %} Navega al directorio `dockerlabs` y confirma la ubicación.

  ```bash
  cd ~/Desktop/dockerlabs
  pwd
  ```

  > **Salida esperada.** La ruta debe finalizar en `dockerlabs`. Si el Escritorio utiliza otra ubicación, ajusta únicamente el primer comando.
  {: .lab-note .info .compact}


- {% include step_label.html %} Crea el directorio de la práctica y los subdirectorios necesarios.

  ```bash
  mkdir -p lab6-dockercompose/{api,db,proxy}
  cd lab6-dockercompose
  ```

- {% include step_label.html %} Crea los archivos de código, configuración y orquestación.

  ```bash
  touch api/package.json
  touch api/server.js
  touch db/init.sql
  touch proxy/nginx.conf
  touch Dockerfile.api
  touch docker-compose.yml
  touch .env
  touch .dockerignore
  touch .gitignore
  ```

- {% include step_label.html %} Confirma que la estructura sea equivalente a la siguiente.

  ```text
  lab6-dockercompose/
  ├── api/
  │   ├── package.json
  │   └── server.js
  ├── db/
  │   └── init.sql
  ├── proxy/
  │   └── nginx.conf
  ├── Dockerfile.api
  ├── docker-compose.yml
  ├── .env
  ├── .dockerignore
  └── .gitignore
  ```

- {% include step_label.html %} Agrega reglas a `.dockerignore` para evitar enviar dependencias locales, metadatos y el archivo `.env` al contexto de construcción.

  ```text
  api/node_modules
  node_modules
  .git
  .gitignore
  .vscode
  .env
  .DS_Store
  Thumbs.db
  *.log
  npm-debug.log*
  ```

- {% include step_label.html %} Agrega `.env` a `.gitignore` para evitar versionar accidentalmente credenciales de laboratorio.

  ```text
  .env
  api/node_modules
  ```

  > **Importante.** `.env` contendrá una contraseña didáctica. Aunque se utiliza únicamente en un ambiente local, debe tratarse como configuración sensible y no versionarse.
  {: .lab-note .important .compact}

- {% include step_label.html %} Valida la estructura completa.

  ```bash
  ls -la -R
  ```

  > **Salida esperada.** Deben aparecer los directorios `api/`, `db/`, `proxy/` y todos los archivos de configuración creados.
  {: .lab-note .info .compact}


{% assign results = site.data.task-results[page.slug].results %}
{% capture r1 %}{{ results[0] }}{% endcapture %}
{% include task-result.html title="Tarea finalizada" content=r1 %}

---

### Tarea 2. Implementar la API Node.js

Crear la API que utilizará PostgreSQL como almacenamiento y exponer endpoints de salud, consulta, registro e identificación de instancia para validar posteriormente el escalado.

#### Tarea 2.1

- {% include step_label.html %} Abre `api/package.json` y agrega la definición mínima del proyecto.

  ```json
  {
    "name": "api-agenda-compose",
    "version": "1.0.0",
    "private": true,
    "type": "module",
    "main": "server.js",
    "scripts": {
      "start": "node server.js"
    }
  }
  ```

- {% include step_label.html %} Instala Express y el cliente PostgreSQL desde el directorio `api`.

  ```bash
  cd api
  npm install --no-audit --no-fund express pg
  ```

  > **Salida esperada.** npm debe instalar Express y `pg` sin errores, actualizar `package.json`, generar `package-lock.json` y crear `node_modules/`. Las opciones `--no-audit --no-fund` evitan mensajes adicionales de auditoría y financiamiento durante el laboratorio.
  {: .lab-note .info .compact}

- {% include step_label.html %} Abre `server.js` y agrega la siguiente implementación.

  ```javascript
  import express from 'express';
  import pg from 'pg';
  import os from 'os';

  const { Pool } = pg;

  const app = express();
  const PORT = Number(process.env.PORT || 3000);

  const pool = new Pool({
    host: process.env.DB_HOST || 'db',
    port: Number(process.env.DB_PORT || 5432),
    user: process.env.DB_USER || 'postgres',
    password: process.env.DB_PASSWORD || 'postgres',
    database: process.env.DB_NAME || 'agenda'
  });

  app.use(express.json());

  app.get('/health', async (_req, res) => {
    try {
      const { rows } = await pool.query('SELECT 1 AS ok');

      return res.json({
        status: 'ok',
        db: rows[0].ok === 1 ? 'up' : 'unknown'
      });
    } catch (_err) {
      return res.status(500).json({
        status: 'error',
        db: 'down'
      });
    }
  });

  app.get('/instance', (_req, res) => {
    res.json({
      hostname: os.hostname(),
      pid: process.pid
    });
  });

  app.get('/usuarios', async (_req, res) => {
    try {
      const { rows } = await pool.query(
        'SELECT id, nombre, email FROM usuarios ORDER BY id DESC'
      );

      return res.json(rows);
    } catch (err) {
      return res.status(500).json({
        error: err.message
      });
    }
  });

  app.post('/usuarios', async (req, res) => {
    const nombre = String(req.body?.nombre || '').trim();
    const email = String(req.body?.email || '').trim();

    if (!nombre || !email) {
      return res.status(400).json({
        error: 'nombre y email son requeridos'
      });
    }

    try {
      const { rows } = await pool.query(
        `INSERT INTO usuarios (nombre, email)
         VALUES ($1, $2)
         RETURNING id, nombre, email`,
        [nombre, email]
      );

      return res.status(201).json(rows[0]);
    } catch (err) {
      if (err.code === '23505') {
        return res.status(409).json({
          error: 'email ya registrado'
        });
      }

      return res.status(500).json({
        error: err.message
      });
    }
  });

  const server = app.listen(PORT, () => {
    console.log(`API escuchando en http://localhost:${PORT}`);
  });

  async function shutdown(signal) {
    console.log(`Recibida señal ${signal}. Cerrando API...`);

    server.close(async () => {
      await pool.end();
      process.exit(0);
    });
  }

  process.on('SIGTERM', () => shutdown('SIGTERM'));
  process.on('SIGINT', () => shutdown('SIGINT'));
  ```

  > **Nota.** El endpoint `/instance` devuelve el hostname del contenedor y será utilizado para comprobar que dos réplicas del servicio API son instancias diferentes.
  {: .lab-note .info .compact}

- {% include step_label.html %} Confirma que existe `package-lock.json` y regresa a la raíz del proyecto.

  ```bash
  ls -la
  cd ..
  ```

  > **Salida esperada.** Dentro de `api/` debe existir `package-lock.json`; en la segunda línea el prompt debe regresar a `lab6-dockercompose`.
  {: .lab-note .info .compact}

{% assign results = site.data.task-results[page.slug].results %}
{% capture r1 %}{{ results[1] }}{% endcapture %}
{% include task-result.html title="Tarea finalizada" content=r1 %}

---

### Tarea 3. Configurar PostgreSQL e inicialización

Definir el esquema y los registros que la imagen oficial de PostgreSQL cargará únicamente durante la primera inicialización del volumen.

#### Tarea 3.1

- {% include step_label.html %} Abre `db/init.sql` y agrega el siguiente contenido.

  ```sql
  CREATE TABLE IF NOT EXISTS usuarios (
    id SERIAL PRIMARY KEY,
    nombre TEXT NOT NULL,
    email TEXT NOT NULL UNIQUE
  );

  INSERT INTO usuarios (nombre, email) VALUES
    ('Ada Lovelace', 'ada@example.com'),
    ('Grace Hopper', 'grace@example.com')
  ON CONFLICT DO NOTHING;
  ```

  > **Nota.** `POSTGRES_DB=agenda` creará directamente la base utilizada por la aplicación, por lo que el script no necesita ejecutar `CREATE DATABASE` ni cambiar manualmente de conexión.
  {: .lab-note .info .compact}

- {% include step_label.html %} Valida el contenido del script.

  ```bash
  cat db/init.sql
  ```

  > **Salida esperada.** Deben mostrarse la tabla `usuarios` y los dos registros iniciales.
  {: .lab-note .info .compact}

{% assign results = site.data.task-results[page.slug].results %}
{% capture r1 %}{{ results[2] }}{% endcapture %}
{% include task-result.html title="Tarea finalizada" content=r1 %}

---

### Tarea 4. Configurar Nginx como reverse proxy

Definir Nginx como único punto de entrada al stack y reenviar tráfico HTTP hacia el nombre de servicio `api` dentro de la red de backend.

#### Tarea 4.1

- {% include step_label.html %} Abre `proxy/nginx.conf` y agrega la siguiente configuración.

  ```nginx
  events {}

  http {
    server {
      listen 80;

      location /health-proxy {
        default_type text/plain;
        return 200 'ok';
      }

      location / {
        proxy_pass http://api:3000;
        proxy_http_version 1.1;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
      }
    }
  }
  ```

  > **Nota.** Dentro de una red Compose, `api` corresponde al nombre del servicio y puede resolverse mediante DNS interno sin conocer el nombre real o la IP del contenedor.
  {: .lab-note .info .compact}

- {% include step_label.html %} Revisa la configuración guardada.

  ```bash
  cat proxy/nginx.conf
  ```

  > **Salida esperada.** Debe existir `/health-proxy` y el upstream de la ruta `/` debe apuntar a `http://api:3000`.
  {: .lab-note .info .compact}

{% assign results = site.data.task-results[page.slug].results %}
{% capture r1 %}{{ results[3] }}{% endcapture %}
{% include task-result.html title="Tarea finalizada" content=r1 %}

---

### Tarea 5. Crear el Dockerfile de la API

Construir una imagen basada en Node.js 24 LTS, instalar dependencias reproducibles y configurar un healthcheck sin agregar paquetes externos.

#### Tarea 5.1

- {% include step_label.html %} Abre `Dockerfile.api` y agrega el siguiente contenido.

  ```dockerfile
  FROM node:24-alpine

  ENV NODE_ENV=production
  ENV PORT=3000

  WORKDIR /app

  COPY api/package*.json ./
  RUN npm ci --omit=dev --no-audit --no-fund

  COPY api ./

  EXPOSE 3000

  HEALTHCHECK --interval=10s --timeout=3s --start-period=5s --retries=3 \
    CMD node -e "fetch('http://127.0.0.1:3000/health').then(r=>{if(!r.ok)process.exit(1)}).catch(()=>process.exit(1))"

  CMD ["node", "server.js"]
  ```

  > **Nota.** El healthcheck consulta `/health`, que a su vez ejecuta `SELECT 1` contra PostgreSQL; por ello el estado `healthy` representa tanto la disponibilidad de la API como la comunicación con la base de datos.
  {: .lab-note .info .compact}

{% assign results = site.data.task-results[page.slug].results %}
{% capture r1 %}{{ results[4] }}{% endcapture %}
{% include task-result.html title="Tarea finalizada" content=r1 %}

---

### Tarea 6. Definir y validar el modelo Docker Compose

Declarar servicios, redes, volumen, healthchecks y dependencias, y validar el modelo resuelto antes de crear recursos.

#### Tarea 6.1

- {% include step_label.html %} Abre `.env` y agrega las variables utilizadas por Compose.

  ```env
  APP_PORT=8080

  POSTGRES_USER=postgres
  POSTGRES_PASSWORD=postgres
  POSTGRES_DB=agenda
  ```

  > **Nota.** `APP_PORT` representa el puerto público de la aplicación en el host. La API continúa escuchando internamente en el puerto 3000.
  {: .lab-note .info .compact}

- {% include step_label.html %} Abre `docker-compose.yml` y agrega el siguiente modelo.

  ```yaml
  services:
    db:
      image: postgres:16-alpine

      environment:
        POSTGRES_USER: ${POSTGRES_USER}
        POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
        POSTGRES_DB: ${POSTGRES_DB}

      volumes:
        - type: volume
          source: db_data
          target: /var/lib/postgresql/data

        - type: bind
          source: ./db/init.sql
          target: /docker-entrypoint-initdb.d/init.sql
          read_only: true

      healthcheck:
        test:
          - CMD-SHELL
          - pg_isready -U ${POSTGRES_USER} -d ${POSTGRES_DB}
        interval: 5s
        timeout: 3s
        retries: 10

      networks:
        - backend-net


    api:
      build:
        context: .
        dockerfile: Dockerfile.api

      image: api-agenda:1.0

      environment:
        DB_HOST: db
        DB_PORT: 5432
        DB_USER: ${POSTGRES_USER}
        DB_PASSWORD: ${POSTGRES_PASSWORD}
        DB_NAME: ${POSTGRES_DB}

      depends_on:
        db:
          condition: service_healthy

      networks:
        - backend-net


    proxy:
      image: nginx:1.30-alpine

      ports:
        - "${APP_PORT}:80"

      volumes:
        - type: bind
          source: ./proxy/nginx.conf
          target: /etc/nginx/nginx.conf
          read_only: true

      depends_on:
        api:
          condition: service_healthy

      networks:
        - frontend-net
        - backend-net


  networks:
    frontend-net:
      driver: bridge

    backend-net:
      driver: bridge
      internal: true


  volumes:
    db_data:
  ```

  > **Nota.** `depends_on` utiliza `condition: service_healthy`, por lo que Compose esperará que PostgreSQL esté saludable antes de iniciar la API y que la API esté saludable antes de iniciar Nginx.
  {: .lab-note .info .compact}

  > **Nota.** No se utiliza `container_name`. Compose administrará los nombres automáticamente, requisito importante para poder escalar el servicio `api`.
  {: .lab-note .info .compact}

  > **Nota para Windows + Git Bash.** En esta práctica los bind mounts se declaran dentro de `docker-compose.yml` mediante rutas relativas como `./db/init.sql` y `./proxy/nginx.conf`. Docker Compose resuelve estas rutas desde el directorio del proyecto, por lo que no es necesario anteponer `MSYS_NO_PATHCONV=1` a los comandos `docker compose`.
  {: .lab-note .info .compact}

- {% include step_label.html %} Valida la sintaxis y la interpolación de variables antes de crear cualquier recurso.

  ```bash
  docker compose config
  ```

  > **Salida esperada.** Compose debe mostrar el modelo normalizado sin errores. Las referencias `${...}` deben aparecer sustituidas por sus valores y los bind mounts deben conservar como destinos Linux `/var/lib/postgresql/data`, `/docker-entrypoint-initdb.d/init.sql` y `/etc/nginx/nginx.conf`.
  {: .lab-note .info .compact}

- {% include step_label.html %} Lista únicamente los servicios detectados por Compose.

  ```bash
  docker compose config --services
  ```

  > **Salida esperada.** Deben aparecer:
  >
  > `db`  
  > `api`  
  > `proxy`
  {: .lab-note .info .compact}

- {% include step_label.html %} Verifica la versión de Docker Compose vX utilizada por el ambiente.

  ```bash
  docker compose version
  ```

  > **Salida esperada.** Debe mostrarse una versión de Docker Compose vX.
  {: .lab-note .info .compact}

{% assign results = site.data.task-results[page.slug].results %}
{% capture r1 %}{{ results[5] }}{% endcapture %}
{% include task-result.html title="Tarea finalizada" content=r1 %}

---

### Tarea 7. Levantar, inspeccionar y validar el stack

Crear toda la arquitectura con un solo comando y utilizar las herramientas de Compose para inspeccionar estado, logs, red, base de datos y endpoints.

#### Tarea 7.1

- {% include step_label.html %} Construye la imagen API y levanta todo el proyecto en segundo plano.

  ```bash
  docker compose up -d --build
  ```

  > **Salida esperada.** Compose debe crear las redes y el volumen, construir `api-agenda:1.0` e iniciar `db`, después `api` y finalmente `proxy` conforme se cumplen los healthchecks. No deben aparecer errores de rutas como `C:/Program Files/Git/...`.
  {: .lab-note .info .compact}


- {% include step_label.html %} Consulta el estado de los servicios.

  ```bash
  docker compose ps
  ```

  > **Salida esperada.** Deben aparecer los servicios `db`, `api` y `proxy` con nombres administrados por Compose. PostgreSQL y API deben alcanzar estado `healthy`; el proxy debe permanecer `Up` y publicar el puerto `8080` del host hacia el puerto `80` del contenedor.
  {: .lab-note .info .compact}


- {% include step_label.html %} Muestra los últimos logs agregados de todos los servicios.

  ```bash
  docker compose logs --tail=20
  ```

  > **Validación.** Debes poder distinguir líneas prefijadas por el nombre de cada servicio. PostgreSQL debe indicar que acepta conexiones y la API que escucha en el puerto 3000.
  {: .lab-note .info .compact}

- {% include step_label.html %} Consulta únicamente los logs de la API.

  ```bash
  docker compose logs --tail=20 api
  ```

  > **Salida esperada.** Debe aparecer el mensaje `API escuchando en http://localhost:3000`.
  {: .lab-note .info .compact}

- {% include step_label.html %} Ejecuta una consulta SQL directamente dentro del servicio `db` utilizando `docker compose exec`.

  ```bash
  docker compose exec db \
    psql -U postgres -d agenda \
    -c "SELECT id, nombre, email FROM usuarios ORDER BY id;"
  ```

  > **Salida esperada.** Deben aparecer `Ada Lovelace` y `Grace Hopper`. Este `docker compose exec` no requiere protección MSYS porque no pasa rutas Linux del contenedor como argumentos de montaje.
  {: .lab-note .info .compact}

- {% include step_label.html %} Revisa las redes y volúmenes creados automáticamente por el proyecto Compose.

  ```bash
  docker network ls | grep -E 'lab6[-_]dockercompose'
  docker volume ls | grep -E 'lab6[-_]dockercompose'
  ```

  > **Salida esperada.** Los nombres deben incluir el nombre del proyecto como prefijo. Dependiendo de la versión de Compose, algunos recursos pueden mostrarse con guiones o guiones bajos en el nombre generado; deben identificarse las redes `frontend-net`, `backend-net` y el volumen `db_data` pertenecientes al proyecto.
  {: .lab-note .info .compact}

- {% include step_label.html %} Comprueba el health endpoint propio de Nginx.

  ```bash
  curl -s http://localhost:8080/health-proxy
  ```

  > **Salida esperada.** Debe mostrarse `ok`.
  {: .lab-note .info .compact}


- {% include step_label.html %} Valida la cadena completa Nginx → API → PostgreSQL.

  ```bash
  curl -s http://localhost:8080/health
  ```

  > **Salida esperada.** Debe recibirse `{"status":"ok","db":"up"}`.
  {: .lab-note .info .compact}

- {% include step_label.html %} Consulta los usuarios a través del único puerto publicado por el stack.

  ```bash
  curl -s http://localhost:8080/usuarios
  ```

  > **Salida esperada.** Debe mostrarse un arreglo JSON con los dos usuarios iniciales.
  {: .lab-note .info .compact}


- {% include step_label.html %} Registra un nuevo usuario a través de Nginx.

  ```bash
  curl -s -X POST http://localhost:8080/usuarios \
    -H "Content-Type: application/json" \
    -d '{"nombre":"Ana","email":"ana@example.com"}'
  ```

  > **Salida esperada.** Debe devolverse un objeto JSON con el nuevo ID, `Ana` y `ana@example.com`.
  {: .lab-note .info .compact}

- {% include step_label.html %} Verifica el registro desde PostgreSQL mediante Compose.

  ```bash
  docker compose exec db \
    psql -U postgres -d agenda \
    -c "SELECT id, nombre, email FROM usuarios ORDER BY id;"
  ```

  > **Resultado esperado.** La consulta debe mostrar ahora tres registros.
  {: .lab-note .info .compact}

- {% include step_label.html %} Comprueba la instancia actual de la API a través del proxy.

  ```bash
  curl -s http://localhost:8080/instance
  ```

  > **Salida esperada.** Debe mostrarse un objeto JSON con `hostname` y `pid`. Guarda mentalmente el hostname para compararlo después del escalado.
  {: .lab-note .info .compact}

{% assign results = site.data.task-results[page.slug].results %}
{% capture r1 %}{{ results[6] }}{% endcapture %}
{% include task-result.html title="Tarea finalizada" content=r1 %}

---

### Tarea 8. Escalar y validar réplicas del servicio API

Crear una segunda réplica de la API, comprobar que Compose administra instancias distintas y regresar posteriormente a una sola réplica.

#### Tarea 8.1

- {% include step_label.html %} Escala el servicio API a dos réplicas.

  ```bash
  docker compose up -d --scale api=2
  ```

  > **Nota.** El servicio no define `container_name`, por lo que Compose puede crear múltiples contenedores asociados al mismo servicio.
  {: .lab-note .info .compact}

- {% include step_label.html %} Consulta las instancias del servicio API.

  ```bash
  docker compose ps api
  ```

  > **Salida esperada.** Deben aparecer dos contenedores correspondientes al servicio `api`, normalmente identificados como las réplicas 1 y 2. Los nombres exactos dependen del nombre del proyecto administrado por Compose.
  {: .lab-note .info .compact}


- {% include step_label.html %} Consulta el hostname de la primera réplica.

  ```bash
  docker compose exec --index 1 api hostname
  ```

  > **Salida esperada.** Debe mostrarse el hostname del contenedor correspondiente al índice `1` del servicio `api`.
  {: .lab-note .info .compact}

- {% include step_label.html %} Consulta el hostname de la segunda réplica.

  ```bash
  docker compose exec --index 2 api hostname
  ```

  > **Salida esperada.** Debe mostrarse el hostname del índice `2`, diferente al obtenido para la primera réplica. Esto confirma que Compose creó dos contenedores distintos.
  {: .lab-note .info .compact}

- {% include step_label.html %} Consulta el estado general después del escalado.

  ```bash
  docker compose ps
  ```

  > **Resultado esperado.** Deben existir dos réplicas de API junto con un único PostgreSQL y un único Nginx.
  {: .lab-note .info .compact}

- {% include step_label.html %} Regresa el servicio API a una sola réplica para observar el escalado inverso.

  ```bash
  docker compose up -d --scale api=1
  ```

  > **Salida esperada.** Compose debe retirar una de las réplicas y conservar una sola instancia del servicio.
  {: .lab-note .info .compact}

- {% include step_label.html %} Confirma el resultado final del escalado.

  ```bash
  docker compose ps api
  ```

  > **Salida esperada.** Debe quedar una sola réplica de `api`.
  {: .lab-note .info .compact}

  > **Importante.** El escalado demuestra que Compose puede crear múltiples contenedores para un mismo servicio y que `--index` permite dirigirse a una réplica específica. La práctica no utiliza las solicitudes realizadas a través de Nginx como prueba de distribución dinámica entre réplicas; para un balanceo dinámico de producción se requiere una configuración y estrategia de resolución adecuadas.
  {: .lab-note .important .compact}

{% assign results = site.data.task-results[page.slug].results %}
{% capture r1 %}{{ results[7] }}{% endcapture %}
{% include task-result.html title="Tarea finalizada" content=r1 %}

---

### Tarea 9. Eliminar el stack y validar la limpieza

Utilizar Compose para eliminar los recursos administrados por el proyecto y comprender la diferencia entre detener el stack y eliminar además sus volúmenes persistentes.

#### Tarea 9.1

- {% include step_label.html %} Revisa una última vez los servicios antes de eliminarlos.

  ```bash
  docker compose ps
  ```

  > **Salida esperada.** Deben aparecer `db`, `api` y `proxy`.
  {: .lab-note .info .compact}

- {% include step_label.html %} Elimina el stack y también el volumen declarado por el proyecto.

  ```bash
  docker compose down -v
  ```

  > **Importante.** La opción `-v` elimina `db_data`; los usuarios almacenados en PostgreSQL se perderán definitivamente. Sin `-v`, el volumen persistiría después de `docker compose down`.
  {: .lab-note .important .compact}

  > **Salida esperada.** Compose debe eliminar contenedores, redes y el volumen del proyecto.
  {: .lab-note .info .compact}


- {% include step_label.html %} Verifica que el proyecto ya no aparezca como stack activo.

  ```bash
  docker compose ps
  docker compose ls
  ```

  > **Salida esperada.** `docker compose ps` no debe mostrar servicios del proyecto y `docker compose ls` no debe listar el proyecto actual como stack en ejecución.
  {: .lab-note .info .compact}

- {% include step_label.html %} Confirma que las redes y el volumen administrados por Compose fueron eliminados.

  ```bash
  docker network ls | grep -E 'lab6[-_]dockercompose' || echo "Redes del proyecto eliminadas"
  docker volume ls | grep -E 'lab6[-_]dockercompose' || echo "Volumen del proyecto eliminado"
  ```

  > **Salida esperada.** Deben mostrarse los mensajes de confirmación si ya no existen recursos con el prefijo del proyecto.
  {: .lab-note .info .compact}

- {% include step_label.html %} Elimina únicamente la imagen personalizada construida para la API.

  ```bash
  docker image rm api-agenda:1.0
  ```

  > **Salida esperada.** Docker debe eliminar la referencia `api-agenda:1.0`. Las imágenes base `postgres:16-alpine` y `nginx:1.30-alpine` pueden conservarse para otras prácticas.
  {: .lab-note .info .compact}

{% assign results = site.data.task-results[page.slug].results %}
{% capture r1 %}{{ results[8] }}{% endcapture %}
{% include task-result.html title="Tarea finalizada" content=r1 %}