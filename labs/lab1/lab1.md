---
layout: lab
title: "Práctica 1. Despliegue de una aplicación Node.js simple con Docker"
permalink: /lab1/lab1/
images_base: /labs/lab1/img
duration: "60 minutos"
objective:
  - El objetivo de esta práctica es que el participante aprenda a crear, validar y contenerizar una aplicación simple en **Node.js con Express** que actúe como una agenda de contactos, junto con un frontend HTML básico. Al finalizar, el estudiante comprenderá cómo construir imágenes, ejecutar y administrar contenedores, consultar registros, inspeccionar su configuración y validar una aplicación de forma local con Docker.
prerequisites:
  - Visual Studio Code instalado
  - Extensión de **Docker** instalada en VS Code (opcional pero recomendable)
  - Git Bash configurado como terminal por defecto en VS Code
  - Docker Desktop instalado y en ejecución
  - Node.js **24.x LTS** o una versión LTS posterior compatible
  - Navegador web (Chrome, Edge o Firefox)
introduction:
  - En esta práctica construiremos una aplicación **Agenda de contactos** que almacenará los datos únicamente en memoria. El backend estará desarrollado con **Node.js + Express**, mientras que el frontend utilizará HTML, CSS y JavaScript para administrar los contactos. Después de validar la aplicación localmente, se creará una imagen Docker y se ejecutará como contenedor para explorar su ciclo de vida, registros, archivos internos, configuración y consumo básico de recursos.
slug: lab1
lab_number: 1
final_result: >
  Al finalizar la práctica, habrás desplegado exitosamente una aplicación **Node.js + Express + HTML** dentro de un contenedor Docker. También habrás construido una imagen, publicado el puerto de la aplicación, consultado logs, ejecutado comandos dentro del contenedor, inspeccionado su configuración y administrado su ciclo de vida.
notes:
  - Esta práctica no usa base de datos; los contactos se almacenan únicamente en memoria y se pierden cuando termina el proceso de Node.js.
  - El frontend se sirve desde el mismo backend, por lo que navegador y API comparten origen y no es necesario configurar CORS.
  - La imagen utiliza **Node.js 24 LTS** sobre Alpine para trabajar con una versión LTS vigente y mantener una base compacta.
  - La práctica conserva el contenedor después de detenerlo para poder observar la diferencia entre un contenedor en ejecución y uno detenido antes de eliminarlo manualmente.
references:
  - text: Documentación oficial Docker
    url: https://docs.docker.com/
  - text: Express.js - Getting Started
    url: https://expressjs.com/es/starter/installing.html
  - text: Node.js
    url: https://nodejs.org/es
  - text: Guía de imágenes oficiales Node.js en Docker Hub
    url: https://hub.docker.com/_/node
prev: /lab12/lab12
next: /lab2/lab2/
---

---

### Tarea 1. Preparar el entorno de trabajo

Preparar las herramientas y la estructura de directorios que se utilizarán durante la práctica, verificando desde el inicio que Docker, Node.js y npm estén disponibles antes de crear la aplicación.

#### Tarea 1.1

- {% include step_label.html %} Inicia sesión en el equipo asignado con un usuario que pueda ejecutar Docker Desktop y trabajar con archivos dentro de su perfil. Los privilegios administrativos pueden ser necesarios para iniciar o autorizar componentes de Docker Desktop en Windows.

- {% include step_label.html %} Abre **Visual Studio Code (VS Code)** desde el Escritorio, el menú Inicio o el acceso disponible en el equipo. VS Code se utilizará tanto para editar los archivos del proyecto como para ejecutar los comandos desde una terminal integrada.

- {% include step_label.html %} En **VS Code**, abre la terminal integrada desde el menú **View → Terminal**. Mantener la terminal dentro del editor facilita trabajar sobre los mismos directorios que se muestran en el explorador de archivos del proyecto.  

- {% include step_label.html %} Selecciona **Git Bash** como shell activo. Esta práctica utiliza sintaxis de Bash para navegar entre directorios, crear archivos y ejecutar comandos Docker de manera consistente en Windows.  

