---
layout: lab
title: "Práctica 2. Operaciones esenciales con contenedores Docker"
permalink: /lab2/lab2/
images_base: /labs/lab2/img
duration: "60 minutos"
objective:
  - El participante aprenderá a administrar contenedores e imágenes Docker mediante operaciones esenciales de creación, ejecución, acceso interactivo, inspección, consulta de logs, monitoreo básico, detención, reinicio y eliminación desde la terminal Git Bash en Visual Studio Code.
prerequisites:
  - Visual Studio Code instalado
  - Docker Desktop instalado y en ejecución
  - Git Bash configurado como terminal por defecto en VS Code
  - Conocimientos básicos de terminal (`cd`, `ls`, `pwd` y comandos similares)
  - Haber completado la Práctica 1 o conocer los conceptos básicos de imagen, contenedor y publicación de puertos
introduction:
  - Docker permite ejecutar aplicaciones y procesos de forma aislada mediante contenedores. En esta práctica se recorrerá el ciclo de vida de diferentes contenedores, desde una ejecución de prueba con `hello-world` hasta sesiones interactivas con Ubuntu y un servicio Nginx accesible desde el navegador. También se practicarán operaciones de inspección, logs, estadísticas, administración de imágenes y limpieza controlada de recursos.
slug: lab2
lab_number: 2
final_result: >
  Al terminar esta práctica, el estudiante podrá administrar el ciclo de vida básico de contenedores Docker, diferenciar las operaciones `run`, `exec`, `start`, `restart`, `stop` y `rm`, consultar configuración y logs, supervisar recursos, gestionar imágenes y reconocer comandos de limpieza que deben utilizarse de forma controlada.
notes:
  - Los nombres de contenedor se utilizarán preferentemente en los comandos para evitar depender de identificadores que cambian en cada ejecución.
  - La imagen `ubuntu:24.04` se utilizará con una etiqueta explícita para mantener la práctica reproducible y evitar cambios asociados a `latest`.
  - Los comandos `docker container prune` y `docker system prune` se demostrarán sin confirmar la eliminación, para evitar borrar recursos pertenecientes a otras prácticas o proyectos.
  - No elimines imágenes, contenedores, redes o volúmenes que no hayan sido creados explícitamente durante esta práctica.
references:
  - text: Documentación oficial Docker - Comandos
    url: https://docs.docker.com/reference/cli/docker/
  - text: Administración del ciclo de vida de contenedores
    url: https://docs.docker.com/reference/cli/docker/container/
  - text: Administración de imágenes Docker
    url: https://docs.docker.com/reference/cli/docker/image/
  - text: Limpieza de objetos Docker no utilizados
    url: https://docs.docker.com/engine/manage-resources/pruning/
prev: /lab1/lab1
next: /lab3/lab3/
---

---

### Tarea 1. Preparar la carpeta de la práctica

Crear un directorio dedicado para organizar las evidencias y notas del laboratorio, además de verificar que Docker Desktop responde correctamente antes de crear nuevos contenedores.

#### Tarea 1.1

- {% include step_label.html %} Inicia sesión en el equipo de trabajo y confirma que **Docker Desktop** se encuentre iniciado. La práctica ejecutará y descargará imágenes, por lo que el motor de Docker debe estar disponible antes de continuar.

- {% include step_label.html %} Abre **Visual Studio Code (VS Code)** desde el Escritorio, el menú Inicio o el acceso disponible en el ambiente. VS Code se utilizará para ejecutar todos los comandos y documentar los resultados del laboratorio.

- {% include step_label.html %} Abre la terminal integrada desde **View → Terminal** y confirma que se muestre en la parte inferior del editor. Trabajar desde la terminal integrada permite conservar comandos y archivos de la práctica en un mismo espacio.

- {% include step_label.html %} Selecciona **Git Bash** como terminal activa. Los comandos del laboratorio utilizan sintaxis compatible con Bash y deben ejecutarse desde este shell para mantener consistencia con las prácticas anteriores.

- {% include step_label.html %} Navega al directorio `dockerlabs` creado durante la práctica anterior. Si el Escritorio del equipo utiliza una ruta diferente, ajusta únicamente la ruta inicial y conserva la estructura indicada.

  ```bash
  cd ~/Desktop/dockerlabs
  ```

  > **Salida esperada.** El prompt de Git Bash debe indicar que el directorio actual termina en `dockerlabs`.
  {: .lab-note .info .compact}

