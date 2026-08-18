---
layout: lab
title: "Práctica 3. Construcción de una imagen Docker multietapa"
permalink: /lab3/lab3/
images_base: /labs/lab3/img
duration: "60 minutos"
objective:
  - El objetivo de esta práctica es que el participante aprenda a construir imágenes Docker utilizando **Multi-Stage Builds**, separando la preparación de dependencias de la imagen final de ejecución. También comparará imágenes, revisará sus capas, construirá una etapa específica con `--target` y validará que la aplicación optimizada conserve su funcionalidad.
prerequisites:
  - Visual Studio Code instalado
  - Docker Desktop instalado y en ejecución
  - Git Bash configurado como terminal por defecto en VS Code
  - Conocimientos básicos de Node.js y Docker
  - Haber completado la Práctica 1
  - Haber completado la Práctica 2 o conocer las operaciones básicas de administración de imágenes y contenedores
introduction:
  - Los **Multi-Stage Builds** permiten utilizar varias etapas dentro de un mismo Dockerfile y copiar hacia la imagen final únicamente los archivos o artefactos necesarios. Esta técnica ayuda a separar responsabilidades de construcción y ejecución, evita trasladar contenido temporal al runtime y facilita generar imágenes más limpias. En esta práctica se reutilizará la aplicación Node.js + Express de la Práctica 1, se construirá primero una imagen tradicional y después una variante multietapa para comparar su estructura, comportamiento y proceso de construcción.
slug: lab3
lab_number: 3
final_result: >
  El estudiante habrá construido una aplicación Node.js mediante un Dockerfile tradicional y otro Dockerfile multietapa, identificando la función de las etapas nombradas, `COPY --from`, `--target`, `.dockerignore`, `docker history` y la separación entre construcción y runtime. También habrá validado que la imagen final funciona correctamente y ejecuta la aplicación con un usuario no privilegiado.
notes:
  - Multi-Stage Builds puede utilizarse con múltiples lenguajes y herramientas, como Java, Go, .NET, Node.js y aplicaciones frontend que requieren compilación.
  - Una imagen multietapa no garantiza automáticamente una reducción drástica de tamaño; el beneficio depende de los artefactos, compiladores y dependencias utilizados durante la construcción.
  - .dockerignore y Multi-Stage resuelven problemas diferentes .dockerignore reduce el contenido enviado al contexto de construcción, mientras Multi-Stage controla qué elementos pasan de una etapa a otra.
  - La aplicación utilizada es pequeña y no necesita compilar un frontend; por ello, la diferencia de tamaño puede ser limitada. El objetivo principal es comprender correctamente el patrón Multi-Stage.
references:
  - text: Docker - Multi-stage builds
    url: https://docs.docker.com/build/building/multi-stage/
  - text: Dockerfile reference
    url: https://docs.docker.com/reference/dockerfile/
  - text: Docker build context y .dockerignore
    url: https://docs.docker.com/build/building/context/
  - text: Docker Hub - Node Images
    url: https://hub.docker.com/_/node
prev: /lab2/lab2
next: /lab4/lab4/
---

---

### Tarea 1. Preparar la estructura del proyecto

Crear el directorio de trabajo de la práctica, verificar Docker y preparar una estructura independiente donde se construirán y compararán las imágenes tradicional y multietapa.

#### Tarea 1.1

- {% include step_label.html %} Inicia sesión en el equipo asignado y confirma que **Docker Desktop** se encuentre iniciado. Las siguientes tareas realizarán varias construcciones, por lo que el motor Docker debe estar disponible antes de copiar o modificar el proyecto.

- {% include step_label.html %} Abre **Visual Studio Code (VS Code)** desde el Escritorio, el menú Inicio o el acceso disponible en el entorno. El editor se utilizará para modificar los Dockerfiles y ejecutar todos los comandos desde la terminal integrada.