- {% include step_label.html %} Verifica que el cliente de **Docker** esté instalado y accesible desde la terminal. El comando mostrará la versión disponible; además, asegúrate de que Docker Desktop se encuentre iniciado antes de continuar.

  ```bash
  docker --version
  ```

  > **Salida esperada.** Se mostrará una línea similar a `Docker version XX.XX.X, build XXXXXXX`. El número exacto puede variar según la versión instalada en el equipo.
  {: .lab-note .info .compact}


- {% include step_label.html %} Verifica las versiones de **Node.js** y **npm**. La aplicación se probará primero directamente en el host antes de construir la imagen, por lo que ambas herramientas deben responder correctamente.

  ```bash
  node -v
  ```

  > **Salida esperada.** Debe mostrarse una versión LTS compatible, preferentemente `v24.x.x` para mantener consistencia con la imagen utilizada posteriormente en el Dockerfile.
  {: .lab-note .info .compact}


  ```bash
  npm -v
  ```

  > **Salida esperada.** Se mostrará la versión de npm instalada junto con Node.js. El número puede variar y no necesita coincidir exactamente con una versión específica.
  {: .lab-note .info .compact}


- {% include step_label.html %} Crea la estructura base del proyecto dentro del directorio **Desktop**. El uso de `mkdir -p` permite crear directorios intermedios sin fallar si `dockerlabs` ya existe de una ejecución anterior.

  > **Importante.** Si el equipo utiliza una ruta distinta para el Escritorio, ajusta únicamente el primer comando `cd` y conserva el resto de la estructura.
  {: .lab-note .important .compact}

  ```bash
  cd ~/Desktop
  mkdir -p dockerlabs/lab1-acontactos/{frontend,backend}
  cd dockerlabs/lab1-acontactos
  ```

- {% include step_label.html %} Verifica recursivamente la estructura creada. El resultado debe permitir identificar los directorios `frontend` y `backend` dentro de `lab1-acontactos` antes de comenzar a crear archivos.

  ```bash
  ls -la -R
  ```

  > **Salida esperada.** Dentro de `lab1-acontactos` deben aparecer los directorios `backend/` y `frontend/`; inicialmente ambos estarán vacíos.
  {: .lab-note .info .compact}


#### Tarea 1.2

- {% include step_label.html %} Abre en **VS Code** el directorio `dockerlabs` para trabajar con todos los archivos de la práctica desde el explorador del editor y evitar crear archivos accidentalmente fuera de la estructura del curso.

  > **Nota.** Utiliza el icono para abrir directorios como se muestra en la imagen.
  {: .lab-note .info .compact}


- {% include step_label.html %} Selecciona **Open Folder** para abrir el selector de directorios de VS Code y ubicar la carpeta creada en el paso anterior.  

- {% include step_label.html %} Navega al directorio **dockerlabs** ubicado en el Escritorio y selecciona **Select Folder**. Con ello, VS Code establecerá ese directorio como espacio de trabajo para las prácticas.

  > **Nota.** Si VS Code muestra la confirmación de confianza del espacio de trabajo, selecciona **Yes, I trust the authors** únicamente porque se trata de archivos creados localmente durante esta práctica.
  {: .lab-note .info .compact}

- {% include step_label.html %} Comprueba en el explorador de VS Code que se visualice `lab1-acontactos` con los subdirectorios `backend` y `frontend`. Esta validación confirma que el editor está trabajando sobre la estructura correcta.  

{% assign results = site.data["task-results"][page.slug].results %}
{% capture r1 %}{{ results[0] }}{% endcapture %}
{% include task-result.html title="Tarea finalizada" content=r1 %}

---

### Tarea 2. Crear y validar el backend en Node.js

Implementar un servidor **Express** que administre contactos mediante operaciones CRUD, sirva el frontend estático y pueda validarse localmente antes de introducir Docker en el flujo.

#### Tarea 2.1

