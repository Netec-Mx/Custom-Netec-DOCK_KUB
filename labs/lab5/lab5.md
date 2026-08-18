---
layout: lab
title: "Práctica 5. Redes y comunicación entre contenedores"
permalink: /lab5/lab5/
images_base: /labs/lab5/img
duration: "60 minutos"
objective:
  - Aprender a **diseñar, implementar y validar la comunicación entre contenedores** utilizando redes bridge definidas por el usuario en Docker. Construirás una arquitectura multiservicio con **API Node.js (Express)**, **PostgreSQL** y **Nginx como reverse proxy**, distribuidos entre `frontend-net` y `backend-net`, validando **DNS interno**, aislamiento, múltiples redes por contenedor, variables de entorno y comprobaciones de salud.
prerequisites:
  - Visual Studio Code instalado
  - Docker Desktop instalado y en ejecución
  - Git Bash configurado como terminal por defecto en VS Code
  - Conocimientos básicos de Node.js, SQL y Docker
  - Haber completado las prácticas anteriores o conocer imágenes, contenedores, volúmenes y comandos básicos de red
introduction: |
  En aplicaciones multiservicio no todos los componentes necesitan ser accesibles desde el host. Docker permite crear **redes bridge definidas por el usuario** que incorporan resolución DNS interna y aislamiento lógico entre grupos de contenedores.

  En esta práctica implementarás una arquitectura con tres servicios:
  - **PostgreSQL (`db`)** conectado únicamente a `backend-net`, sin publicar el puerto 5432 al host.
  - **API Node.js (`api`)** conectada únicamente a `backend-net`, comunicándose con PostgreSQL mediante el nombre DNS `db`.
  - **Nginx (`proxy`)** conectado simultáneamente a `frontend-net` y `backend-net`, publicando únicamente el puerto 8080 al host y reenviando las solicitudes hacia `api`.

  El objetivo es comprobar que la comunicación depende de las redes compartidas y de los nombres DNS internos, evitando depender de direcciones IP que pueden cambiar cuando los contenedores se recrean.
slug: lab5
lab_number: 5
final_result: >
  Arquitectura de tres contenedores distribuida en dos redes Docker. PostgreSQL permanecerá aislado en `backend-net`, la API se comunicará con la base mediante DNS interno y Nginx actuará como único punto publicado hacia el host. El participante habrá validado resolución de nombres, aislamiento, múltiples redes por contenedor, healthchecks y conectividad extremo a extremo.
notes:
  - Las credenciales utilizadas son únicamente didácticas y no deben reutilizarse en ambientes productivos.
  - Las variables de entorno son apropiadas para este laboratorio, pero no sustituyen un gestor de secretos en producción.
  - Las direcciones IP internas de los contenedores pueden cambiar; por ello se utilizan nombres DNS como `db` y `api`.
  - PostgreSQL utiliza un named volume para conservar sus datos y reutilizar lo aprendido en la práctica anterior.
  - En ambientes productivos se recomienda TLS, usuarios con privilegios mínimos y servicios administrados cuando corresponda.
references:
  - text: Redes en Docker
    url: https://docs.docker.com/engine/network/
  - text: Bridge networks
    url: https://docs.docker.com/engine/network/drivers/bridge/
  - text: Docker network connect
    url: https://docs.docker.com/reference/cli/docker/network/connect/
  - text: Nginx reverse proxy
    url: https://docs.nginx.com/nginx/admin-guide/web-server/reverse-proxy/
  - text: PostgreSQL imagen oficial
    url: https://hub.docker.com/_/postgres
prev: /lab4/lab4
next: /lab6/lab6/
---

---

### Tarea 1. Crear la estructura del proyecto

Preparar los directorios y archivos que representarán los tres componentes de la arquitectura: API, base de datos y reverse proxy.

#### Tarea 1.1

- {% include step_label.html %} Inicia sesión con el usuario asignado y confirma que **Docker Desktop** esté ejecutándose correctamente.

- {% include step_label.html %} Abre **Visual Studio Code (VS Code)** desde el Escritorio, el menú Inicio o el acceso disponible en el equipo.

- {% include step_label.html %} Abre la terminal integrada mediante **View → Terminal**.

