---
layout: lab
title: "Práctica 4. Persistencia de datos con volúmenes y bind mounts"
permalink: /lab4/lab4/
images_base: /labs/lab4/img
duration: "60 minutos"
objective:
  - Aprender a **persistir datos** en contenedores Docker usando **named volumes** y **bind mounts**. Extenderás la **Agenda de contactos** para almacenar información en **SQLite**, validarás que los datos sobreviven a la eliminación y recreación de contenedores, inspeccionarás los montajes y habilitarás un flujo de desarrollo del frontend mediante bind mounts desde Visual Studio Code y Git Bash.
prerequisites:
  - Visual Studio Code instalado
  - Docker Desktop instalado y en ejecución
  - Git Bash configurado como terminal por defecto en VS Code
  - Conocimientos básicos de Node.js, HTML y Docker
  - Haber completado las prácticas anteriores o conocer imágenes, contenedores, puertos y comandos básicos de Docker
introduction:
  - Los contenedores poseen una capa escribible asociada a su ciclo de vida; cuando un contenedor se elimina, los datos almacenados únicamente en esa capa dejan de estar disponibles. Docker permite desacoplar los datos mediante **named volumes**, administrados por Docker, y **bind mounts**, que enlazan rutas específicas del host con rutas del contenedor. En esta práctica se utilizará SQLite para demostrar persistencia con un volumen y un bind mount para editar el frontend desde VS Code sin reconstruir la imagen.
slug: lab4
lab_number: 4
final_result: >
  Una Agenda de contactos persistente con SQLite cuyos registros sobreviven a la eliminación y recreación del contenedor gracias a un **named volume**. Además, el estudiante habrá utilizado un **bind mount** para editar el frontend desde el host sin reconstruir la imagen, inspeccionando ambos tipos de montaje y comprendiendo sus diferencias.
notes:
  - Para datos persistentes administrados por Docker se utilizan comúnmente **named volumes**; en arquitecturas de producción también son frecuentes servicios externos de base de datos.
  - SQLite se utiliza aquí como mecanismo didáctico para una aplicación de un solo contenedor. Escenarios distribuidos o con múltiples réplicas suelen utilizar servicios de base de datos externos.
  - El `.dockerignore` reduce el contenido enviado al builder; no controla la persistencia de datos ni sustituye volúmenes o bind mounts.
  - El comando `docker volume rm` elimina el volumen y sus datos. Antes de ejecutarlo debes confirmar que la información almacenada ya no es necesaria.
  - Los comandos globales como `docker system prune` no son necesarios para esta práctica y pueden afectar recursos de otros proyectos.
references:
  - text: Documentación oficial de Volúmenes
    url: https://docs.docker.com/engine/storage/volumes/
  - text: Documentación oficial de Bind mounts
    url: https://docs.docker.com/engine/storage/bind-mounts/
  - text: Dockerfile HEALTHCHECK
    url: https://docs.docker.com/reference/dockerfile/#healthcheck
  - text: Docker --mount
    url: https://docs.docker.com/reference/cli/docker/container/run/#mount
prev: /lab3/lab3
next: /lab5/lab5/
---

---

### Tarea 1. Preparar la estructura del proyecto

Crear el directorio de trabajo y los archivos base de la aplicación, además de preparar `.dockerignore` para evitar copiar dependencias locales y archivos innecesarios durante la construcción de la imagen.

#### Tarea 1.1

- {% include step_label.html %} Inicia sesión con el usuario asignado y confirma que **Docker Desktop** se encuentre iniciado. No es necesario utilizar una cuenta administrativa si Docker ya está correctamente configurado para el usuario.

- {% include step_label.html %} Abre **Visual Studio Code (VS Code)** desde el Escritorio, el menú Inicio o el acceso disponible en el equipo. El editor se utilizará para crear el backend, frontend y Dockerfile de la práctica.

- {% include step_label.html %} Abre la terminal integrada mediante **View → Terminal**. Mantener la terminal dentro de VS Code facilita trabajar sobre la misma estructura de archivos que aparece en el explorador.

- {% include step_label.html %} Selecciona **Git Bash** como terminal activa. La sintaxis utilizada en los comandos de esta práctica está preparada para Bash.

- {% include step_label.html %} Navega al directorio `dockerlabs` utilizado en las prácticas anteriores y valida la ruta actual.

  ```bash
  cd ~/Desktop/dockerlabs
  pwd
  ```

  > **Salida esperada.** La ruta debe finalizar en `dockerlabs`. Si el Escritorio utiliza otra ubicación, ajusta únicamente el primer comando.
  {: .lab-note .info .compact}