- {% include step_label.html %} Abre una terminal integrada y navega al directorio **backend** de la práctica. Los siguientes comandos de npm deben ejecutarse dentro de este directorio para que los archivos de dependencias queden separados del frontend.

  ```bash
  cd ~/Desktop/dockerlabs/lab1-acontactos/backend
  ```

  > **Salida esperada.** El prompt de Git Bash debe indicar que el directorio actual termina en `lab1-acontactos/backend`.
  {: .lab-note .info .compact}

- {% include step_label.html %} Inicializa un proyecto de **Node.js** e instala **Express**. `npm init -y` creará `package.json`, mientras que la instalación de Express generará también `package-lock.json` y el directorio local `node_modules`.

  ```bash
  npm init -y
  npm install express
  ```

  > **Salida esperada.** El directorio `backend` debe contener `package.json`, `package-lock.json` y `node_modules/`. npm debe finalizar sin errores de instalación.
  {: .lab-note .info .compact}

- {% include step_label.html %} Crea el archivo `server.js` y ábrelo en VS Code. Este archivo contendrá el servidor Express, las rutas de la API y la configuración para servir los archivos del frontend.

  ```bash
  touch server.js
  code server.js
  ```

- {% include step_label.html %} Copia el siguiente contenido en **`server.js`**. El código implementa una API REST sencilla y conserva los contactos en memoria para mantener el laboratorio enfocado en Docker y no introducir todavía una base de datos.

  - **Servidor Express** ejecutándose en el puerto **3000**.
  - **Frontend estático** servido desde la carpeta `../frontend`.
  - **Array en memoria** que guarda contactos con los campos `id`, `nombre` y `telefono`.
  - **GET `/contactos`** para listar los contactos registrados.
  - **POST `/contactos`** para crear un contacto validando los campos obligatorios.
  - **PUT `/contactos/:id`** para actualizar un contacto existente.
  - **DELETE `/contactos/:id`** para eliminar un contacto por identificador.
  - **GET `/`** para entregar `index.html` como página principal.

  ```js
  const express = require('express');
  const path = require('path');

  const app = express();
  const PORT = 3000;

  app.use(express.json());
  app.use(express.urlencoded({ extended: true }));

  // Servir frontend
  const publicDir = path.join(__dirname, '../frontend');
  app.use(express.static(publicDir));

  let contactos = [];
  let nextId = 1;

  // Listar contactos
  app.get('/contactos', (req, res) => {
    res.json(contactos);
  });

  // Crear contacto
  app.post('/contactos', (req, res) => {
    const { nombre, telefono } = req.body;

    if (!nombre || !telefono) {
      return res.status(400).json({ mensaje: 'Faltan campos' });
    }

    const nuevo = { id: nextId++, nombre, telefono };
    contactos.push(nuevo);
    res.status(201).json(nuevo);
  });

  // Actualizar contacto
  app.put('/contactos/:id', (req, res) => {
    const id = Number(req.params.id);
    const { nombre, telefono } = req.body;
    const idx = contactos.findIndex(c => c.id === id);

    if (idx === -1) {
      return res.status(404).json({ mensaje: 'No encontrado' });
    }

    if (!nombre || !telefono) {
      return res.status(400).json({ mensaje: 'Faltan campos' });
    }

    contactos[idx] = { id, nombre, telefono };
    res.json(contactos[idx]);
  });

  // Borrar contacto
  app.delete('/contactos/:id', (req, res) => {
    const id = Number(req.params.id);
    const idx = contactos.findIndex(c => c.id === id);

    if (idx === -1) {
      return res.status(404).json({ mensaje: 'No encontrado' });
    }

    const eliminado = contactos.splice(idx, 1)[0];
    res.json(eliminado);
  });

  app.get('/', (req, res) => {
    res.sendFile(path.join(publicDir, 'index.html'));
  });

  app.listen(PORT, () => {
    console.log(`Servidor escuchando en http://localhost:${PORT}`);
  });
  ```

- {% include step_label.html %} Ejecuta el servidor directamente con Node.js desde el directorio `backend`. Esta prueba permite confirmar que el código funciona antes de construir una imagen y evita atribuir a Docker errores que pertenezcan a la aplicación.

  ```bash
  node server.js
  ```

  > **Salida esperada.** La terminal debe permanecer ocupada por el proceso y mostrar `Servidor escuchando en http://localhost:3000`.
  {: .lab-note .info .compact}