- {% include step_label.html %} Abre la terminal integrada mediante **View → Terminal** y confirma que aparezca en la parte inferior de VS Code.

- {% include step_label.html %} Selecciona **Git Bash** como shell activo. Los comandos de copia, navegación y filtrado utilizados durante el laboratorio están preparados para ejecutarse desde Bash.

- {% include step_label.html %} Navega al directorio `dockerlabs` utilizado por las prácticas anteriores y valida la ubicación antes de crear el nuevo directorio.

  ```bash
  cd ~/Desktop/dockerlabs
  pwd
  ```

  > **Salida esperada.** La ruta mostrada debe finalizar en `dockerlabs`. Si el Escritorio del equipo utiliza otra ubicación, ajusta únicamente el comando `cd`.
  {: .lab-note .info .compact}

- {% include step_label.html %} Crea el directorio `lab3-dockermultistage` y entra en él. La opción `-p` evita un error si el directorio ya fue creado previamente.

  ```bash
  mkdir -p lab3-dockermultistage
  cd lab3-dockermultistage
  ```

- {% include step_label.html %} Confirma que Docker puede comunicarse con el motor y que la carpeta actual corresponde a la práctica.

  {%raw%}
  ```bash
  docker info --format 'Server Version: {{.ServerVersion}}'
  pwd
  ```
  {%endraw%}

  > **Salida esperada.** Debe mostrarse la versión del motor Docker y una ruta que finalice en `lab3-dockermultistage`.
  {: .lab-note .info .compact}



{% assign results = site.data.task-results[page.slug].results %}
{% capture r1 %}{{ results[0] }}{% endcapture %}
{% include task-result.html title="Tarea finalizada" content=r1 %}

---

### Tarea 2. Reutilizar y validar el backend

Copiar el backend desarrollado en la Práctica 1 para reutilizar una aplicación previamente validada y mantener el enfoque de esta práctica en el proceso de construcción de imágenes Docker.

#### Tarea 2.1

- {% include step_label.html %} Copia el directorio `backend` desde la Práctica 1 hacia el directorio actual. Se reutilizarán `server.js`, `package.json` y `package-lock.json` para construir las dos variantes de imagen.

  ```bash
  cp -r ../lab1-acontactos/backend .
  ```

  > **Importante.** Este comando supone que `lab1-acontactos` y `lab3-dockermultistage` están dentro del mismo directorio `dockerlabs`. Si la estructura fue modificada, ajusta únicamente la ruta de origen.
  {: .lab-note .important .compact}

- {% include step_label.html %} Comprueba que el directorio fue copiado y verifica la existencia de los archivos de dependencias que serán utilizados posteriormente por `npm ci`.

  ```bash
  ls -la backend
  ```

  > **Salida esperada.** Deben aparecer al menos `server.js`, `package.json` y `package-lock.json`. También puede existir `node_modules` porque fue creado durante la Práctica 1; posteriormente se excluirá del contexto mediante `.dockerignore`.
  {: .lab-note .info .compact}

{% assign results = site.data.task-results[page.slug].results %}
{% capture r1 %}{{ results[1] }}{% endcapture %}
{% include task-result.html title="Tarea finalizada" content=r1 %}

---

### Tarea 3. Reutilizar el frontend y preparar el contexto de construcción

Copiar los recursos estáticos de la aplicación y crear `.dockerignore` para evitar enviar dependencias locales, metadatos del editor y otros archivos innecesarios al builder de Docker.

#### Tarea 3.1

- {% include step_label.html %} Copia el directorio `frontend` desde la Práctica 1. La aplicación Express espera encontrar estos archivos en una ruta relativa al backend, por lo que deben formar parte de todas las imágenes funcionales.

  ```bash
  cp -r ../lab1-acontactos/frontend .
  ```