- {% include step_label.html %} Crea el directorio `lab4-dockervolumes`, entra en él y genera los subdirectorios que utilizará la aplicación.

  ```bash
  mkdir -p lab4-dockervolumes/{backend,frontend,data}
  cd lab4-dockervolumes
  ```

  > **Nota.** `backend` contendrá Node.js y SQLite, `frontend` almacenará la interfaz estática y `data` se utilizará únicamente durante la prueba local.
  {: .lab-note .info .compact}

- {% include step_label.html %} Crea los archivos iniciales del proyecto y el Dockerfile.

  ```bash
  touch backend/package.json
  touch backend/server.js
  touch frontend/index.html
  touch .dockerignore
  touch Dockerfile
  ```

- {% include step_label.html %} Comprueba que la estructura básica coincida con la siguiente organización.

  ```text
  lab4-dockervolumes/
  ├── backend/
  │   ├── package.json
  │   └── server.js
  ├── frontend/
  │   └── index.html
  ├── data/
  ├── .dockerignore
  └── Dockerfile
  ```

- {% include step_label.html %} Agrega el siguiente contenido a `.dockerignore`. Las dependencias de Node.js deben instalarse dentro de la imagen para el entorno Linux del contenedor y no copiarse desde Windows.

  ```text
  backend/node_modules
  frontend/node_modules
  node_modules
  data
  .git
  .gitignore
  .vscode
  .DS_Store
  Thumbs.db
  *.log
  npm-debug.log*
  ```

  > **Importante.** Se excluye `data/` para evitar incorporar accidentalmente una base SQLite local dentro de la imagen. Los datos del contenedor se proporcionarán posteriormente mediante un montaje.
  {: .lab-note .important .compact}

- {% include step_label.html %} Valida la estructura creada y el contenido de `.dockerignore`.

  ```bash
  ls -la -R
  cat .dockerignore
  ```

  > **Salida esperada.** Debes identificar `backend/`, `frontend/`, `data/`, `Dockerfile` y `.dockerignore`, además de las reglas de exclusión recién configuradas.
  {: .lab-note .info .compact}

{% assign results = site.data.task-results[page.slug].results %}
{% capture r1 %}{{ results[0] }}{% endcapture %}
{% include task-result.html title="Tarea finalizada" content=r1 %}

---

### Tarea 2. Implementar el backend Node.js con SQLite

Crear una API REST con Express y SQLite, inicializar automáticamente el esquema y exponer un endpoint `/health` que compruebe tanto la aplicación como el acceso a la base de datos.

#### Tarea 2.1

- {% include step_label.html %} Abre `backend/package.json` y agrega una definición mínima del proyecto. SQLite se utilizará mediante el módulo `node:sqlite` incluido en Node.js 24, por lo que no es necesario instalar paquetes SQLite externos ni compilar bindings nativos.

  ```json
  {
    "name": "agenda-persistente",
    "version": "1.0.0",
    "private": true,
    "main": "server.js",
    "scripts": {
      "start": "node --no-warnings server.js"
    },
    "dependencies": {
      "express": "4.21.2"
    }
  }
  ```

  > **Nota.** La opción `--no-warnings` mantiene limpia la salida del laboratorio al utilizar `node:sqlite`. No modifica el funcionamiento de SQLite ni oculta errores de ejecución de la aplicación.
  {: .lab-note .info .compact}

- {% include step_label.html %} Entra al directorio `backend`, elimina cualquier instalación anterior que pudiera conservar y genera nuevamente las dependencias y el archivo `package-lock.json`.

  ```bash
  cd backend
  rm -rf node_modules package-lock.json
  npm install --no-audit --no-fund
  ```

  > **Salida esperada.** npm debe finalizar sin errores y crear `node_modules/` y `package-lock.json`. La instalación no debe ejecutar `node-gyp`, solicitar Python ni mostrar mensajes de auditoría o funding.
  {: .lab-note .info .compact}

- {% include step_label.html %} Verifica los archivos resultantes y confirma que Express sea la única dependencia directa instalada por npm.

  ```bash
  ls -la
  npm ls --depth=0
  ```

  > **Salida esperada.** Deben aparecer `package.json`, `package-lock.json`, `server.js` y `node_modules/`. `npm ls --depth=0` debe mostrar `express@4.21.2` y no debe listar `sqlite3` ni `better-sqlite3`.
  {: .lab-note .info .compact}