- {% include step_label.html %} Crea el directorio `lab2-dockerops` y entra en él. La opción `-p` permite reutilizar el comando si el directorio ya existe de una ejecución anterior.

  ```bash
  mkdir -p lab2-dockerops
  cd lab2-dockerops
  ```

- {% include step_label.html %} Crea el archivo `README.md`, que se utilizará al final de la práctica para consolidar los comandos y diferencias observadas durante la administración de los contenedores.

  ```bash
  touch README.md
  ```

- {% include step_label.html %} Comprueba la ruta actual, valida el archivo creado y consulta información básica del motor Docker. Este paso confirma que tanto el directorio como el servicio de Docker están disponibles.

  {%raw%}
  ```bash
  pwd
  ls -la
  docker info --format 'Server Version: {{.ServerVersion}}'
  ```
  {%endraw%}

  > **Salida esperada.** Debe aparecer la ruta de `lab2-dockerops`, el archivo `README.md` y una línea similar a `Server Version: XX.XX.X`. La versión exacta depende de Docker Desktop instalado.
  {: .lab-note .info .compact}

{% assign results = site.data.task-results[page.slug].results %}
{% capture r1 %}{{ results[0] }}{% endcapture %}
{% include task-result.html title="Tarea finalizada" content=r1 %}

---

### Tarea 2. Validar el ciclo inicial con hello-world

Ejecutar un contenedor de corta duración para observar cómo Docker obtiene una imagen, crea el contenedor, ejecuta su proceso principal y conserva posteriormente el contenedor en estado detenido.

#### Tarea 2.1

- {% include step_label.html %} Ejecuta la imagen oficial `hello-world`. Si la imagen todavía no existe localmente, Docker la descargará automáticamente antes de crear y ejecutar el contenedor.

  ```bash
  docker run --name lab2-hello hello-world
  ```

  > **Salida esperada.** Debe aparecer el mensaje `Hello from Docker!`, seguido de una explicación de las acciones realizadas por el cliente y el motor de Docker.
  {: .lab-note .info .compact}

- {% include step_label.html %} Lista únicamente los contenedores que se encuentran en ejecución. `hello-world` no debería aparecer porque su proceso principal termina inmediatamente después de mostrar el mensaje.

  ```bash
  docker ps
  ```

  > **Salida esperada.** El contenedor `lab2-hello` no debe aparecer entre los contenedores activos.
  {: .lab-note .info .compact}

- {% include step_label.html %} Lista ahora todos los contenedores, incluyendo los que ya terminaron. Esta comparación permite observar que finalizar un proceso no elimina automáticamente el contenedor que lo ejecutó.

  ```bash
  docker ps -a --filter name=lab2-hello
  ```

  > **Salida esperada.** `lab2-hello` debe aparecer con un estado similar a `Exited (0)`, indicando una finalización correcta del proceso.
  {: .lab-note .info .compact}

- {% include step_label.html %} Consulta los logs del contenedor detenido. Los registros permanecen disponibles aunque el proceso haya finalizado, mientras el contenedor continúe existiendo en Docker.

  ```bash
  docker logs lab2-hello
  ```

  > **Salida esperada.** Debe mostrarse nuevamente el mensaje `Hello from Docker!`. Esto demuestra que `docker logs` recupera la salida estándar registrada por el proceso del contenedor.
  {: .lab-note .info .compact}

{% assign results = site.data.task-results[page.slug].results %}
{% capture r1 %}{{ results[1] }}{% endcapture %}
{% include task-result.html title="Tarea finalizada" content=r1 %}

---

### Tarea 3. Ejecutar un contenedor interactivo

Crear un entorno Ubuntu temporal para comprender cómo `docker run -it` conecta la terminal local con un proceso interactivo que se ejecuta dentro de un nuevo contenedor.

#### Tarea 3.1