- {% include step_label.html %} Mantén el servidor en ejecución y abre una segunda terminal en VS Code. Desde ella envía una solicitud HTTP `POST` para registrar un contacto y comprobar que Express recibe correctamente contenido JSON.

  ```bash
  curl -X POST http://localhost:3000/contactos \
    -H "Content-Type: application/json" \
    -d '{"nombre":"Skywalker","telefono":"123456789"}'
  ```

  > **Salida esperada.** La respuesta debe ser similar a `{"id":1,"nombre":"Skywalker","telefono":"123456789"}`. El identificador se genera automáticamente en memoria.
  {: .lab-note .info .compact}

- {% include step_label.html %} Abre en Google Chrome el endpoint de consulta para verificar desde el navegador que el contacto almacenado puede recuperarse mediante una solicitud HTTP `GET`.

  ```text
  http://localhost:3000/contactos
  ```

- {% include step_label.html %} Comprueba que el navegador muestre un arreglo JSON con el contacto creado previamente. Esto valida la ruta `GET /contactos` y confirma que los datos permanecen en memoria mientras el proceso de Node.js continúa activo.

  > **Salida esperada.** Debe mostrarse un arreglo similar a `[{"id":1,"nombre":"Skywalker","telefono":"123456789"}]`.
  {: .lab-note .info .compact}

- {% include step_label.html %} Regresa a la terminal donde se ejecuta `node server.js` y presiona **CTRL + C**. El proceso se detendrá y, debido a que la aplicación todavía no usa persistencia, los contactos almacenados en memoria se perderán.

{% assign results = site.data["task-results"][page.slug].results %}
{% capture r1 %}{{ results[1] }}{% endcapture %}
{% include task-result.html title="Tarea finalizada" content=r1 %}

---

### Tarea 3. Crear el frontend

Construir una interfaz **HTML/CSS/JavaScript** que consuma la API del backend para crear, consultar, actualizar y eliminar contactos desde el navegador.

#### Tarea 3.1

- {% include step_label.html %} Navega al directorio `frontend`, crea los archivos base y abre `index.html`. Mantener HTML, CSS y JavaScript separados facilita reconocer después cómo Docker copia los recursos estáticos a la imagen.

  ```bash
  cd ../frontend
  touch index.html style.css app.js
  code index.html
  ```

  > **Salida esperada.** En el explorador de VS Code deben aparecer `index.html`, `style.css` y `app.js` dentro del directorio `frontend`.
  {: .lab-note .info .compact}

- {% include step_label.html %} Copia el siguiente código dentro de `index.html`. La página define el formulario, la tabla donde se renderizarán los contactos y las referencias al archivo de estilos y al código JavaScript.

  ```html
  <!DOCTYPE html>
  <html lang="es">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Agenda de Contactos</title>
    <link rel="stylesheet" href="style.css">
  </head>
  <body>
    <h1>Agenda de Contactos</h1>

    <form id="form">
      <input type="hidden" id="id" />
      <input type="text" id="nombre" placeholder="Nombre" required />
      <input type="text" id="telefono" placeholder="Teléfono" required />
      <button type="submit" id="btn-guardar">Agregar</button>
      <button type="button" id="btn-cancelar" style="display:none;">Cancelar</button>
    </form>

    <table border="1">
      <thead>
        <tr>
          <th>Nombre</th>
          <th>Teléfono</th>
          <th>Acciones</th>
        </tr>
      </thead>
      <tbody id="tabla"></tbody>
    </table>

    <script src="app.js"></script>
  </body>
  </html>
  ```