- {% include step_label.html %} Abre `server.js` y agrega el siguiente código. La variable `DB_DIR` permite utilizar `../data` durante la ejecución local y `/app/data` cuando la aplicación se ejecute dentro del contenedor.

  ```javascript
  const express = require('express');
  const { DatabaseSync } = require('node:sqlite');
  const path = require('path');
  const fs = require('fs');

  const app = express();
  const PORT = process.env.PORT || 3000;
  const DB_DIR = process.env.DB_DIR || path.join(__dirname, '..', 'data');
  const DB_PATH = path.join(DB_DIR, 'contactos.db');

  fs.mkdirSync(DB_DIR, { recursive: true });

  app.use(express.json());
  app.use(express.static(path.join(__dirname, '..', 'frontend')));

  let db;

  try {
    db = new DatabaseSync(DB_PATH);

    db.exec(`
      CREATE TABLE IF NOT EXISTS contactos (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        nombre TEXT NOT NULL,
        telefono TEXT NOT NULL
      )
    `);

    console.log(`SQLite conectado en ${DB_PATH}`);
  } catch (err) {
    console.error('Error al abrir SQLite:', err.message);
    process.exit(1);
  }

  app.get('/health', (req, res) => {
    try {
      db.prepare('SELECT 1 AS ok').get();

      res.json({
        status: 'ok',
        db: 'up'
      });
    } catch (err) {
      res.status(500).json({
        status: 'error',
        db: 'down'
      });
    }
  });

  app.get('/api/contactos', (req, res) => {
    try {
      const rows = db
        .prepare('SELECT id, nombre, telefono FROM contactos ORDER BY id DESC')
        .all();

      res.json(rows);
    } catch (err) {
      res.status(500).json({ error: err.message });
    }
  });

  app.post('/api/contactos', (req, res) => {
    const nombre = String(req.body?.nombre || '').trim();
    const telefono = String(req.body?.telefono || '').trim();

    if (!nombre || !telefono) {
      return res.status(400).json({
        error: 'nombre y telefono son requeridos'
      });
    }

    try {
      const result = db
        .prepare('INSERT INTO contactos (nombre, telefono) VALUES (?, ?)')
        .run(nombre, telefono);

      res.status(201).json({
        id: Number(result.lastInsertRowid),
        nombre,
        telefono
      });
    } catch (err) {
      res.status(500).json({ error: err.message });
    }
  });

  app.delete('/api/contactos/:id', (req, res) => {
    const id = Number(req.params.id);

    if (!Number.isInteger(id) || id <= 0) {
      return res.status(400).json({ error: 'id invalido' });
    }

    try {
      const result = db
        .prepare('DELETE FROM contactos WHERE id = ?')
        .run(id);

      if (Number(result.changes) === 0) {
        return res.status(404).json({ error: 'contacto no encontrado' });
      }

      res.json({ deleted: Number(result.changes) });
    } catch (err) {
      res.status(500).json({ error: err.message });
    }
  });

  const server = app.listen(PORT, () => {
    console.log(`Servidor escuchando en http://localhost:${PORT}`);
  });

  function shutdown(signal) {
    console.log(`Recibida señal ${signal}. Cerrando aplicación...`);

    server.close(() => {
      db.close();
      process.exit(0);
    });
  }

  process.on('SIGTERM', () => shutdown('SIGTERM'));
  process.on('SIGINT', () => shutdown('SIGINT'));
  ```

  > **Nota.** El endpoint `/health` ejecuta una consulta real contra SQLite. Una respuesta satisfactoria confirma simultáneamente que Express está disponible y que la base de datos puede responder.
  {: .lab-note .info .compact}

- {% include step_label.html %} Ejecuta la aplicación mediante el script definido en `package.json` para comprobar el backend antes de construir la imagen Docker.

  ```bash
  node server.js
  ```

  > **Salida esperada.** Deben aparecer mensajes similares a `SQLite conectado en .../data/contactos.db` y `Servidor escuchando en http://localhost:3000`, sin errores de bindings, `node-gyp`, Python ni advertencias de SQLite.
  {: .lab-note .info .compact}

- {% include step_label.html %} Abre una segunda terminal Git Bash y valida los endpoints de salud y contactos mientras el servidor permanece en ejecución.

  ```bash
  curl -s http://localhost:3000/health
  ```

  ```bash
  curl -s http://localhost:3000/api/contactos
  ```

  > **Salida esperada.** `/health` debe devolver `{"status":"ok","db":"up"}` y `/api/contactos` debe devolver `[]` si todavía no se han creado registros.
  {: .lab-note .info .compact}

- {% include step_label.html %} Regresa a la terminal donde se ejecuta Node.js y presiona **CTRL + C** para detener la aplicación local.