- {% include step_label.html %} Ejecuta un contenedor basado en **Ubuntu 24.04** y abre directamente una sesión Bash. Se utiliza una etiqueta explícita para que la versión del sistema operativo permanezca estable aunque cambie la etiqueta `latest`.

  ```bash
  docker run -it --name lab2-ubuntu-interactivo ubuntu:24.04 bash
  ```

  > **Nota.** La opción `-i` mantiene abierta la entrada estándar y `-t` asigna un pseudo-terminal. Juntas permiten interactuar con Bash como si se tratara de otra terminal Linux.
  {: .lab-note .info .compact}

  > **Salida esperada.** El prompt cambiará y normalmente mostrará un usuario `root` seguido de un identificador generado para el contenedor.
  {: .lab-note .info .compact}

- {% include step_label.html %} Ejecuta los siguientes comandos dentro del contenedor para comprobar que la sesión pertenece al entorno Ubuntu y no directamente al sistema operativo anfitrión.

  ```bash
  pwd
  ```
  ```bash
  hostname
  ```
  ```bash
  cat /etc/os-release
  ```

  > **Salida esperada.** `pwd` debe mostrar `/`, `hostname` devolverá el identificador o nombre interno del contenedor y `/etc/os-release` debe identificar Ubuntu 24.04 LTS.
  {: .lab-note .info .compact}

- {% include step_label.html %} Crea un archivo temporal dentro del contenedor para disponer de una evidencia sencilla de que la sesión puede modificar el sistema de archivos de su capa escribible.

  ```bash
  echo "Archivo creado dentro del contenedor" > /tmp/evidencia-lab2.txt
  ```
  ```bash
  cat /tmp/evidencia-lab2.txt
  ```

  > **Salida esperada.** Debe imprimirse `Archivo creado dentro del contenedor`.
  {: .lab-note .info .compact}

- {% include step_label.html %} Escribe `exit` para finalizar la sesión Bash. Debido a que Bash es el proceso principal de este contenedor, al terminar dicho proceso el contenedor cambiará automáticamente al estado detenido.

  ```bash
  exit
  ```

- {% include step_label.html %} Comprueba desde Git Bash que el contenedor interactivo continúa registrado, aunque ya no se encuentre en ejecución.

  ```bash
  docker ps -a --filter name=lab2-ubuntu-interactivo
  ```

  > **Salida esperada.** `lab2-ubuntu-interactivo` debe mostrarse con estado `Exited`.
  {: .lab-note .info .compact}

{% assign results = site.data.task-results[page.slug].results %}
{% capture r1 %}{{ results[2] }}{% endcapture %}
{% include task-result.html title="Tarea finalizada" content=r1 %}

---

### Tarea 4. Ejecutar, acceder e inspeccionar un contenedor persistente

Crear un segundo contenedor Ubuntu que permanezca activo en segundo plano para practicar operaciones cotidianas como `exec`, `inspect`, `logs` y `stats` sin crear un nuevo contenedor para cada comando.

#### Tarea 4.1

- {% include step_label.html %} Ejecuta un nuevo contenedor Ubuntu en segundo plano y asígnale el nombre `lab2-ubuntu`. Las opciones `-i` y `-t` mantienen disponible una terminal asociada, mientras `-d` deja el contenedor ejecutándose sin ocupar la terminal actual.

  ```bash
  docker run -dit --name lab2-ubuntu ubuntu:24.04 bash
  ```

  > **Salida esperada.** Docker devolverá el identificador largo del contenedor y regresará inmediatamente al prompt de Git Bash.
  {: .lab-note .info .compact}

- {% include step_label.html %} Lista los contenedores en ejecución y observa las columnas **CONTAINER ID**, **IMAGE**, **STATUS** y **NAMES**. Aunque Docker acepta IDs, durante esta práctica se utilizarán nombres descriptivos para reducir errores.

  ```bash
  docker ps --filter name=lab2-ubuntu
  ```

  > **Salida esperada.** Debe aparecer `lab2-ubuntu` con la imagen `ubuntu:24.04` y un estado similar a `Up ...`.
  {: .lab-note .info .compact}

- {% include step_label.html %} Accede a una nueva sesión Bash dentro del contenedor ya existente. A diferencia de `docker run`, `docker exec` no crea otro contenedor: ejecuta un proceso adicional dentro de uno que ya está activo.

  ```bash
  docker exec -it lab2-ubuntu bash
  ```