- {% include step_label.html %} Abre `style.css` y agrega los estilos siguientes. Estos estilos únicamente mejoran la presentación visual; la lógica de comunicación con el backend permanecerá en `app.js`.

  ```bash
  code style.css
  ```

  ```css
  /* Estilos generales */
  body {
    font-family: Arial, Helvetica, sans-serif;
    background: #f5f7fa;
    margin: 0;
    padding: 20px;
    color: #333;
  }

  /* Título */
  h1 {
    text-align: center;
    color: #2c3e50;
    margin-bottom: 20px;
  }

  /* Formulario */
  form {
    display: flex;
    justify-content: center;
    gap: 10px;
    margin-bottom: 20px;
  }

  form input {
    padding: 10px;
    border: 1px solid #ccc;
    border-radius: 6px;
    outline: none;
    transition: border-color 0.2s;
  }

  form input:focus {
    border-color: #2980b9;
  }

  form button {
    padding: 10px 20px;
    background: #2980b9;
    color: #fff;
    border: none;
    border-radius: 6px;
    cursor: pointer;
    transition: background 0.2s;
  }

  form button:hover {
    background: #1f6391;
  }

  /* Tabla */
  table {
    width: 60%;
    margin: 0 auto;
    border-collapse: collapse;
    background: #fff;
    box-shadow: 0 2px 8px rgba(0,0,0,0.1);
    border-radius: 8px;
    overflow: hidden;
  }

  thead {
    background: #2980b9;
    color: #fff;
  }

  th, td {
    padding: 12px 15px;
    text-align: center;
    border-bottom: 1px solid #ddd;
  }

  tbody tr:hover {
    background: #f0f8ff;
  }
  ```

- {% include step_label.html %} Abre el archivo `app.js`. Este archivo implementará el consumo de la API mediante `fetch`, actualizará la tabla y gestionará las acciones de edición y eliminación desde la interfaz.

  ```bash
  code app.js
  ```

- {% include step_label.html %} Copia el siguiente contenido en `app.js`. Después de cada renderizado se asignan listeners a los botones dinámicos de edición y borrado; el código también escapa los valores mostrados para evitar insertarlos directamente como HTML sin sanitización básica.

  ```js
  const form = document.getElementById('form');
  const tabla = document.getElementById('tabla');
  const idEl = document.getElementById('id');
  const nombreEl = document.getElementById('nombre');
  const telEl = document.getElementById('telefono');
  const btnGuardar = document.getElementById('btn-guardar');
  const btnCancelar = document.getElementById('btn-cancelar');

  async function cargarContactos() {
    const res = await fetch('/contactos');
    const contactos = await res.json();

    tabla.innerHTML = contactos.map(c => `
      <tr>
        <td>${escapeHtml(c.nombre)}</td>
        <td>${escapeHtml(c.telefono)}</td>
        <td>
          <button data-id="${c.id}" class="btn-editar">Editar</button>
          <button data-id="${c.id}" class="btn-borrar">Borrar</button>
        </td>
      </tr>
    `).join('');

    // Asignar eventos a los botones creados durante el renderizado.
    tabla.querySelectorAll('.btn-editar').forEach(btn => {
      btn.addEventListener('click', () => activarEdicion(btn.dataset.id, contactos));
    });

    tabla.querySelectorAll('.btn-borrar').forEach(btn => {
      btn.addEventListener('click', () => borrarContacto(btn.dataset.id));
    });
  }

  form.addEventListener('submit', async (e) => {
    e.preventDefault();

    const payload = {
      nombre: nombreEl.value.trim(),
      telefono: telEl.value.trim()
    };

    if (!payload.nombre || !payload.telefono) {
      alert('Nombre y Teléfono son obligatorios');
      return;
    }

    if (!idEl.value) {
      const res = await fetch('/contactos', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(payload)
      });

      if (!res.ok) {
        return alert('Error al crear');
      }
    } else {
      const res = await fetch(`/contactos/${idEl.value}`, {
        method: 'PUT',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(payload)
      });

      if (!res.ok) {
        return alert('Error al actualizar');
      }
    }

    resetForm();
    await cargarContactos();
  });

  btnCancelar.addEventListener('click', () => resetForm());

  function activarEdicion(id, contactosCache) {
    const c = contactosCache.find(x => String(x.id) === String(id));

    if (!c) {
      return;
    }

    idEl.value = c.id;
    nombreEl.value = c.nombre;
    telEl.value = c.telefono;

    btnGuardar.textContent = 'Actualizar';
    btnCancelar.style.display = 'inline-block';
  }

  async function borrarContacto(id) {
    if (!confirm('¿Eliminar este contacto?')) {
      return;
    }

    const res = await fetch(`/contactos/${id}`, { method: 'DELETE' });

    if (!res.ok) {
      return alert('Error al borrar');
    }

    await cargarContactos();
  }

  function resetForm() {
    idEl.value = '';
    nombreEl.value = '';
    telEl.value = '';
    btnGuardar.textContent = 'Agregar';
    btnCancelar.style.display = 'none';
  }

  function escapeHtml(str) {
    return String(str)
      .replaceAll('&', '&amp;')
      .replaceAll('<', '&lt;')
      .replaceAll('>', '&gt;')
      .replaceAll('"', '&quot;')
      .replaceAll("'", '&#039;');
  }

  cargarContactos();
  ```