- {% include step_label.html %} Elimina la base SQLite creada durante la prueba local. Esto permite iniciar posteriormente la demostración Docker con almacenamiento vacío y distinguir los datos locales de los almacenados en el named volume.

  ```bash
  cd ..
  rm -f data/contactos.db
  ```

  > **Salida esperada.** El directorio `data/` debe permanecer, pero `contactos.db` ya no debe existir.
  {: .lab-note .info .compact}

{% assign results = site.data.task-results[page.slug].results %}
{% capture r1 %}{{ results[1] }}{% endcapture %}
{% include task-result.html title="Tarea finalizada" content=r1 %}

---

### Tarea 3. Crear el frontend y validar la aplicación local

Implementar una interfaz HTML sencilla que consuma la API, sanitice los valores mostrados y permita registrar y eliminar contactos sin introducir frameworks adicionales.

#### Tarea 3.1

- {% include step_label.html %} Abre `frontend/index.html` y agrega el siguiente contenido. El frontend utiliza `fetch` para comunicarse con la API servida desde el mismo origen.

  ```html
  <!DOCTYPE html>
  <html lang="es">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Agenda Persistente</title>

    <style>
      body {
        font-family: system-ui, sans-serif;
        max-width: 720px;
        margin: 2rem auto;
        padding: 0 1rem;
      }

      table {
        width: 100%;
        border-collapse: collapse;
        margin-top: 1rem;
      }

      th, td {
        border: 1px solid #ddd;
        padding: 8px;
        text-align: left;
      }

      th {
        background: #f6f8fa;
      }

      .row {
        display: flex;
        gap: .5rem;
      }

      input {
        flex: 1;
        padding: .5rem;
      }

      button {
        padding: .5rem .75rem;
        cursor: pointer;
      }
    </style>
  </head>

  <body>
    <h1>Agenda Persistente (SQLite + Docker)</h1>

    <div class="row">
      <input type="text" id="nombre" placeholder="Nombre" />
      <input type="text" id="telefono" placeholder="Teléfono" />
      <button id="agregar">Agregar</button>
    </div>

    <table>
      <thead>
        <tr>
          <th>ID</th>
          <th>Nombre</th>
          <th>Teléfono</th>
          <th>Acciones</th>
        </tr>
      </thead>
      <tbody id="tbody"></tbody>
    </table>

    <script>
      const tbody = document.getElementById('tbody');
      const nombre = document.getElementById('nombre');
      const telefono = document.getElementById('telefono');
      const agregar = document.getElementById('agregar');

      function escapeHtml(str) {
        return String(str)
          .replaceAll('&', '&amp;')
          .replaceAll('<', '&lt;')
          .replaceAll('>', '&gt;')
          .replaceAll('"', '&quot;')
          .replaceAll("'", '&#039;');
      }

      async function cargar() {
        const res = await fetch('/api/contactos');

        if (!res.ok) {
          alert('No fue posible cargar los contactos');
          return;
        }

        const data = await res.json();

        tbody.innerHTML = data.map(c => `
          <tr>
            <td>${c.id}</td>
            <td>${escapeHtml(c.nombre)}</td>
            <td>${escapeHtml(c.telefono)}</td>
            <td>
              <button onclick="eliminar(${c.id})">Eliminar</button>
            </td>
          </tr>
        `).join('');
      }

      async function eliminar(id) {
        const res = await fetch('/api/contactos/' + id, {
          method: 'DELETE'
        });

        if (!res.ok) {
          alert('No fue posible eliminar el contacto');
          return;
        }

        await cargar();
      }

      agregar.addEventListener('click', async () => {
        const payload = {
          nombre: nombre.value.trim(),
          telefono: telefono.value.trim()
        };

        if (!payload.nombre || !payload.telefono) {
          alert('Completa ambos campos');
          return;
        }

        const res = await fetch('/api/contactos', {
          method: 'POST',
          headers: {
            'Content-Type': 'application/json'
          },
          body: JSON.stringify(payload)
        });

        if (!res.ok) {
          alert('No fue posible registrar el contacto');
          return;
        }

        nombre.value = '';
        telefono.value = '';

        await cargar();
      });

      cargar();
    </script>
  </body>
  </html>
  ```

- {% include step_label.html %} Ejecuta nuevamente la aplicación desde el directorio `backend` para validar que el frontend es servido correctamente.

  ```bash
  cd backend
  node server.js
  ```

- {% include step_label.html %} Abre Google Chrome y navega a la aplicación.

  ```text
  http://localhost:3000
  ```

  > **Salida esperada.** Debe mostrarse la interfaz **Agenda Persistente (SQLite + Docker)** con los campos Nombre y Teléfono, el botón Agregar y la tabla.
  {: .lab-note .info .compact}