- {% include step_label.html %} Verifica la estructura principal del proyecto antes de crear los Dockerfiles.

  ```bash
  ls -la
  ls -la frontend
  ```

  > **Salida esperada.** En la raíz deben existir `backend/` y `frontend/`; dentro de `frontend` deben aparecer `index.html`, `style.css` y `app.js`.
  {: .lab-note .info .compact}


- {% include step_label.html %} Crea `.dockerignore` en la raíz del proyecto. Este archivo evita incluir elementos innecesarios en el contexto enviado a Docker durante cada construcción.

  ```bash
  touch .dockerignore
  code .dockerignore
  ```

- {% include step_label.html %} Agrega el siguiente contenido a `.dockerignore`. Las dependencias de Node.js se instalarán dentro de las imágenes, por lo que copiar `node_modules` desde Windows sería innecesario y potencialmente incompatible con el entorno Linux del contenedor.

  ```text
  backend/node_modules
  frontend/node_modules
  node_modules
  .git
  .vscode
  .DS_Store
  Thumbs.db
  *.log
  npm-debug.log*
  ```

  > **Nota.** `.dockerignore` controla qué archivos entran al **contexto de construcción**. No sustituye Multi-Stage: las etapas controlan qué elementos se transfieren entre fases del Dockerfile.
  {: .lab-note .info .compact}

- {% include step_label.html %} Verifica el archivo y el tamaño aproximado de los directorios locales. Esta revisión ayuda a reconocer que `backend/node_modules` puede ocupar espacio en el host aunque será excluido del contexto Docker.

  ```bash
  cat .dockerignore
  du -sh backend frontend
  ```

  > **Salida esperada.** Debe mostrarse el contenido de `.dockerignore` y un tamaño aproximado para cada directorio. Los valores dependerán del sistema de archivos y de las dependencias instaladas previamente.
  {: .lab-note .info .compact}

{% assign results = site.data.task-results[page.slug].results %}
{% capture r1 %}{{ results[2] }}{% endcapture %}
{% include task-result.html title="Tarea finalizada" content=r1 %}

---

### Tarea 4. Construir y validar una imagen tradicional

Crear una imagen de una sola etapa para establecer una línea base de comparación antes de introducir las etapas nombradas y `COPY --from`.

#### Tarea 4.1

- {% include step_label.html %} Crea el archivo `Dockerfile.traditional` en la raíz de la práctica. Utilizar un nombre explícito facilita diferenciarlo posteriormente del Dockerfile multietapa.

  ```bash
  touch Dockerfile.traditional
  code Dockerfile.traditional
  ```

- {% include step_label.html %} Agrega el siguiente contenido. La imagen utiliza **Node.js 24 LTS sobre Alpine**, instala de forma reproducible las dependencias declaradas en `package-lock.json` y copia después backend y frontend.

  ```dockerfile
  FROM node:24-alpine

  WORKDIR /app

  COPY backend/package*.json ./backend/

  RUN cd backend && npm ci --omit=dev

  COPY backend ./backend
  COPY frontend ./frontend

  EXPOSE 3000

  CMD ["node", "backend/server.js"]
  ```

  > **Nota.** Este Dockerfile utiliza una sola etapa. Las dependencias se instalan y la aplicación se ejecuta dentro de la misma imagen.
  {: .lab-note .info .compact}

- {% include step_label.html %} Construye la imagen tradicional utilizando el Dockerfile creado. La etiqueta `contactos-tradicional` permitirá identificarla durante las comparaciones posteriores.

  ```bash
  docker build -f Dockerfile.traditional -t contactos-tradicional .
  ```

  > **Salida esperada.** BuildKit debe completar todas las instrucciones sin errores y registrar la imagen con la etiqueta `contactos-tradicional:latest`.
  {: .lab-note .info .compact}

- {% include step_label.html %} Consulta la imagen resultante y registra mentalmente o en una nota el tamaño mostrado por Docker.

  ```bash
  docker image ls contactos-tradicional
  ```

  > **Salida esperada.** Debe aparecer una fila para `contactos-tradicional`. No se utiliza un tamaño esperado fijo porque puede variar según arquitectura, versión de la imagen base y dependencias.
  {: .lab-note .info .compact}