{% assign results = site.data["task-results"][page.slug].results %}
{% capture r1 %}{{ results[2] }}{% endcapture %}
{% include task-result.html title="Tarea finalizada" content=r1 %}

---

### Tarea 4. Construir, ejecutar e inspeccionar el contenedor Docker

Crear una imagen reproducible de la aplicación, ejecutar un contenedor con publicación de puertos y utilizar comandos básicos de Docker para comprobar su estado, registros, archivos internos, configuración y ciclo de vida.

#### Tarea 4.1

- {% include step_label.html %} Regresa al directorio raíz `lab1-acontactos` y crea un archivo llamado **`.dockerignore`**. Este archivo evita enviar al contexto de construcción dependencias locales y otros elementos que no son necesarios dentro de la imagen.

  ```bash
  cd ..
  touch .dockerignore
  code .dockerignore
  ```

- {% include step_label.html %} Agrega el siguiente contenido a `.dockerignore`. Excluir `backend/node_modules` es especialmente importante porque las dependencias deben instalarse dentro de la imagen para el entorno Linux del contenedor y no copiarse desde el host.

  ```text
  backend/node_modules
  .git
  .gitignore
  README.md
  *.log
  ```

  > **Nota.** `.dockerignore` reduce el contexto enviado al builder y evita copiar archivos innecesarios. Su funcionamiento es similar al propósito de `.gitignore`, pero aplicado al contexto de construcción de Docker.
  {: .lab-note .info .compact}

- {% include step_label.html %} Crea el archivo **Dockerfile** en la raíz de `lab1-acontactos`. Mantenerlo junto a `backend` y `frontend` permitirá utilizar ambos directorios como parte del mismo contexto de construcción.

  ```bash
  touch Dockerfile
  code Dockerfile
  ```

- {% include step_label.html %} Copia el siguiente contenido en el Dockerfile. Se utilizará **Node.js 24 LTS sobre Alpine**, se instalarán únicamente dependencias de producción con `npm ci --omit=dev` y posteriormente se copiarán el backend y el frontend.

  ```dockerfile
  FROM node:24-alpine

  WORKDIR /app

  # Copiar primero los archivos de dependencias para aprovechar la caché.
  COPY backend/package*.json ./backend/

  # Instalar de forma reproducible únicamente dependencias de producción.
  RUN cd backend && npm ci --omit=dev

  # Copiar el código de la aplicación.
  COPY backend ./backend
  COPY frontend ./frontend

  EXPOSE 3000

  CMD ["node", "backend/server.js"]
  ```

  > **Importante.** `EXPOSE 3000` documenta el puerto utilizado por la aplicación dentro de la imagen, pero no publica automáticamente ese puerto en el host. La publicación se realizará posteriormente con `docker run -p`.
  {: .lab-note .important .compact}