- {% include step_label.html %} Selecciona **Git Bash** como shell activo para mantener consistencia con las prácticas anteriores. Los comandos que utilizan rutas internas Linux en montajes ya incluyen la protección necesaria para evitar que MSYS transforme `/var/lib/...`, `/docker-entrypoint-initdb.d/...` o `/etc/nginx/...` en rutas de Windows.

  > **Importante.** En los comandos con bind mounts se utilizará `$(pwd -W)` para obtener una ruta Windows válida del directorio actual, mientras `MSYS_NO_PATHCONV=1 MSYS2_ARG_CONV_EXCL="*"` protege las rutas Linux que pertenecen al contenedor.
  {: .lab-note .important .compact}

- {% include step_label.html %} Navega al directorio `dockerlabs` y valida la ruta actual.

  ```bash
  cd ~/Desktop/dockerlabs
  pwd
  ```

  > **Salida esperada.** La ruta debe finalizar en `dockerlabs`. Si el Escritorio utiliza otra ubicación, ajusta únicamente el primer comando.
  {: .lab-note .info .compact}

- {% include step_label.html %} Crea el directorio de la práctica y entra en él.

  ```bash
  mkdir -p lab5-dockernetworks/{api,db,proxy}
  cd lab5-dockernetworks
  ```

- {% include step_label.html %} Crea los archivos base necesarios para la API, el script SQL, Nginx y la imagen personalizada.

  ```bash
  touch api/package.json
  touch api/server.js
  touch db/init.sql
  touch proxy/nginx.conf
  touch Dockerfile.api
  touch .dockerignore
  ```

- {% include step_label.html %} Verifica que la estructura del proyecto coincida con la siguiente organización.

  ```text
  lab5-dockernetworks/
  ├── api/
  │   ├── package.json
  │   └── server.js
  ├── db/
  │   └── init.sql
  ├── proxy/
  │   └── nginx.conf
  ├── Dockerfile.api
  └── .dockerignore
  ```

- {% include step_label.html %} Agrega el siguiente contenido a `.dockerignore`.

  ```text
  api/node_modules
  node_modules
  .git
  .gitignore
  .vscode
  .DS_Store
  Thumbs.db
  *.log
  npm-debug.log*
  ```

- {% include step_label.html %} Valida la estructura completa y las reglas de exclusión.

  ```bash
  ls -la -R
  cat .dockerignore
  ```

  > **Salida esperada.** Deben existir `api/`, `db/`, `proxy/`, `Dockerfile.api` y `.dockerignore`.
  {: .lab-note .info .compact}

{% assign results = site.data.task-results[page.slug].results %}
{% capture r1 %}{{ results[0] }}{% endcapture %}
{% include task-result.html title="Tarea finalizada" content=r1 %}

---

### Tarea 2. Preparar PostgreSQL y el script de inicialización

Crear el script SQL que PostgreSQL ejecutará al inicializar por primera vez su directorio de datos y definir los registros iniciales utilizados durante las validaciones.

#### Tarea 2.1

- {% include step_label.html %} Abre `db/init.sql` y agrega el siguiente contenido. La base `agenda` será creada mediante la variable `POSTGRES_DB`, por lo que el script sólo necesita crear los objetos dentro de esa base.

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

  > **Nota.** Los archivos de `/docker-entrypoint-initdb.d` se ejecutan cuando PostgreSQL inicializa por primera vez un directorio de datos vacío. Si reutilizas un volumen ya inicializado, modificar `init.sql` no volverá a ejecutar automáticamente el script.
  {: .lab-note .info .compact}

- {% include step_label.html %} Revisa el archivo para confirmar que no existan errores de escritura.

  ```bash
  cat db/init.sql
  ```

  > **Salida esperada.** Debe mostrarse la definición de la tabla `usuarios` seguida de los dos registros iniciales.
  {: .lab-note .info .compact}

{% assign results = site.data.task-results[page.slug].results %}
{% capture r1 %}{{ results[1] }}{% endcapture %}
{% include task-result.html title="Tarea finalizada" content=r1 %}

---

### Tarea 3. Implementar la API Node.js conectada a PostgreSQL

Crear una API Express que utilice `pg.Pool` para comunicarse con PostgreSQL mediante variables de entorno y exponer endpoints de salud, consulta y registro de usuarios.

#### Tarea 3.1