- {% include step_label.html %} Desde la sesión abierta mediante `docker exec`, consulta la ruta, el hostname y el sistema operativo para comprobar que sigues trabajando dentro del mismo contenedor.

  ```bash
  pwd
  ```
  ```bash
  hostname
  ```
  ```bash
  cat /etc/os-release
  ```

  > **Salida esperada.** Debe identificarse nuevamente Ubuntu 24.04 LTS y el hostname corresponderá al contenedor `lab2-ubuntu`.
  {: .lab-note .info .compact}

- {% include step_label.html %} Finaliza únicamente la sesión creada mediante `docker exec`. En este caso, `exit` termina el proceso Bash adicional, pero no detiene el contenedor porque su proceso principal original continúa activo.

  ```bash
  exit
  ```

- {% include step_label.html %} Verifica que el contenedor siga ejecutándose. Esta comprobación permite distinguir claramente el comportamiento de `exit` cuando se abandona el proceso principal frente a una sesión secundaria creada con `docker exec`.

  ```bash
  docker ps --filter name=lab2-ubuntu
  ```

  > **Salida esperada.** `lab2-ubuntu` debe continuar con estado `Up`.
  {: .lab-note .info .compact}

- {% include step_label.html %} Inspecciona la configuración completa del contenedor. `docker inspect` devuelve un documento JSON con metadatos de ejecución, red, almacenamiento, imagen y estado.

  ```bash
  docker inspect lab2-ubuntu
  ```

  > **Validación.** Localiza dentro de la salida los bloques `State`, `Config`, `NetworkSettings` y `Mounts`. No es necesario interpretar todavía todos sus atributos.
  {: .lab-note .info .compact}

- {% include step_label.html %} Utiliza una plantilla de formato para extraer únicamente el estado actual del contenedor. Esto muestra que `docker inspect` puede emplearse tanto para exploración manual como para automatización.

  {%raw%}
  ```bash
  docker inspect --format '{{.State.Status}}' lab2-ubuntu
  ```
  {%endraw%}

  > **Salida esperada.** Debe mostrarse `running`.
  {: .lab-note .info .compact}

- {% include step_label.html %} Consulta los logs del contenedor Ubuntu. La salida puede estar vacía porque Bash permanece en ejecución sin escribir mensajes significativos en `stdout` o `stderr`.

  ```bash
  docker logs lab2-ubuntu
  ```

  > **Salida esperada.** Es normal que no se muestre contenido. Más adelante se utilizará Nginx para observar registros generados por solicitudes HTTP reales.
  {: .lab-note .info .compact}

- {% include step_label.html %} Consulta en tiempo real el consumo básico de recursos únicamente para `lab2-ubuntu`. Observa las columnas de CPU, memoria, red y operaciones de entrada/salida durante algunos segundos.

  ```bash
  docker stats lab2-ubuntu
  ```

  > **Salida esperada.** Se mostrará una tabla que se actualiza periódicamente. Presiona **CTRL + C** para detener la visualización y regresar al prompt.
  {: .lab-note .important .compact}

{% assign results = site.data.task-results[page.slug].results %}
{% capture r1 %}{{ results[3] }}{% endcapture %}
{% include task-result.html title="Tarea finalizada" content=r1 %}

---

### Tarea 5. Administrar el ciclo de vida del contenedor

Practicar las operaciones `stop`, `start`, `restart` y `rm` para comprender que detener, iniciar nuevamente y eliminar un contenedor son acciones diferentes dentro de Docker.

#### Tarea 5.1

- {% include step_label.html %} Detén `lab2-ubuntu` de forma controlada. Docker solicitará al proceso principal que termine y posteriormente cambiará el estado del contenedor a detenido.

  ```bash
  docker stop lab2-ubuntu
  ```

  > **Salida esperada.** Docker debe devolver `lab2-ubuntu`.
  {: .lab-note .info .compact}

- {% include step_label.html %} Confirma que el contenedor ya no aparece entre los activos y después verifica que continúa registrado entre todos los contenedores.

  ```bash
  docker ps --filter name=lab2-ubuntu
  ```
  ```bash
  docker ps -a --filter name=lab2-ubuntu
  ```

  > **Salida esperada.** La primera consulta no debe mostrar el contenedor; la segunda debe mostrarlo con estado `Exited`.
  {: .lab-note .info .compact}