- {% include step_label.html %} Construye la imagen utilizando como contexto el directorio actual. La etiqueta `agenda-contactos` permitirá identificar fácilmente la imagen en los comandos posteriores.

  ```bash
  docker build -t agenda-contactos .
  ```

  > **Salida esperada.** La construcción debe finalizar sin errores y mostrar que la imagen fue creada y etiquetada como `agenda-contactos:latest`. En instalaciones modernas Docker utilizará BuildKit para procesar las capas.
  {: .lab-note .info .compact}

- {% include step_label.html %} Lista las imágenes locales para confirmar que el resultado del proceso de construcción quedó registrado en el motor de Docker.

  ```bash
  docker image ls
  ```

  > **Salida esperada.** Debe aparecer una fila cuyo repositorio sea `agenda-contactos` y cuya etiqueta sea `latest`. El identificador y el tamaño dependen del entorno.
  {: .lab-note .info .compact}

  > **Nota.** `docker images` continúa siendo un alias válido de `docker image ls`, pero en esta práctica se utiliza la sintaxis organizada por objeto para familiarizarse con comandos como `docker image`, `docker container`, `docker network` y `docker volume`.
  {: .lab-note .info .compact}

- {% include step_label.html %} Ejecuta un contenedor en segundo plano a partir de la imagen creada. `-d` libera la terminal, `-p 3000:3000` publica el puerto y `--name agenda` asigna un nombre estable para usarlo en los siguientes comandos.

  ```bash
  docker run -d -p 3000:3000 --name agenda agenda-contactos
  ```

  > **Salida esperada.** Docker debe devolver un identificador hexadecimal largo correspondiente al nuevo contenedor.
  {: .lab-note .info .compact}

- {% include step_label.html %} Verifica que el contenedor aparezca entre los contenedores activos. Comprueba especialmente las columnas **STATUS**, **PORTS** y **NAMES**.

  ```bash
  docker ps
  ```

  > **Salida esperada.** El contenedor `agenda` debe aparecer con estado `Up` y con un mapeo de puerto equivalente a `0.0.0.0:3000->3000/tcp`.
  {: .lab-note .info .compact}

- {% include step_label.html %} Consulta los registros generados por la aplicación dentro del contenedor. Docker captura la salida estándar del proceso principal, por lo que debe ser posible recuperar el mismo mensaje observado cuando se ejecutó `node server.js` directamente en el host.

  ```bash
  docker logs agenda
  ```

  > **Salida esperada.** Debe mostrarse `Servidor escuchando en http://localhost:3000`.
  {: .lab-note .info .compact}

- {% include step_label.html %} Abre Google Chrome y accede a la aplicación publicada desde el contenedor. El navegador utiliza el puerto `3000` del host, mientras Docker redirige el tráfico al puerto `3000` dentro del contenedor.

  ```text
  http://localhost:3000
  ```

  > **Salida esperada.** Debe mostrarse la interfaz **Agenda de Contactos** con el formulario, la tabla vacía y los botones disponibles para administrar contactos.
  {: .lab-note .info .compact}

- {% include step_label.html %} Registra uno o más contactos desde la aplicación para comprobar que frontend y backend funcionan conjuntamente dentro del contenedor.

  <table class="lab-table">
    <thead>
      <tr>
        <th>Nombre</th>
        <th>Teléfono</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>Optimus</td>
        <td>2837018302</td>
      </tr>
      <tr>
        <td>Firestorm</td>
        <td>2929201832</td>
      </tr>
    </tbody>
  </table>

  > **Salida esperada.** Cada contacto agregado debe aparecer como una nueva fila de la tabla y permanecer disponible mientras el proceso de la aplicación continúe ejecutándose.
  {: .lab-note .info .compact}

#### Tarea 4.2