- {% include step_label.html %} Abre `api/package.json` y agrega una definición mínima del proyecto.

  ```json
  {
    "name": "api-agenda",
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

  > **Salida esperada.** npm debe finalizar sin errores, crear `node_modules/` y generar `package-lock.json`. Las opciones `--no-audit --no-fund` evitan mensajes adicionales de auditoría y financiamiento durante el laboratorio; no modifican las dependencias instaladas.
  {: .lab-note .info .compact}

- {% include step_label.html %} Comprueba los archivos creados durante la instalación.

  ```bash
  ls -la
  ```

  > **Salida esperada.** Deben aparecer `package.json`, `package-lock.json`, `server.js` y `node_modules/`.
  {: .lab-note .info .compact}

- {% include step_label.html %} Abre `server.js` y agrega el siguiente código.

  ```javascript
  import express from 'express';
  import pg from 'pg';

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

  app.get('/usuarios', async (_req, res) => {
    try {
      const { rows } = await pool.query(
        'SELECT id, nombre, email FROM usuarios ORDER BY id DESC'
      );

      return res.json(rows);
    } catch (err) {
      return res.status(500).json({ error: err.message });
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
        return res.status(409).json({ error: 'email ya registrado' });
      }

      return res.status(500).json({ error: err.message });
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

  > **Nota.** El valor predeterminado de `DB_HOST` es `db`, porque ese será el nombre del contenedor PostgreSQL dentro de `backend-net`. Docker resolverá ese nombre mediante DNS interno.
  {: .lab-note .info .compact}

- {% include step_label.html %} Regresa a la raíz de la práctica.

  ```bash
  cd ..
  ```

{% assign results = site.data.task-results[page.slug].results %}
{% capture r1 %}{{ results[2] }}{% endcapture %}
{% include task-result.html title="Tarea finalizada" content=r1 %}

---

### Tarea 4. Construir la imagen de la API con HEALTHCHECK

Crear una imagen basada en Node.js 24 LTS e incorporar un `HEALTHCHECK` que compruebe el endpoint `/health` sin instalar herramientas adicionales.

#### Tarea 4.1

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

  > **Nota.** El healthcheck utiliza `fetch` disponible en Node.js 24, por lo que no es necesario instalar `curl` dentro de la imagen.
  {: .lab-note .info .compact}

- {% include step_label.html %} Construye la imagen personalizada de la API desde la raíz del proyecto.

  ```bash
  docker build -f Dockerfile.api -t api-agenda .
  ```

  > **Salida esperada.** BuildKit debe finalizar sin errores y crear `api-agenda:latest`. La instalación debe utilizar el `package-lock.json` existente mediante `npm ci` y no debe requerir herramientas de compilación adicionales.
  {: .lab-note .info .compact}

- {% include step_label.html %} Verifica que la imagen se encuentre disponible.

  ```bash
  docker image ls api-agenda
  ```

  > **Salida esperada.** Debe aparecer `api-agenda` con la etiqueta `latest`.
  {: .lab-note .info .compact}

{% assign results = site.data.task-results[page.slug].results %}
{% capture r1 %}{{ results[3] }}{% endcapture %}
{% include task-result.html title="Tarea finalizada" content=r1 %}

---

### Tarea 5. Crear las redes y levantar PostgreSQL

Crear `backend-net` y `frontend-net`, inspeccionar su configuración y ejecutar PostgreSQL únicamente sobre la red privada de backend.

#### Tarea 5.1

- {% include step_label.html %} Crea las dos redes bridge definidas por el usuario.

  ```bash
  docker network create backend-net
  docker network create frontend-net
  ```

  > **Salida esperada.** Docker debe devolver un identificador para cada red.
  {: .lab-note .info .compact}

- {% include step_label.html %} Lista las redes y confirma que ambas utilizan el driver `bridge`.

  ```bash
  docker network ls | grep -E 'backend-net|frontend-net'
  ```

  > **Salida esperada.** Deben aparecer `backend-net` y `frontend-net` con driver `bridge`.
  {: .lab-note .info .compact}

- {% include step_label.html %} Inspecciona `backend-net` antes de agregar contenedores.

  ```bash
  docker network inspect backend-net
  ```

  > **Validación.** Identifica los atributos `Driver`, `IPAM`, `Subnet` y `Gateway`. La sección `Containers` debe estar inicialmente vacía.
  {: .lab-note .info .compact}

- {% include step_label.html %} Crea un named volume para almacenar los datos de PostgreSQL independientemente del ciclo de vida del contenedor.

  ```bash
  docker volume create pg_data
  ```

  > **Salida esperada.** Docker debe devolver `pg_data`.
  {: .lab-note .info .compact}

- {% include step_label.html %} Ejecuta PostgreSQL únicamente en `backend-net`, sin publicar el puerto 5432 hacia el host.

  ```bash
  MSYS_NO_PATHCONV=1 MSYS2_ARG_CONV_EXCL="*" docker run -d \
    --name db \
    --network backend-net \
    -e POSTGRES_USER=postgres \
    -e POSTGRES_PASSWORD=postgres \
    -e POSTGRES_DB=agenda \
    --mount type=volume,src=pg_data,dst=/var/lib/postgresql/data \
    --mount "type=bind,src=$(pwd -W)/db/init.sql,dst=/docker-entrypoint-initdb.d/init.sql,readonly" \
    --health-cmd="pg_isready -U postgres -d agenda" \
    --health-interval=5s \
    --health-timeout=3s \
    --health-retries=10 \
    postgres:16-alpine
  ```

  > **Nota.** No se utiliza `-p 5432:5432`. PostgreSQL sólo será accesible desde contenedores que compartan `backend-net`.
  {: .lab-note .info .compact}

  > **Importante para Git Bash.** El comando ya incorpora la protección contra conversión de rutas de MSYS. `$(pwd -W)` entrega la ruta Windows del archivo `db/init.sql`, mientras que el prefijo evita que Docker reciba destinos incorrectos como `C:/Program Files/Git/var/lib/postgresql/data`.
  {: .lab-note .important .compact}

- {% include step_label.html %} Revisa el estado de PostgreSQL mientras termina su inicialización.

  {% raw %}
  ```bash
  docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Networks}}\t{{.Ports}}"
  ```
  {% endraw %}

  > **Salida esperada.** `db` debe aparecer conectado únicamente a `backend-net`. En `PORTS` puede mostrarse `5432/tcp`, pero no debe existir una publicación como `0.0.0.0:5432->5432/tcp`.
  {: .lab-note .info .compact}

- {% include step_label.html %} Consulta directamente el estado de salud de PostgreSQL.

  {% raw %}
  ```bash
  docker inspect \
    --format '{{.State.Health.Status}}' \
    db
  ```
  {% endraw %}

  > **Salida esperada.** Debe mostrarse `healthy`. Si todavía aparece `starting`, espera unos segundos y repite el comando.
  {: .lab-note .info .compact}

- {% include step_label.html %} Revisa los últimos logs de PostgreSQL para confirmar que finalizó la inicialización.

  ```bash
  docker logs --tail=30 db
  ```

  > **Salida esperada.** La parte final debe indicar que PostgreSQL está listo para aceptar conexiones. No deben existir errores de inicialización del script SQL.
  {: .lab-note .info .compact}

{% assign results = site.data.task-results[page.slug].results %}
{% capture r1 %}{{ results[4] }}{% endcapture %}
{% include task-result.html title="Tarea finalizada" content=r1 %}

---

### Tarea 6. Levantar la API y validar DNS interno

Ejecutar la API en `backend-net`, comprobar que Docker resuelve el nombre `db`, validar la salud del contenedor y realizar operaciones de lectura y escritura sobre PostgreSQL.

#### Tarea 6.1

- {% include step_label.html %} Ejecuta la API en `backend-net` utilizando el nombre `db` como host PostgreSQL.

  ```bash
  docker run -d \
    --name api \
    --network backend-net \
    -e DB_HOST=db \
    -e DB_PORT=5432 \
    -e DB_USER=postgres \
    -e DB_PASSWORD=postgres \
    -e DB_NAME=agenda \
    api-agenda
  ```

  > **Salida esperada.** Docker debe devolver el identificador del contenedor `api`. No se publica el puerto 3000 al host.
  {: .lab-note .info .compact}

- {% include step_label.html %} Verifica que `db` y `api` estén conectados a la misma red privada.

  {% raw %}
  ```bash
  docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Networks}}\t{{.Ports}}"
  ```
  {% endraw %}

  > **Salida esperada.** Tanto `db` como `api` deben mostrar `backend-net`. Ninguno debe publicar puertos hacia el host.
  {: .lab-note .info .compact}

- {% include step_label.html %} Consulta el estado del `HEALTHCHECK` de la API.

  {% raw %}
  ```bash
  docker inspect \
    --format '{{.State.Health.Status}}' \
    api
  ```
  {% endraw %}

  > **Salida esperada.** Debe mostrarse `healthy`. Esto confirma que la API puede consultar PostgreSQL mediante `db`.
  {: .lab-note .info .compact}

- {% include step_label.html %} Utiliza un contenedor BusyBox temporal para comprobar la resolución DNS de `api` y `db` dentro de `backend-net`.

  ```bash
  docker run --rm \
    --network backend-net \
    busybox \
    sh -c "nslookup api && nslookup db"
  ```

  > **Salida esperada.** Ambos nombres deben resolverse a direcciones IP internas. Esas IP pueden cambiar al recrear los contenedores, por lo que no deben utilizarse directamente en la configuración.
  {: .lab-note .info .compact}

- {% include step_label.html %} Consulta el endpoint `/health` desde un contenedor temporal que comparte `backend-net`.

  ```bash
  docker run --rm \
    --network backend-net \
    busybox \
    wget -qO- http://api:3000/health
  ```

  > **Salida esperada.** Debe recibirse `{"status":"ok","db":"up"}`.
  {: .lab-note .info .compact}

- {% include step_label.html %} Consulta los usuarios iniciales cargados por `init.sql`.

  ```bash
  docker run --rm \
    --network backend-net \
    busybox \
    wget -qO- http://api:3000/usuarios
  ```

  > **Salida esperada.** La respuesta debe incluir al menos a `Ada Lovelace` y `Grace Hopper`.
  {: .lab-note .info .compact}

- {% include step_label.html %} Registra un tercer usuario para confirmar que la API puede escribir en PostgreSQL.

  ```bash
  docker run --rm \
    --network backend-net \
    curlimages/curl \
    curl -s -X POST http://api:3000/usuarios \
      -H "Content-Type: application/json" \
      -d '{"nombre":"Linus Torvalds","email":"linus@example.com"}'
  ```

  > **Salida esperada.** Debe recibirse un objeto JSON con `id`, `nombre` y `email` del usuario recién creado.
  {: .lab-note .info .compact}

- {% include step_label.html %} Consulta nuevamente la lista.

  ```bash
  docker run --rm \
    --network backend-net \
    busybox \
    wget -qO- http://api:3000/usuarios
  ```

  > **Resultado esperado.** La respuesta debe incluir ahora tres usuarios.
  {: .lab-note .info .compact}

{% assign results = site.data.task-results[page.slug].results %}
{% capture r1 %}{{ results[5] }}{% endcapture %}
{% include task-result.html title="Tarea finalizada" content=r1 %}

---

### Tarea 7. Configurar Nginx como reverse proxy en dos redes

Preparar Nginx como único punto de entrada publicado hacia el host y conectarlo a ambas redes antes de iniciarlo, garantizando que pueda resolver correctamente el nombre `api`.

#### Tarea 7.1

- {% include step_label.html %} Abre `proxy/nginx.conf` y agrega la siguiente configuración.

  ```nginx
  events {}

  http {
    server {
      listen 80;

      location /proxy-health {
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

  > **Nota.** `/proxy-health` comprueba únicamente Nginx. En cambio `/health`, cuando se accede a través del proxy, valida la cadena completa `Nginx → API → PostgreSQL`.
  {: .lab-note .info .compact}

- {% include step_label.html %} Crea el contenedor Nginx sin iniciarlo todavía. Se conecta inicialmente a `frontend-net` y publica el puerto 8080.

  ```bash
  MSYS_NO_PATHCONV=1 MSYS2_ARG_CONV_EXCL="*" docker create \
    --name proxy \
    --network frontend-net \
    -p 8080:80 \
    --mount "type=bind,src=$(pwd -W)/proxy/nginx.conf,dst=/etc/nginx/nginx.conf,readonly" \
    nginx:1.30-alpine
  ```

  > **Salida esperada.** Docker debe devolver el identificador del contenedor creado, pero `proxy` todavía no estará ejecutándose.
  {: .lab-note .info .compact}

  > **Importante para Git Bash.** El comando ya utiliza `$(pwd -W)` para el archivo del host y desactiva la conversión automática de MSYS para proteger `/etc/nginx/nginx.conf`, por lo que no es necesario modificarlo ni agregar un prefijo adicional.
  {: .lab-note .important .compact}

- {% include step_label.html %} Conecta el contenedor `proxy` también a `backend-net` antes de iniciarlo.

  ```bash
  docker network connect backend-net proxy
  ```

  > **Nota.** Nginx necesita pertenecer a `backend-net` cuando carga su configuración para poder resolver el upstream `api`.
  {: .lab-note .info .compact}

- {% include step_label.html %} Inicia Nginx ahora que ya pertenece a ambas redes.

  ```bash
  docker start proxy
  ```

  > **Salida esperada.** Docker debe devolver `proxy`.
  {: .lab-note .info .compact}

- {% include step_label.html %} Comprueba las redes y puertos de los tres contenedores.

  {% raw %}
  ```bash
  docker ps --format "table {{.Names}}\t{{.Networks}}\t{{.Ports}}"
  ```
  {% endraw %}

  > **Salida esperada.**
  > - `db` → `backend-net`
  > - `api` → `backend-net`
  > - `proxy` → `frontend-net,backend-net`
  > - sólo `proxy` debe publicar un puerto del host: `8080->80`
  {: .lab-note .info .compact}

- {% include step_label.html %} Inspecciona `backend-net`.

  ```bash
  docker network inspect backend-net
  ```

  > **Validación.** Dentro de `Containers` deben aparecer `db`, `api` y `proxy`.
  {: .lab-note .info .compact}

- {% include step_label.html %} Inspecciona también `frontend-net`.

  ```bash
  docker network inspect frontend-net
  ```

  > **Validación.** Dentro de `Containers` debe aparecer `proxy`; `db` y `api` no deben pertenecer a esta red.
  {: .lab-note .info .compact}

- {% include step_label.html %} Comprueba el endpoint local del reverse proxy.

  ```bash
  curl -s http://localhost:8080/proxy-health
  ```

  > **Salida esperada.** Debe mostrarse `ok`.
  {: .lab-note .info .compact}

- {% include step_label.html %} Comprueba la salud extremo a extremo.

  ```bash
  curl -s http://localhost:8080/health
  ```

  > **Salida esperada.** Debe recibirse `{"status":"ok","db":"up"}`.
  {: .lab-note .info .compact}

- {% include step_label.html %} Consulta los usuarios desde el host utilizando únicamente Nginx.

  ```bash
  curl -s http://localhost:8080/usuarios
  ```

  > **Salida esperada.** Debe mostrarse la lista de usuarios almacenados en PostgreSQL, incluyendo el registro creado previamente.
  {: .lab-note .info .compact}


{% assign results = site.data.task-results[page.slug].results %}
{% capture r1 %}{{ results[6] }}{% endcapture %}
{% include task-result.html title="Tarea finalizada" content=r1 %}

---

### Tarea 8. Validar aislamiento y DNS interno

Comprobar que los servicios sólo pueden resolverse desde redes compartidas y demostrar que PostgreSQL no publica su puerto hacia el host.

#### Tarea 8.1

- {% include step_label.html %} Verifica que PostgreSQL no tenga un puerto publicado en el host.

  ```bash
  docker port db
  ```

  > **Salida esperada.** El comando no debe mostrar ninguna publicación de puerto.
  {: .lab-note .info .compact}

- {% include step_label.html %} Revisa nuevamente la columna de puertos.

  {% raw %}
  ```bash
  docker ps --format "table {{.Names}}\t{{.Ports}}"
  ```
  {% endraw %}

  > **Salida esperada.** `db` puede mostrar `5432/tcp`, pero únicamente `proxy` debe mostrar una publicación como `0.0.0.0:8080->80/tcp`.
  {: .lab-note .info .compact}

- {% include step_label.html %} Intenta resolver `db` desde un contenedor temporal conectado únicamente a `frontend-net`.

  ```bash
  docker run --rm \
    --network frontend-net \
    busybox \
    nslookup db
  ```

  > **Resultado esperado.** La resolución debe fallar porque `db` no comparte `frontend-net`. Un error DNS en este paso representa el comportamiento esperado.
  {: .lab-note .important .compact}

- {% include step_label.html %} Comprueba que el mismo nombre sí puede resolverse desde `backend-net`.

  ```bash
  docker run --rm \
    --network backend-net \
    busybox \
    nslookup db
  ```

  > **Salida esperada.** `db` debe resolverse a una dirección IP interna.
  {: .lab-note .info .compact}

- {% include step_label.html %} Comprueba también que `api` puede resolverse y responder dentro de `backend-net`.

  ```bash
  docker run --rm \
    --network backend-net \
    busybox \
    sh -c "nslookup api && wget -qO- http://api:3000/usuarios"
  ```

  > **Salida esperada.** Debe mostrarse la resolución DNS de `api` seguida de la respuesta JSON del endpoint `/usuarios`.
  {: .lab-note .info .compact}

- {% include step_label.html %} Resume la matriz de conectividad observada.

  <table class="lab-table">
    <thead>
      <tr>
        <th>Origen</th>
        <th>Destino</th>
        <th>Resultado</th>
        <th>Motivo</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>Host</td>
        <td>proxy:8080</td>
        <td>Permitido</td>
        <td>Puerto publicado</td>
      </tr>
      <tr>
        <td>Host</td>
        <td>db:5432</td>
        <td>No publicado</td>
        <td>No existe mapeo de puerto</td>
      </tr>
      <tr>
        <td>frontend-net</td>
        <td>db</td>
        <td>No resuelve</td>
        <td>No comparten red</td>
      </tr>
      <tr>
        <td>backend-net</td>
        <td>db</td>
        <td>Resuelve</td>
        <td>Comparten red</td>
      </tr>
      <tr>
        <td>backend-net</td>
        <td>api</td>
        <td>Resuelve</td>
        <td>Comparten red</td>
      </tr>
      <tr>
        <td>proxy</td>
        <td>api</td>
        <td>Permitido</td>
        <td>Proxy también pertenece a backend-net</td>
      </tr>
    </tbody>
  </table>

{% assign results = site.data.task-results[page.slug].results %}
{% capture r1 %}{{ results[7] }}{% endcapture %}
{% include task-result.html title="Tarea finalizada" content=r1 %}

---

### Tarea 9. Limpiar los recursos creados

Eliminar de manera controlada los contenedores, redes, volumen e imagen personalizada creados durante la práctica sin afectar imágenes base utilizadas por otros laboratorios.

#### Tarea 9.1

- {% include step_label.html %} Elimina los tres contenedores de la arquitectura.

  ```bash
  docker rm -f proxy api db
  ```

  > **Salida esperada.** Docker debe devolver `proxy`, `api` y `db`.
  {: .lab-note .info .compact}

- {% include step_label.html %} Elimina las redes personalizadas después de retirar todos sus contenedores.

  ```bash
  docker network rm backend-net frontend-net
  ```

  > **Salida esperada.** Docker debe devolver los nombres de ambas redes.
  {: .lab-note .info .compact}

- {% include step_label.html %} Elimina el volumen PostgreSQL.

  ```bash
  docker volume rm pg_data
  ```

  > **Importante.** El volumen contiene los usuarios registrados durante el laboratorio. Después de eliminarlo, esos datos ya no podrán recuperarse desde Docker.
  {: .lab-note .important .compact}

  > **Salida esperada.** Docker debe devolver `pg_data`.
  {: .lab-note .info .compact}

- {% include step_label.html %} Elimina únicamente la imagen construida específicamente para la API.

  ```bash
  docker image rm api-agenda
  ```

  > **Salida esperada.** Docker debe eliminar la referencia `api-agenda:latest`.
  {: .lab-note .info .compact}

- {% include step_label.html %} Realiza una validación final.

  ```bash
  docker ps -a --filter name=proxy
  docker ps -a --filter name=api
  docker ps -a --filter name=db
  docker network ls | grep -E 'backend-net|frontend-net' || echo "Redes eliminadas"
  docker volume ls --filter name=pg_data
  ```

  > **Resultado esperado.** No deben permanecer los contenedores, redes ni el volumen creados durante la práctica. Las imágenes `postgres:16-alpine`, `nginx:1.30-alpine`, `busybox` o `curlimages/curl` pueden permanecer en el repositorio local.
  {: .lab-note .important .compact}

{% assign results = site.data.task-results[page.slug].results %}
{% capture r1 %}{{ results[8] }}{% endcapture %}
{% include task-result.html title="Tarea finalizada" content=r1 %}