- {% include step_label.html %} Registra un contacto de prueba desde el navegador y comprueba que aparezca inmediatamente en la tabla.

  > **Resultado esperado.** La tabla debe mostrar un registro con ID, nombre, teléfono y botón Eliminar.
  {: .lab-note .info .compact}

- {% include step_label.html %} Detén nuevamente el servidor con **CTRL + C** y elimina la base creada durante esta segunda prueba local.

  ```bash
  cd ..
  rm -f data/contactos.db
  ```

  > **Importante.** A partir de la siguiente tarea, la persistencia se probará exclusivamente dentro de Docker para que los resultados del named volume sean claros.
  {: .lab-note .important .compact}

{% assign results = site.data.task-results[page.slug].results %}
{% capture r1 %}{{ results[2] }}{% endcapture %}
{% include task-result.html title="Tarea finalizada" content=r1 %}

---

### Tarea 4. Construir la imagen con HEALTHCHECK

Crear una imagen basada en Node.js 24 LTS, instalar dependencias reproducibles y configurar un `HEALTHCHECK` que utilice el propio runtime Node.js para verificar el endpoint `/health`.

#### Tarea 4.1

- {% include step_label.html %} Abre `Dockerfile` desde la raíz de `lab4-dockervolumes` y agrega el siguiente contenido.

  ```dockerfile
  FROM node:24-bookworm-slim

  ENV NODE_ENV=production
  ENV PORT=3000
  ENV DB_DIR=/app/data

  WORKDIR /app

  COPY backend/package*.json ./backend/

  RUN cd backend && npm ci --omit=dev --no-audit --no-fund

  COPY backend ./backend
  COPY frontend ./frontend

  RUN mkdir -p /app/data

  EXPOSE 3000

  HEALTHCHECK --interval=10s --timeout=3s --start-period=5s --retries=3 \
    CMD node -e "fetch('http://127.0.0.1:3000/health').then(r=>{if(!r.ok)process.exit(1)}).catch(()=>process.exit(1))"

  CMD ["node", "--no-warnings", "backend/server.js"]
  ```

  > **Nota.** El healthcheck utiliza `fetch` incluido en Node.js 24 y la aplicación usa `node:sqlite`, por lo que la imagen no necesita `curl`, Python, compiladores ni librerías SQLite externas.
  {: .lab-note .info .compact}

  > **Importante.** El Dockerfile no declara `VOLUME`. Los montajes se crearán explícitamente con `docker run --mount` para distinguir de forma clara named volumes y bind mounts.
  {: .lab-note .important .compact}

- {% include step_label.html %} Construye la imagen utilizando la caché normal de Docker.

  ```bash
  docker build -t agenda-persistente .
  ```

  > **Salida esperada.** BuildKit debe finalizar sin errores y crear `agenda-persistente:latest`. Durante `npm ci` no deben aparecer ejecuciones de `node-gyp`, solicitudes de Python ni errores de compilación de bindings nativos.
  {: .lab-note .info .compact}

- {% include step_label.html %} Verifica que la imagen se encuentre disponible localmente.

  ```bash
  docker image ls agenda-persistente
  ```

  > **Salida esperada.** Debe mostrarse una fila para `agenda-persistente` con la etiqueta `latest`.
  {: .lab-note .info .compact}

{% assign results = site.data.task-results[page.slug].results %}
{% capture r1 %}{{ results[3] }}{% endcapture %}
{% include task-result.html title="Tarea finalizada" content=r1 %}

---

### Tarea 5. Persistir SQLite mediante un named volume

Crear un volumen administrado por Docker, montarlo en `/app/data`, registrar información y demostrar que la base SQLite continúa existiendo aunque el contenedor se elimine y se cree nuevamente.

#### Tarea 5.1

- {% include step_label.html %} Crea el named volume `agenda_data` que almacenará la base SQLite independientemente del ciclo de vida del contenedor.

  ```bash
  docker volume create agenda_data
  ```

  > **Salida esperada.** Docker debe devolver `agenda_data`.
  {: .lab-note .info .compact}

- {% include step_label.html %} Lista e inspecciona el volumen para observar los metadatos administrados por Docker.

  ```bash
  docker volume ls
  docker volume inspect agenda_data
  ```

  > **Validación.** Localiza los atributos `Name`, `Driver` y `Mountpoint`. Docker administra físicamente el volumen y la aplicación sólo necesita conocer la ruta `/app/data` dentro del contenedor.
  {: .lab-note .info .compact}