- {% include step_label.html %} Ejecuta un comando dentro del contenedor para consultar la versión de Node.js realmente disponible en la imagen. `docker exec` permite iniciar procesos adicionales dentro de un contenedor que ya se encuentra en ejecución.

  ```bash
  docker exec agenda node --version
  ```

  > **Salida esperada.** Debe mostrarse una versión `v24.x.x`, correspondiente a la línea Node.js 24 utilizada como imagen base.
  {: .lab-note .info .compact}

- {% include step_label.html %} Examina el directorio de trabajo del contenedor para comprobar que el backend y el frontend fueron copiados durante la construcción de la imagen.

  ```bash
  docker exec agenda ls -la //app
  ```

  > **Salida esperada.** Deben aparecer los directorios `backend` y `frontend` dentro de `/app`.
  {: .lab-note .info .compact}

- {% include step_label.html %} Consulta información detallada del contenedor mediante `docker inspect`. El resultado contiene la configuración completa almacenada por Docker, por lo que en esta práctica sólo debes identificar algunos bloques importantes.

  ```bash
  docker inspect agenda
  ```

  > **Validación.** Localiza en la salida las secciones `State`, `Config` y `NetworkSettings`. No es necesario interpretar todavía todos sus atributos; el objetivo es reconocer que Docker mantiene metadatos detallados de cada contenedor.
  {: .lab-note .info .compact}

- {% include step_label.html %} Observa durante unos segundos el consumo básico de recursos del contenedor con `docker stats`. Este comando permite visualizar CPU, memoria, tráfico de red y operaciones de entrada/salida en tiempo real.

  ```bash
  docker stats agenda
  ```

  > **Salida esperada.** Se mostrará una tabla actualizada periódicamente con métricas del contenedor `agenda`. Presiona **CTRL + C** después de observar los valores para regresar a la terminal.
  {: .lab-note .info .compact}

- {% include step_label.html %} Detén el contenedor de forma controlada. Como en esta versión no se utilizó `--rm`, Docker conservará el contenedor después de detenerlo para poder analizar su estado antes de eliminarlo.

  ```bash
  docker stop agenda
  ```

  > **Salida esperada.** Docker debe devolver el nombre `agenda`, indicando que el contenedor recibió la orden de detención.
  {: .lab-note .info .compact}

- {% include step_label.html %} Ejecuta `docker ps` para comprobar que el contenedor ya no se encuentra entre los procesos activos.

  ```bash
  docker ps
  ```

  > **Salida esperada.** `agenda` ya no debe aparecer en la lista de contenedores en ejecución.
  {: .lab-note .info .compact}

- {% include step_label.html %} Lista ahora todos los contenedores, incluyendo los detenidos. Este paso permite distinguir entre detener un contenedor y eliminarlo del motor de Docker.

  ```bash
  docker ps -a
  ```

  > **Salida esperada.** El contenedor `agenda` debe aparecer con un estado similar a `Exited (...)`, lo que confirma que sigue existiendo aunque ya no esté en ejecución.
  {: .lab-note .info .compact}

- {% include step_label.html %} Elimina el contenedor detenido para finalizar la práctica dejando únicamente la imagen local. Esta separación demuestra que eliminar un contenedor no elimina automáticamente la imagen desde la cual fue creado.

  ```bash
  docker rm agenda
  ```

  > **Salida esperada.** Docker debe devolver `agenda`. Si ejecutas nuevamente `docker ps -a`, el contenedor ya no aparecerá, mientras que `docker image ls` seguirá mostrando `agenda-contactos`.
  {: .lab-note .info .compact}

- {% include step_label.html %} Realiza una validación final para confirmar que el contenedor fue eliminado y que la imagen permanece disponible para crear nuevos contenedores en futuras pruebas.

  ```bash
  docker ps -a
  docker image ls agenda-contactos
  ```

{% assign results = site.data["task-results"][page.slug].results %}
{% capture r1 %}{{ results[3] }}{% endcapture %}
{% include task-result.html title="Tarea finalizada" content=r1 %}