- {% include step_label.html %} Inicia nuevamente el mismo contenedor. `docker start` reutiliza la configuración y la capa escribible existentes; no crea un contenedor nuevo ni descarga nuevamente la imagen.

  ```bash
  docker start lab2-ubuntu
  ```

  > **Salida esperada.** Docker debe devolver `lab2-ubuntu` y el contenedor debe volver al estado `running`.
  {: .lab-note .info .compact}

- {% include step_label.html %} Reinicia el contenedor con una sola operación. `docker restart` detiene y vuelve a iniciar el mismo contenedor, conservando su identidad y configuración.

  ```bash
  docker restart lab2-ubuntu
  ```

  > **Salida esperada.** Docker debe devolver nuevamente `lab2-ubuntu`; después del reinicio, `docker ps` debe mostrarlo en ejecución.
  {: .lab-note .info .compact}

- {% include step_label.html %} Detén el contenedor antes de eliminarlo. Aunque Docker permite forzar eliminaciones, realizar primero una detención controlada ayuda a distinguir correctamente ambas operaciones.

  ```bash
  docker stop lab2-ubuntu
  ```

- {% include step_label.html %} Elimina el contenedor detenido y confirma posteriormente que ya no forma parte de los objetos administrados por Docker.

  ```bash
  docker rm lab2-ubuntu
  ```
  ```bash
  docker ps -a --filter name=lab2-ubuntu
  ```

  > **Salida esperada.** `docker rm` debe devolver `lab2-ubuntu` y la consulta posterior no debe mostrar ningún contenedor con ese nombre.
  {: .lab-note .info .compact}

{% assign results = site.data.task-results[page.slug].results %}
{% capture r1 %}{{ results[4] }}{% endcapture %}
{% include task-result.html title="Tarea finalizada" content=r1 %}

---

### Tarea 6. Administrar imágenes Docker

Listar, buscar, descargar y eliminar imágenes de forma controlada, reconociendo la relación entre repositorios, etiquetas y contenedores que todavía puedan hacer referencia a una imagen.

#### Tarea 6.1

- {% include step_label.html %} Lista las imágenes disponibles localmente utilizando la sintaxis organizada por objeto. Identifica las imágenes `hello-world` y `ubuntu:24.04` utilizadas durante las tareas anteriores.

  ```bash
  docker image ls
  ```

  > **Salida esperada.** Deben aparecer al menos las imágenes utilizadas por esta práctica. También pueden mostrarse imágenes pertenecientes a otros laboratorios o proyectos, las cuales no deben eliminarse.
  {: .lab-note .info .compact}

  > **Nota.** `docker images` continúa siendo un alias válido de `docker image ls`.
  {: .lab-note .info .compact}

- {% include step_label.html %} Busca repositorios relacionados con Alpine en Docker Hub y limita la salida para facilitar su lectura desde la terminal.

  ```bash
  docker search --limit 10 alpine
  ```

  > **Salida esperada.** Docker mostrará como máximo diez resultados con columnas como `NAME`, `DESCRIPTION`, `STARS`, `OFFICIAL` y `AUTOMATED`, dependiendo de la versión del cliente.
  {: .lab-note .info .compact}

- {% include step_label.html %} Descarga explícitamente la imagen `alpine:latest`. El comando `pull` obtiene las capas que no estén disponibles localmente y registra la imagen bajo el repositorio y etiqueta indicados.

  ```bash
  docker pull alpine:latest
  ```

  > **Salida esperada.** La operación debe finalizar con un mensaje que indique que la imagen fue descargada o que ya se encontraba actualizada.
  {: .lab-note .info .compact}

  > **Nota.** Si no se especifica una etiqueta, Docker utiliza `latest` de forma predeterminada. `latest` es únicamente una etiqueta convencional y no garantiza por sí sola una política específica de estabilidad.
  {: .lab-note .info .compact}

- {% include step_label.html %} Comprueba que Alpine se encuentra ahora en el repositorio local y limita la consulta únicamente a ese repositorio.

  ```bash
  docker image ls alpine
  ```

  > **Salida esperada.** Debe mostrarse una fila para `alpine` con la etiqueta `latest`.
  {: .lab-note .info .compact}

- {% include step_label.html %} Elimina la imagen Alpine porque no tiene contenedores asociados en esta práctica. Utilizar `docker image rm` permite retirar una imagen local de forma explícita.

  ```bash
  docker image rm alpine:latest
  ```

  > **Salida esperada.** Docker debe informar que eliminó la referencia `alpine:latest` y, cuando corresponda, las capas que dejaron de estar en uso.
  {: .lab-note .info .compact}