- {% include step_label.html %} Ejecuta temporalmente la imagen tradicional para comprobar que la línea base realmente funciona antes de intentar optimizarla.

  ```bash
  docker run -d \
    --name contactos-tradicional-test \
    -p 3001:3000 \
    contactos-tradicional
  ```

  > **Salida esperada.** Docker debe devolver el identificador del contenedor y dejarlo ejecutándose en segundo plano.
  {: .lab-note .info .compact}

- {% include step_label.html %} Consulta el endpoint de contactos desde Git Bash para confirmar que Express responde desde el contenedor.

  ```bash
  curl http://localhost:3001/contactos
  ```

  > **Salida esperada.** Debe recibirse `[]` porque el contenedor acaba de iniciarse y la aplicación mantiene los contactos únicamente en memoria.
  {: .lab-note .info .compact}

- {% include step_label.html %} Elimina el contenedor de validación después de comprobar el funcionamiento. La imagen permanecerá disponible para continuar la comparación.

  ```bash
  docker rm -f contactos-tradicional-test
  ```

  > **Salida esperada.** Docker debe devolver `contactos-tradicional-test`.
  {: .lab-note .info .compact}

{% assign results = site.data.task-results[page.slug].results %}
{% capture r1 %}{{ results[3] }}{% endcapture %}
{% include task-result.html title="Tarea finalizada" content=r1 %}

---

### Tarea 5. Construir una imagen con Multi-Stage Builds

Separar la preparación de dependencias del runtime final mediante dos etapas nombradas y utilizar `COPY --from` para trasladar únicamente las dependencias necesarias a la imagen de ejecución.

#### Tarea 5.1

- {% include step_label.html %} Crea `Dockerfile.multistage` en la raíz de la práctica y ábrelo en VS Code.

  ```bash
  touch Dockerfile.multistage
  code Dockerfile.multistage
  ```

- {% include step_label.html %} Agrega el siguiente Dockerfile multietapa. La primera etapa prepara las dependencias de producción y la segunda construye el entorno final donde se ejecutará la aplicación.

  ```dockerfile
  # Etapa 1: preparación de dependencias
  FROM node:24-alpine AS deps

  WORKDIR /app/backend

  COPY backend/package*.json ./

  RUN npm ci --omit=dev


  # Etapa 2: runtime final
  FROM node:24-alpine AS runtime

  WORKDIR /app

  COPY --chown=node:node backend ./backend
  COPY --chown=node:node frontend ./frontend

  COPY --from=deps \
    --chown=node:node \
    /app/backend/node_modules \
    ./backend/node_modules

  USER node

  EXPOSE 3000

  CMD ["node", "backend/server.js"]
  ```

  > **Nota.** `AS deps` y `AS runtime` asignan nombres a las etapas. `COPY --from=deps` permite seleccionar exactamente qué contenido debe pasar desde la etapa de dependencias hacia el runtime.
  {: .lab-note .info .compact}

  > **Importante.** El usuario `node` ya existe en la imagen oficial de Node.js. Ejecutar el proceso con un usuario no privilegiado evita mantener el runtime como `root` cuando la aplicación no necesita esos permisos.
  {: .lab-note .important .compact}

- {% include step_label.html %} Construye la imagen final utilizando el Dockerfile multietapa.

  ```bash
  docker build \
    -f Dockerfile.multistage \
    -t contactos-multistage .
  ```

  > **Salida esperada.** La salida de BuildKit debe mostrar operaciones correspondientes a las etapas `deps` y `runtime`, finalizando con la creación de `contactos-multistage:latest`.
  {: .lab-note .info .compact}