- {% include step_label.html %} Ejecuta la aplicación montando `agenda_data` en `/app/data`. La sintaxis `--mount` declara explícitamente que se está utilizando un volumen Docker.

  ```bash
  MSYS_NO_PATHCONV=1 MSYS2_ARG_CONV_EXCL="*" docker run -d \
    --name agenda \
    -p 3000:3000 \
    -e PORT=3000 \
    -e DB_DIR=/app/data \
    --mount type=volume,src=agenda_data,dst=/app/data \
    agenda-persistente
  ```

  > **Salida esperada.** Docker debe devolver el identificador del contenedor y `agenda` debe aparecer en ejecución.
  {: .lab-note .info .compact}

- {% include step_label.html %} Consulta el estado del contenedor inmediatamente después de iniciar. Durante los primeros segundos el healthcheck puede aparecer como `starting`.

  ```bash
  docker ps --filter name=agenda
  ```

  > **Salida esperada.** Debe aparecer `agenda` con estado `Up`. El estado de salud puede cambiar de `health: starting` a `healthy` después de ejecutar correctamente el healthcheck.
  {: .lab-note .info .compact}

- {% include step_label.html %} Espera unos segundos y consulta directamente el estado registrado por el `HEALTHCHECK`.

  {%raw%}
  ```bash
  docker inspect \
    --format '{{.State.Health.Status}}' \
    agenda
  ```
  {%endraw%}

  > **Salida esperada.** Debe mostrarse `healthy`. Si todavía aparece `starting`, espera unos segundos y repite el comando.
  {: .lab-note .info .compact}

- {% include step_label.html %} Consulta los logs de la aplicación y confirma la ruta utilizada por SQLite dentro del contenedor.

  ```bash
  docker logs agenda
  ```

  > **Salida esperada.** Deben aparecer mensajes similares a `SQLite conectado en /app/data/contactos.db` y `Servidor escuchando en http://localhost:3000`.
  {: .lab-note .info .compact}

- {% include step_label.html %} Valida manualmente el endpoint de salud y la lista inicial de contactos.

  ```bash
  curl -s http://localhost:3000/health
  ```

  ```bash
  curl -s http://localhost:3000/api/contactos
  ```

  > **Salida esperada.** `/health` debe devolver `{"status":"ok","db":"up"}` y la lista de contactos debe ser `[]` al comenzar con un volumen nuevo.
  {: .lab-note .info .compact}

- {% include step_label.html %} Registra un contacto desde la línea de comandos para crear información que pueda utilizarse en la prueba de persistencia.

  ```bash
  curl -s -X POST http://localhost:3000/api/contactos \
    -H "Content-Type: application/json" \
    -d '{"nombre":"Ana","telefono":"555-111-2222"}'
  ```

  > **Salida esperada.** Debe recibirse un JSON con `id`, `nombre` y `telefono`, normalmente utilizando `1` como primer identificador del volumen nuevo.
  {: .lab-note .info .compact}

- {% include step_label.html %} Abre la aplicación en Google Chrome y registra al menos un segundo contacto desde la interfaz.

  ```text
  http://localhost:3000
  ```

  > **Resultado esperado.** La tabla debe mostrar el contacto registrado mediante CLI y cualquier contacto adicional capturado desde el navegador.
  {: .lab-note .info .compact}

- {% include step_label.html %} Comprueba físicamente que SQLite creó su archivo dentro de la ruta montada.

  ```bash
  MSYS_NO_PATHCONV=1 MSYS2_ARG_CONV_EXCL="*" docker exec agenda ls -lh /app/data
  ```

  > **Salida esperada.** Debe existir `/app/data/contactos.db` con un tamaño mayor que cero.
  {: .lab-note .info .compact}

- {% include step_label.html %} Inspecciona los montajes asociados al contenedor y localiza el named volume.

  {%raw%}
  ```bash
  docker inspect \
    --format '{{range .Mounts}}{{println .Type .Name .Destination}}{{end}}' \
    agenda
  ```
  {%endraw%}

  > **Salida esperada.** Debe mostrarse una línea equivalente a `volume agenda_data /app/data`.
  {: .lab-note .info .compact}

- {% include step_label.html %} Elimina el contenedor para demostrar que el volumen posee un ciclo de vida independiente.

  ```bash
  docker rm -f agenda
  ```

  > **Salida esperada.** Docker debe devolver `agenda`.
  {: .lab-note .info .compact}