- {% include step_label.html %} Antes de eliminar las imágenes de Ubuntu y hello-world, lista los contenedores que todavía podrían hacer referencia a ellas. En este punto deben existir `lab2-hello` y `lab2-ubuntu-interactivo`, ambos detenidos.

  ```bash
  docker ps -a --filter name=lab2-
  ```

  > **Salida esperada.** Deben observarse los contenedores `lab2-hello` y `lab2-ubuntu-interactivo`. El contenedor `lab2-ubuntu` ya fue eliminado en la tarea anterior.
  {: .lab-note .info .compact}

- {% include step_label.html %} Elimina los dos contenedores detenidos que permanecen de las tareas iniciales. Docker podrá eliminar las imágenes posteriormente porque dejarán de existir contenedores dependientes de ellas.

  ```bash
  docker rm lab2-hello lab2-ubuntu-interactivo
  ```

  > **Salida esperada.** Docker debe devolver ambos nombres y `docker ps -a --filter name=lab2-` ya no debe mostrarlos.
  {: .lab-note .info .compact}

- {% include step_label.html %} Elimina las imágenes utilizadas específicamente para las demostraciones de Ubuntu y hello-world. Este paso se realiza después de eliminar sus contenedores para evitar conflictos por referencias existentes.

  ```bash
  docker image rm ubuntu:24.04 hello-world:latest
  ```

  > **Salida esperada.** Docker debe eliminar las referencias indicadas. No elimines `agenda-contactos` ni imágenes pertenecientes a otras prácticas.
  {: .lab-note .important .compact}

- {% include step_label.html %} Lista nuevamente las imágenes para verificar que los recursos utilizados exclusivamente por esta sección fueron retirados sin modificar imágenes de otros laboratorios.

  ```bash
  docker image ls
  ```

  > **Resultado esperado.** `ubuntu:24.04`, `hello-world:latest` y `alpine:latest` ya no deben aparecer. Pueden permanecer `agenda-contactos`, imágenes de Minikube u otras imágenes preexistentes del equipo.
  {: .lab-note .info .compact}

{% assign results = site.data.task-results[page.slug].results %}
{% capture r1 %}{{ results[5] }}{% endcapture %}
{% include task-result.html title="Tarea finalizada" content=r1 %}

---

### Tarea 7. Administrar un servicio Nginx y revisar limpieza segura

Ejecutar un contenedor que genere tráfico y logs reales para practicar publicación de puertos, consulta de procesos y registros, además de conocer comandos de limpieza sin eliminar recursos ajenos al laboratorio.

#### Tarea 7.1

- {% include step_label.html %} Ejecuta Nginx en segundo plano, publica el puerto `80` del contenedor como `8080` en el host y asigna el nombre `lab2-nginx` para utilizarlo en todas las operaciones posteriores.

  ```bash
  docker run -d -p 8080:80 --name lab2-nginx nginx:alpine
  ```

  > **Salida esperada.** Docker debe descargar `nginx:alpine` si no existe localmente y devolver después el identificador del nuevo contenedor.
  {: .lab-note .info .compact}

- {% include step_label.html %} Consulta la relación de puertos publicada por Docker. El puerto `8080` pertenece al host y redirige tráfico hacia el puerto `80/tcp` del contenedor.

  ```bash
  docker port lab2-nginx
  ```

  > **Salida esperada.** Debe mostrarse una relación similar a `80/tcp -> 0.0.0.0:8080`. En equipos con IPv6 también puede aparecer una entrada asociada a `[::]:8080`.
  {: .lab-note .info .compact}

- {% include step_label.html %} Abre Google Chrome y navega a la dirección publicada para generar una solicitud HTTP real hacia Nginx.

  ```text
  http://localhost:8080
  ```

  > **Salida esperada.** Debe mostrarse la página predeterminada de bienvenida de Nginx, confirmando que el mapeo entre el puerto del host y el puerto del contenedor funciona correctamente.
  {: .lab-note .info .compact}