- {% include step_label.html %} Consulta la imagen creada y registra su tamaño para compararlo con la variante tradicional.

  ```bash
  docker image ls contactos-multistage
  ```

  > **Salida esperada.** Debe aparecer `contactos-multistage:latest`. La diferencia con la imagen tradicional puede ser pequeña porque ambas utilizan una imagen base Alpine y la aplicación no requiere compiladores ni herramientas pesadas.
  {: .lab-note .info .compact}

{% assign results = site.data.task-results[page.slug].results %}
{% capture r1 %}{{ results[4] }}{% endcapture %}
{% include task-result.html title="Tarea finalizada" content=r1 %}

---

### Tarea 6. Comparar tamaño, estructura y capas

Analizar las dos imágenes mediante `docker image ls` y `docker history` para comprobar que Multi-Stage debe evaluarse por la separación de responsabilidades y el contenido final, no únicamente por el número de megabytes.

#### Tarea 6.1

- {% include step_label.html %} Lista las dos imágenes en una sola consulta para comparar repositorio, etiqueta y tamaño.

  ```bash
  docker image ls | grep 'contactos-'
  ```

  > **Salida esperada.** Deben aparecer `contactos-tradicional` y `contactos-multistage`. Los tamaños pueden ser cercanos debido a que la aplicación es pequeña y ambas variantes utilizan `node:24-alpine`.
  {: .lab-note .info .compact}

- {% include step_label.html %} Consulta el historial de la imagen tradicional. `docker history` muestra las instrucciones que contribuyeron a construir la imagen y el tamaño asociado a las capas visibles.

  ```bash
  docker history contactos-tradicional
  ```

  > **Validación.** Identifica las capas relacionadas con `npm ci`, las operaciones `COPY` y la imagen base. Los identificadores pueden aparecer truncados o como `<missing>`, lo cual es normal.
  {: .lab-note .info .compact}

- {% include step_label.html %} Consulta el historial de la imagen multietapa y compáralo con la variante tradicional.

  ```bash
  docker history contactos-multistage
  ```

  > **Nota.** La imagen final no conserva automáticamente todas las capas de la etapa `deps`. Sólo el contenido transferido mediante `COPY --from=deps` forma parte del filesystem de la etapa `runtime`.
  {: .lab-note .info .compact}

- {% include step_label.html %} Comprueba las etapas registradas dentro del Dockerfile para relacionarlas con las operaciones vistas durante el build.

  ```bash
  grep -nE '^FROM|COPY --from|USER|CMD' Dockerfile.multistage
  ```

  > **Salida esperada.** Deben identificarse las etapas `deps` y `runtime`, la instrucción `COPY --from=deps`, el cambio a `USER node` y el `CMD` final.
  {: .lab-note .info .compact}

- {% include step_label.html %} Interpreta la comparación realizada. En este ejemplo el ahorro de espacio puede ser limitado, pero la imagen final mantiene separada la preparación de dependencias y sólo recibe los elementos expresamente seleccionados.

  > **Resultado esperado.** Debes poder explicar que **Multi-Stage no significa simplemente “menos capas” ni garantiza automáticamente una imagen mucho menor**; permite separar etapas y controlar qué artefactos llegan al runtime final.
  {: .lab-note .important .compact}

{% assign results = site.data.task-results[page.slug].results %}
{% capture r1 %}{{ results[5] }}{% endcapture %}
{% include task-result.html title="Tarea finalizada" content=r1 %}

---

### Tarea 7. Construir una etapa específica con --target

Utilizar una etapa nombrada como objetivo de construcción para observar cómo Docker puede detener el proceso en una fase intermedia, una técnica útil para diagnóstico, pruebas y pipelines de construcción complejos.

#### Tarea 7.1

- {% include step_label.html %} Construye únicamente la etapa `deps` del Dockerfile multietapa utilizando `--target`. Docker detendrá la construcción antes de entrar a `runtime` y etiquetará el resultado como una imagen independiente.

  ```bash
  docker build \
    -f Dockerfile.multistage \
    --target deps \
    -t contactos-deps .
  ```

  > **Salida esperada.** La construcción debe finalizar después de la etapa `deps` y crear `contactos-deps:latest`.
  {: .lab-note .info .compact}