- {% include step_label.html %} Confirma que el contenedor dejó de existir pero que `agenda_data` continúa disponible.

  ```bash
  docker ps -a --filter name=agenda
  docker volume ls --filter name=agenda_data
  ```

  > **Resultado esperado.** No debe aparecer el contenedor `agenda`, pero el volumen `agenda_data` debe seguir listado.
  {: .lab-note .important .compact}

- {% include step_label.html %} Crea un nuevo contenedor utilizando exactamente el mismo volumen.

  ```bash
  MSYS_NO_PATHCONV=1 MSYS2_ARG_CONV_EXCL="*" docker run -d \
    --name agenda \
    -p 3000:3000 \
    -e PORT=3000 \
    -e DB_DIR=/app/data \
    --mount type=volume,src=agenda_data,dst=/app/data \
    agenda-persistente
  ```

- {% include step_label.html %} Consulta nuevamente la API para verificar que los contactos sobrevivieron a la eliminación del primer contenedor.

  ```bash
  curl -s http://localhost:3000/api/contactos
  ```

  > **Salida esperada.** Deben aparecer los contactos registrados anteriormente. Esto demuestra que los datos pertenecen al volumen `agenda_data` y no al contenedor eliminado.
  {: .lab-note .important .compact}

- {% include step_label.html %} Comprueba también la persistencia desde el navegador.

  ```text
  http://localhost:3000
  ```

  > **Salida esperada.** La tabla debe continuar mostrando los contactos creados antes de recrear el contenedor.
  {: .lab-note .info .compact}

{% assign results = site.data.task-results[page.slug].results %}
{% capture r1 %}{{ results[4] }}{% endcapture %}
{% include task-result.html title="Tarea finalizada" content=r1 %}

---

### Tarea 6. Utilizar un bind mount para desarrollo del frontend

Montar el directorio `frontend` del host directamente sobre `/app/frontend` para modificar archivos desde VS Code y observar los cambios en el navegador sin reconstruir la imagen.

#### Tarea 6.1

- {% include step_label.html %} Elimina el contenedor actual, pero conserva `agenda_data`. Los contactos continuarán almacenados en el volumen mientras se prepara el contenedor de desarrollo.

  ```bash
  docker rm -f agenda
  ```

  > **Salida esperada.** Docker debe devolver `agenda`; el volumen no debe eliminarse.
  {: .lab-note .info .compact}

- {% include step_label.html %} Ejecuta un nuevo contenedor combinando un **bind mount** para el frontend y el **named volume** existente para SQLite. Esta combinación permite editar archivos desde el host sin perder los datos persistentes.

  ```bash
  MSYS_NO_PATHCONV=1 MSYS2_ARG_CONV_EXCL="*" docker run -d \
    --name agenda-dev \
    -p 3001:3000 \
    -e PORT=3000 \
    -e DB_DIR=/app/data \
    --mount type=bind,src="$(pwd)/frontend",dst=/app/frontend \
    --mount type=volume,src=agenda_data,dst=/app/data \
    agenda-persistente
  ```

  > **Nota.** El primer montaje es de tipo `bind` porque su origen es una ruta del host. El segundo es de tipo `volume` porque utiliza `agenda_data`, administrado por Docker.
  {: .lab-note .info .compact}

  > **Nota para Git Bash.** Si el entorno transforma incorrectamente rutas y Docker rechaza el montaje, ejecuta el mismo comando precedido por `MSYS_NO_PATHCONV=1 MSYS2_ARG_CONV_EXCL="*"`.
  {: .lab-note .info .compact}

- {% include step_label.html %} Inspecciona los mounts del contenedor para observar los dos tipos utilizados simultáneamente.

  {%raw%}
  ```bash
  docker inspect \
    --format '{{range .Mounts}}{{println .Type .Source "->" .Destination}}{{end}}' \
    agenda-dev
  ```
  {%endraw%}

  > **Salida esperada.** Deben aparecer dos líneas: una de tipo `bind` dirigida a `/app/frontend` y otra de tipo `volume` dirigida a `/app/data`.
  {: .lab-note .info .compact}

- {% include step_label.html %} Abre `frontend/index.html` en VS Code y modifica únicamente el texto del elemento `<h1>`. Por ejemplo, cambia el encabezado por `Agenda Persistente - Desarrollo`.

  > **Importante.** No necesitas reconstruir la imagen porque Express lee los archivos estáticos directamente desde el directorio que ahora está enlazado al host.
  {: .lab-note .important .compact}

- {% include step_label.html %} Abre o actualiza la aplicación en Google Chrome utilizando el puerto asignado al contenedor de desarrollo.

  ```text
  http://localhost:3001
  ```

  > **Salida esperada.** El nuevo título debe aparecer inmediatamente después de actualizar el navegador, sin ejecutar `docker build`.
  {: .lab-note .info .compact}