- {% include step_label.html %} Consulta los logs de Nginx después de acceder desde el navegador. A diferencia del contenedor Ubuntu, Nginx escribe solicitudes HTTP en sus registros estándar.

  ```bash
  docker logs lab2-nginx
  ```

  > **Salida esperada.** Deben aparecer una o más entradas correspondientes a solicitudes `GET`, normalmente incluyendo `/` y posiblemente `/favicon.ico`.
  {: .lab-note .info .compact}

- {% include step_label.html %} Consulta los procesos que se encuentran ejecutándose dentro del contenedor. `docker top` permite observar el proceso principal de Nginx y sus procesos de trabajo sin abrir una terminal interna.

  ```bash
  docker top lab2-nginx
  ```

  > **Salida esperada.** Deben mostrarse procesos relacionados con `nginx`, incluyendo el proceso principal y uno o más procesos worker.
  {: .lab-note .info .compact}

- {% include step_label.html %} Revisa el espacio utilizado por objetos Docker antes de explorar comandos de limpieza. `docker system df` presenta un resumen de imágenes, contenedores, volúmenes locales y caché de construcción.

  ```bash
  docker system df
  ```

  > **Salida esperada.** Se mostrará una tabla con columnas como `TYPE`, `TOTAL`, `ACTIVE`, `SIZE` y `RECLAIMABLE`.
  {: .lab-note .info .compact}

- {% include step_label.html %} Detén Nginx para disponer de un contenedor detenido y demostrar el comportamiento de `docker container prune`.

  ```bash
  docker stop lab2-nginx
  ```

  > **Salida esperada.** Docker debe devolver `lab2-nginx`.
  {: .lab-note .info .compact}

- {% include step_label.html %} Ejecuta `docker container prune` únicamente para observar la confirmación que Docker solicita antes de eliminar todos los contenedores detenidos. Cuando aparezca la pregunta, responde **`N`** y presiona Enter.

  ```bash
  docker container prune
  ```

  > **Importante.** Responde `N`. Este comando puede eliminar otros contenedores detenidos que no pertenecen a esta práctica, por lo que no se confirmará la limpieza global.
  {: .lab-note .important .compact}

  > **Salida esperada.** Docker debe cancelar la operación y `lab2-nginx` debe continuar existiendo en estado detenido.
  {: .lab-note .info .compact}

- {% include step_label.html %} Ejecuta `docker system prune` para reconocer la advertencia de limpieza general. Cuando Docker solicite confirmación, responde nuevamente **`N`** para evitar eliminar objetos pertenecientes a otros proyectos.

  ```bash
  docker system prune
  ```

  > **Importante.** `docker system prune` elimina, si se confirma, contenedores detenidos, redes no utilizadas, imágenes colgantes y caché de construcción. Los volúmenes no se eliminan por defecto; para incluirlos se requiere una opción adicional. En esta práctica no confirmes la operación.
  {: .lab-note .important .compact}

  > **Salida esperada.** La operación debe cancelarse después de responder `N`.
  {: .lab-note .info .compact}

- {% include step_label.html %} Elimina manualmente el contenedor Nginx detenido y después elimina únicamente la imagen `nginx:alpine` utilizada para esta demostración.

  ```bash
  docker rm lab2-nginx
  ```
  ```bash
  docker image rm nginx:alpine
  ```

  > **Salida esperada.** Docker debe eliminar primero el contenedor y posteriormente la referencia de imagen. Si la imagen es utilizada por otro contenedor ajeno a la práctica, no fuerces su eliminación.
  {: .lab-note .info .compact}

- {% include step_label.html %} Realiza una comprobación final de los recursos creados específicamente con el prefijo `lab2-` y verifica que ya no existan contenedores del laboratorio.

  ```bash
  docker ps -a --filter name=lab2-
  ```

  > **Resultado esperado.** No debe aparecer ningún contenedor creado por esta práctica. Otros contenedores del equipo pueden permanecer sin cambios.
  {: .lab-note .info .compact}

{% assign results = site.data.task-results[page.slug].results %}
{% capture r1 %}{{ results[6] }}{% endcapture %}
{% include task-result.html title="Tarea finalizada" content=r1 %}

---

### Tarea 8. Documentar los comandos y conceptos esenciales

Registrar los comandos utilizados y las diferencias entre las principales operaciones para consolidar el aprendizaje y disponer de una referencia rápida para prácticas posteriores.