- {% include step_label.html %} Lista la imagen intermedia construida mediante `--target` junto con las dos imágenes anteriores.

  ```bash
  docker image ls | grep 'contactos-'
  ```

  > **Salida esperada.** Deben aparecer `contactos-tradicional`, `contactos-multistage` y `contactos-deps`.
  {: .lab-note .info .compact}

- {% include step_label.html %} Inspecciona el contenido principal de la etapa `deps` mediante un contenedor temporal. Se reemplaza el comando predeterminado con `ls` para observar el directorio preparado durante esa fase.

  ```bash
  docker run --rm \
    --entrypoint sh \
    contactos-deps \
    -c "ls -la /app/backend && ls -la /app/backend/node_modules | head"
  ```

  > **Salida esperada.** Deben aparecer `package.json`, `package-lock.json` y el directorio `node_modules`. El código completo del backend y el frontend todavía no forman parte de esta etapa.
  {: .lab-note .info .compact}

- {% include step_label.html %} Interpreta el propósito de `--target`: esta opción permite construir y probar una etapa intermedia sin necesidad de producir siempre la última etapa declarada en el Dockerfile.

  > **Resultado esperado.** Debes poder identificar `deps` como una imagen intermedia útil para diagnóstico, pruebas o reutilización dentro de procesos de CI/CD más complejos.
  {: .lab-note .info .compact}

{% assign results = site.data.task-results[page.slug].results %}
{% capture r1 %}{{ results[6] }}{% endcapture %}
{% include task-result.html title="Tarea finalizada" content=r1 %}

---

### Tarea 8. Validar funcionalidad y seguridad del runtime final

Ejecutar la imagen multietapa como aplicación real, validar el frontend y la API, comprobar el usuario efectivo del proceso y revisar qué archivos fueron incluidos en el runtime.

#### Tarea 8.1

- {% include step_label.html %} Ejecuta la imagen multietapa en segundo plano y publica el puerto `3000` del contenedor en el puerto `3002` del equipo anfitrión para no interferir con otras aplicaciones.

  ```bash
  docker run -d \
    --name contactos-multistage-test \
    -p 3002:3000 \
    contactos-multistage
  ```

  > **Salida esperada.** Docker debe devolver el identificador del contenedor y `docker ps` debe mostrarlo con estado `Up`.
  {: .lab-note .info .compact}

- {% include step_label.html %} Consulta los logs del contenedor para confirmar que el proceso Node.js inició correctamente dentro del runtime final.

  ```bash
  docker logs contactos-multistage-test
  ```

  > **Salida esperada.** Debe mostrarse `Servidor escuchando en http://localhost:3000`.
  {: .lab-note .info .compact}

- {% include step_label.html %} Valida la API REST mediante una solicitud HTTP desde Git Bash.

  ```bash
  curl http://localhost:3002/contactos
  ```

  > **Salida esperada.** Debe recibirse `[]`, confirmando que Express puede responder correctamente desde la imagen multietapa.
  {: .lab-note .info .compact}

- {% include step_label.html %} Abre el navegador y accede al frontend servido por Express.

  ```text
  http://localhost:3002
  ```

  > **Salida esperada.** Debe mostrarse la interfaz **Agenda de Contactos** creada en la Práctica 1. Esta validación confirma que el directorio `frontend` fue incluido correctamente en el runtime final.
  {: .lab-note .info .compact}

- {% include step_label.html %} Registra un contacto desde la interfaz web y confirma que aparece en la tabla. Esta comprobación valida que la optimización de la construcción no alteró el comportamiento funcional de la aplicación.

  > **Resultado esperado.** El nuevo contacto debe aparecer en la tabla y permanecer disponible mientras el proceso Node.js continúe activo.
  {: .lab-note .info .compact}