- {% include step_label.html %} Comprueba que los contactos creados durante la prueba del named volume continúan disponibles aunque el frontend provenga ahora de un bind mount.

  > **Resultado esperado.** La tabla debe conservar los contactos existentes porque `/app/data` sigue asociado al named volume `agenda_data`.
  {: .lab-note .info .compact}

- {% include step_label.html %} Revisa la siguiente comparación para consolidar la diferencia entre los dos mecanismos utilizados.

  <table class="lab-table">
    <thead>
      <tr>
        <th>Característica</th>
        <th>Named volume</th>
        <th>Bind mount</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>Origen</td>
        <td>Administrado por Docker</td>
        <td>Ruta específica del host</td>
      </tr>
      <tr>
        <td>Ejemplo de esta práctica</td>
        <td><code>agenda_data</code></td>
        <td><code>./frontend</code></td>
      </tr>
      <tr>
        <td>Destino</td>
        <td><code>/app/data</code></td>
        <td><code>/app/frontend</code></td>
      </tr>
      <tr>
        <td>Uso demostrado</td>
        <td>Persistencia de SQLite</td>
        <td>Edición del frontend sin rebuild</td>
      </tr>
      <tr>
        <td>Dependencia del host</td>
        <td>Baja</td>
        <td>Alta, depende de una ruta local</td>
      </tr>
    </tbody>
  </table>

{% assign results = site.data.task-results[page.slug].results %}
{% capture r1 %}{{ results[5] }}{% endcapture %}
{% include task-result.html title="Tarea finalizada" content=r1 %}

---

### Tarea 7. Limpiar y validar el ciclo de vida del almacenamiento

Eliminar de manera controlada los recursos creados durante la práctica, observando que borrar un contenedor no elimina un named volume y que eliminar el volumen sí destruye permanentemente los datos almacenados.

#### Tarea 7.1

- {% include step_label.html %} Elimina el contenedor de desarrollo para liberar el puerto y desmontar tanto el bind mount como el named volume.

  ```bash
  docker rm -f agenda-dev
  ```

  > **Salida esperada.** Docker debe devolver `agenda-dev`.
  {: .lab-note .info .compact}

- {% include step_label.html %} Comprueba que el volumen continúa existiendo aunque ya no haya un contenedor utilizando sus datos.

  ```bash
  docker volume ls --filter name=agenda_data
  docker volume inspect agenda_data
  ```

  > **Resultado esperado.** `agenda_data` debe continuar disponible y su información de inspección debe seguir mostrando el volumen administrado por Docker.
  {: .lab-note .info .compact}

- {% include step_label.html %} Antes de eliminar el volumen, utiliza un contenedor temporal para confirmar que el archivo SQLite todavía existe dentro del almacenamiento persistente.

  ```bash
  MSYS_NO_PATHCONV=1 MSYS2_ARG_CONV_EXCL="*" docker run --rm \
    --mount type=volume,src=agenda_data,dst=/data \
    node:24-bookworm-slim \
    sh -c "ls -lh /data && test -f /data/contactos.db"
  ```

  > **Salida esperada.** Debe aparecer `contactos.db`. El contenedor temporal se eliminará automáticamente al finalizar debido a `--rm`, pero `agenda_data` permanecerá intacto.
  {: .lab-note .info .compact}

- {% include step_label.html %} Elimina el named volume únicamente después de confirmar que ya no necesitas los datos de la práctica.

  ```bash
  docker volume rm agenda_data
  ```

  > **Importante.** Este comando elimina permanentemente el almacenamiento persistente utilizado por SQLite. Los contactos registrados durante el laboratorio dejarán de existir.
  {: .lab-note .important .compact}

  > **Salida esperada.** Docker debe devolver `agenda_data`.
  {: .lab-note .info .compact}

- {% include step_label.html %} Verifica que no permanezcan contenedores ni el volumen utilizado durante la práctica.

  ```bash
  docker ps -a --filter name=agenda
  docker volume ls --filter name=agenda_data
  ```

  > **Resultado esperado.** No deben aparecer `agenda`, `agenda-dev` ni `agenda_data`. La imagen `agenda-persistente` puede permanecer localmente para utilizarse en prácticas posteriores.
  {: .lab-note .important .compact}

{% assign results = site.data.task-results[page.slug].results %}
{% capture r1 %}{{ results[6] }}{% endcapture %}
{% include task-result.html title="Tarea finalizada" content=r1 %}