#### Tarea 8.1

- {% include step_label.html %} Confirma que te encuentras en la raíz de `lab2-dockerops` y abre el archivo `README.md` creado al inicio de la práctica.

  ```bash
  cd ~/Desktop/dockerlabs/lab2-dockerops
  ```
  ```bash
  code README.md
  ```

  > **Salida esperada.** VS Code debe abrir `README.md` para edición dentro del directorio correspondiente a la Práctica 2.
  {: .lab-note .info .compact}

- {% include step_label.html %} Agrega el siguiente contenido al archivo. La tabla resume los comandos principales y la sección final refuerza las diferencias entre crear, ejecutar procesos, detener y eliminar contenedores.

  ```markdown
  # Práctica 2. Operaciones esenciales con contenedores Docker

  ## Comandos principales

  | Comando | Descripción |
  |---------|-------------|
  | `docker run --name lab2-hello hello-world` | Crea y ejecuta un nuevo contenedor desde una imagen. |
  | `docker ps` | Lista los contenedores actualmente en ejecución. |
  | `docker ps -a` | Lista contenedores en ejecución y detenidos. |
  | `docker run -it ubuntu:24.04 bash` | Crea un contenedor y conecta una terminal interactiva a Bash. |
  | `docker exec -it <nombre> bash` | Ejecuta un proceso Bash dentro de un contenedor que ya está activo. |
  | `docker inspect <nombre>` | Muestra la configuración y metadatos detallados del contenedor. |
  | `docker logs <nombre>` | Recupera la salida estándar y de error registrada por el contenedor. |
  | `docker stats <nombre>` | Muestra estadísticas de uso de recursos en tiempo real. |
  | `docker stop <nombre>` | Detiene un contenedor en ejecución. |
  | `docker start <nombre>` | Inicia nuevamente un contenedor previamente detenido. |
  | `docker restart <nombre>` | Detiene y vuelve a iniciar el mismo contenedor. |
  | `docker rm <nombre>` | Elimina un contenedor detenido. |
  | `docker image ls` | Lista las imágenes disponibles localmente. |
  | `docker search --limit 10 alpine` | Busca repositorios públicos desde el cliente Docker. |
  | `docker pull alpine:latest` | Descarga una imagen y etiqueta específicas. |
  | `docker image rm alpine:latest` | Elimina una referencia de imagen local. |
  | `docker port <nombre>` | Muestra las publicaciones de puertos del contenedor. |
  | `docker top <nombre>` | Muestra los procesos en ejecución dentro del contenedor. |
  | `docker system df` | Resume el uso de espacio ocupado por objetos Docker. |
  | `docker container prune` | Elimina todos los contenedores detenidos después de confirmación. |
  | `docker system prune` | Limpia determinados objetos Docker no utilizados después de confirmación. |

  ## Diferencias importantes

  - **docker run:** crea un contenedor nuevo a partir de una imagen y ejecuta su proceso configurado.
  - **docker exec:** ejecuta un proceso adicional dentro de un contenedor que ya está en ejecución.
  - **docker stop:** detiene un contenedor sin eliminarlo.
  - **docker start:** vuelve a iniciar un contenedor existente que estaba detenido.
  - **docker restart:** detiene e inicia nuevamente el mismo contenedor en una sola operación.
  - **docker rm:** elimina el objeto contenedor; no elimina automáticamente la imagen desde la que fue creado.
  - **imagen:** plantilla de solo lectura utilizada para crear contenedores.
  - **contenedor:** instancia ejecutable de una imagen con su propia configuración y capa escribible.
  ```

- {% include step_label.html %} Guarda `README.md` y realiza una última consulta para confirmar que Docker continúa operativo y que no quedan contenedores identificados con el prefijo usado durante la práctica.

  ```bash
  docker ps -a --filter name=lab2-
  ```
  ```bash
  docker image ls
  ```

  > **Resultado esperado.** No deben quedar contenedores `lab2-*`. Las imágenes de otros laboratorios, como `agenda-contactos`, o recursos preexistentes del equipo pueden continuar disponibles.
  {: .lab-note .important .compact}

{% assign results = site.data.task-results[page.slug].results %}
{% capture r1 %}{{ results[7] }}{% endcapture %}
{% include task-result.html title="Tarea finalizada" content=r1 %}