- {% include step_label.html %} Consulta el usuario efectivo del proceso principal dentro del contenedor. El Dockerfile utiliza `USER node`, por lo que la aplicación no debe ejecutarse como `root`.

  ```bash
  docker exec contactos-multistage-test id
  ```

  > **Salida esperada.** Debe mostrarse información correspondiente al usuario `node`, normalmente con un UID distinto de `0`. Un UID `0` identificaría al usuario `root`.
  {: .lab-note .important .compact}

- {% include step_label.html %} Examina la estructura principal del runtime final para verificar que contiene backend, frontend y las dependencias copiadas desde la etapa `deps`.

  ```bash
  docker exec contactos-multistage-test \
    sh -c "find /app -maxdepth 2 -type d | sort"
  ```

  > **Salida esperada.** Deben identificarse `/app/backend`, `/app/backend/node_modules` y `/app/frontend`, además de subdirectorios correspondientes a las dependencias.
  {: .lab-note .info .compact}

- {% include step_label.html %} Elimina el contenedor utilizado para las validaciones funcionales. Las imágenes permanecerán disponibles hasta la tarea final de limpieza.

  ```bash
  docker rm -f contactos-multistage-test
  ```

  > **Salida esperada.** Docker debe devolver `contactos-multistage-test`.
  {: .lab-note .info .compact}

{% assign results = site.data.task-results[page.slug].results %}
{% capture r1 %}{{ results[7] }}{% endcapture %}
{% include task-result.html title="Tarea finalizada" content=r1 %}

---

### Tarea 9. Limpiar y verificar los recursos de la práctica

Eliminar únicamente las imágenes creadas durante esta práctica y comprobar que no permanezcan contenedores o imágenes con el prefijo utilizado para las pruebas de Multi-Stage.

#### Tarea 9.1

- {% include step_label.html %} Confirma primero que no existan contenedores de validación asociados a las imágenes que se eliminarán.

  ```bash
  docker ps -a --filter name=contactos-
  ```

  > **Salida esperada.** No deben aparecer `contactos-tradicional-test` ni `contactos-multistage-test`. Si existe algún contenedor de esta práctica, elimínalo antes de continuar.
  {: .lab-note .info .compact}

- {% include step_label.html %} Elimina las tres imágenes creadas específicamente durante esta práctica. No utilices opciones de borrado forzado sobre imágenes ajenas al laboratorio.

  ```bash
  docker image rm \
    contactos-tradicional \
    contactos-multistage \
    contactos-deps
  ```

  > **Salida esperada.** Docker debe informar la eliminación de las referencias de las tres imágenes y, cuando corresponda, de las capas que dejaron de estar en uso.
  {: .lab-note .info .compact}

- {% include step_label.html %} Verifica que ninguna imagen creada durante la práctica continúe disponible.

  ```bash
  docker image ls | grep 'contactos-' || echo "No quedan imágenes contactos-*"
  ```

  > **Salida esperada.** Debe mostrarse `No quedan imágenes contactos-*`. La imagen `agenda-contactos` de la Práctica 1 puede continuar disponible porque utiliza un nombre diferente y no debe eliminarse.
  {: .lab-note .info .compact}

- {% include step_label.html %} Realiza una última consulta del estado general de Docker para confirmar que el entorno continúa operativo después de la limpieza controlada.

  ```bash
  docker system df
  ```

  > **Resultado esperado.** Docker debe mostrar el resumen de almacenamiento de imágenes, contenedores, volúmenes y caché. No es necesario ejecutar comandos globales de limpieza para finalizar esta práctica.
  {: .lab-note .important .compact}

{% assign results = site.data.task-results[page.slug].results %}
{% capture r1 %}{{ results[8] }}{% endcapture %}
{% include task-result.html title="Tarea finalizada" content=r1 %}
