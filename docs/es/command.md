# Línea de Comandos

Aquí tienes los comandos más comunes que puedes usar en **RKD** **ROCKETDOO**.

> Podés usar tanto `rocketdoo` como el alias corto `rkd` — ambos son equivalentes.

> **TIP:** Combiná cualquier comando con `--help` para ver sus flags y opciones.  
> Ejemplo: `rkd build --help`

---

## General

* Versión de Rocketdoo:

~~~
rkd --version
~~~

![rkd --version](../img/term-version.svg)

* Ayuda y comandos disponibles:

~~~
rkd --help
~~~

![rkd --help](../img/term-help.svg)

* Ver la ayuda de un comando, sin el flag:

~~~
rkd help              # lo mismo que rkd --help
rkd help instance     # la ayuda de rkd instance
~~~

### Opciones globales

| Opción | Qué hace |
|---|---|
| `--version` | Imprime la versión y sale. |
| `-v, --verbose` | Salida extra en cuatro comandos: `rkd scaffold` nombra cada archivo que copia, `rkd deploy run` y `rkd instance deploy` imprimen el traceback de Python cuando fallan, y `rkd del` —que ya lista cada archivo— los sigue listando cuando además pasás `-q`. |
| `-c, --config PATH` | Se acepta y se guarda, pero todavía nadie lo lee — hoy no tiene ningún efecto. |
| `--help` | La ayuda del comando. |

> **Una opción global va antes del subcomando.** `rkd -v instance deploy --env prod` funciona;
> `rkd instance deploy -v` no, porque `-v` es de `rkd` y no de `instance deploy`.

---

## Configuración del Proyecto

* Crear el árbol de directorios y archivos:

~~~
rkd scaffold
rkd scaffold --force      # sobrescribir lo que ya esté
~~~

> **`--template` existe y hoy no hace nada.** `rkd scaffold -t basic|advanced|minimal` se acepta,
> pero los tres valores copian los mismos archivos: el valor nunca llega al código que los elige. Sin
> `--force`, lo que ya existe se saltea con un aviso en vez de sobrescribirse.

* Iniciar el asistente de configuración:

~~~
rkd init
~~~

* O crear el entorno directamente desde un perfil soportado, sin responder preguntas:

~~~
rkd init --profile odoo18-ce
~~~

* Ver información detallada del proyecto actual:

~~~
rkd info
~~~

![rkd info](../img/term-info.svg)

> Desde la 3.5, `rkd info` también avisa cuando un módulo bajo `addons/` está en un subdirectorio
> que el `addons_path` de Odoo no cubre. Sólo avisa, nunca escribe. Los que escriben la ruta son:
> `rkd up`, `rkd restart`, `rkd build --rebuild`, `rkd ci prepare`, el Up de la GUI y el update por
> módulo.

---

## Golden Paths (`rkd profiles`)

> **Nuevo en 3.2, ampliado en 3.7.** Un *golden path* es una combinación soportada, con nombre
> propio, de versión de Odoo, edición y versión de PostgreSQL. Rocketdoo trae doce —Odoo 15 a **20**,
> Community y Enterprise— y son la fuente de verdad tanto para el asistente de `rkd init` como para
> `rkd init --profile`.

* Ver la matriz completa:

~~~
rkd profiles list
~~~

![Matriz de golden paths: doce perfiles, Odoo 15 a 20, Community y Enterprise, con su versión de PostgreSQL y nivel de soporte](../img/term-profiles-list.svg)

* Ver el detalle de un perfil:

~~~
rkd profiles show odoo19-ce
~~~

![rkd profiles show odoo19-ce](../img/term-profiles-show.svg)

* Crear ese entorno de punta a punta, sin pasar por el asistente:

~~~
mkdir mi-proyecto && cd mi-proyecto
rkd scaffold
rkd init --profile odoo18-ce
rkd up -d
~~~

### Niveles de soporte

| Nivel | Qué significa |
|---|---|
| **golden** | El CI renderiza **y construye** esta combinación en cada PR de release. Son las que conviene elegir. |
| **best effort** | Está dentro de los requisitos que Odoo declara y el asistente la ofrece, pero el CI no la construye. Se aceptan reportes, sin garantía. |

Hoy las combinaciones golden son `odoo15-ce`, `odoo18-ce`, `odoo19-ee` y `odoo20-ce`: entre las
cuatro cubren los tres sistemas base distintos que usan las imágenes `odoo:`, las dos ediciones y la
versión actual.

### Matriz de compatibilidad

Los datos por imagen se leyeron de las imágenes `odoo:` publicadas; los mínimos de PostgreSQL salen
de la documentación de instalación de Odoo.

| Odoo | Base | Python | pip | PostgreSQL mínimo | Recomendado |
|---|---|---|---|---|---|
| 15.0 | debian-bullseye | 3.9 | 20.3.4 | 12 | 14 |
| 16.0 | debian-bullseye | 3.9 | 20.3.4 | 12 | 14 |
| 17.0 | ubuntu-jammy | 3.10 | 22.0.2 | 12 | 15 |
| 18.0 | ubuntu-noble | 3.12 | 24.0 | 12 | 16 |
| 19.0 | ubuntu-noble | 3.12 | 24.0 | **13** | 16 |
| 20.0 | ubuntu-noble | 3.12 | 24.0 | **16** | 17 |

Odoo 19 subió el mínimo de PostgreSQL de 12 a 13, y **Odoo 20 lo volvió a subir a 16**: el salto más
grande de la serie. Rocketdoo valida la combinación al cargar el perfil: un `db_version` por debajo
del mínimo de esa versión de Odoo es un error, no una advertencia, así que el asistente ya no puede
generar un entorno que no arranque.

> **Pasar un proyecto existente a Odoo 20.** Como la imagen comparte base con la 18 y la 19, el
> `Dockerfile` generado no necesita ningún cambio — pero un proyecto parado en PostgreSQL 14 o 15 no
> puede cambiar de versión sin más. Primero hay que migrar la base a 16 o superior; la matriz ahora
> rechaza la combinación en vez de dejarla pasar y fallar al arrancar.

> **Odoo 19 y AI:** las funciones de AI de Odoo 19 necesitan la extensión `pgvector`, que se
> distribuye para PostgreSQL 15 en adelante. `rkd profiles show odoo19-*` avisa cuando el perfil usa
> una versión menor.

> **Enterprise:** cualquier perfil `*-ee` espera un directorio `./enterprise` con los add-ons de Odoo
> Enterprise (requiere suscripción), al mismo nivel que `addons/`, antes de correr `rkd up -d`.

---

## Gestión de Contenedores

* Lanzar el despliegue de Odoo (iniciar contenedores en modo detached):

~~~
rkd up -d
~~~

* Conocer el estado de tus contenedores y de tus últimos despliegues:

~~~
rkd status
~~~

![rkd status](../img/term-status.svg)

> **`rkd status` ganó dos tablas en la 3.22.** Además del `docker compose ps` crudo que siempre
> imprimió, ahora compara lo *declarado* contra lo que *hay*: una tabla **Services** con cada
> servicio que declara tu `docker-compose.yaml` y si está corriendo, y una tabla **Deployments** con
> el último resultado registrado de cada target de `.rkd/deploy.yaml` y cada entorno de
> `.rkd/instance.yaml`. Un destino que nunca se desplegó lo dice. Sin Docker instalado, el comando
> ahora lo avisa por stderr e igual imprime la tabla de despliegues, en vez de frenar en la primera
> línea.

* Detener todos los contenedores:

~~~
rkd stop
~~~

* Reiniciar los contenedores:

~~~
rkd restart
~~~

* Eliminar los contenedores:

~~~
rkd down
~~~

* Eliminar contenedores y sus volúmenes asociados:

~~~
rkd down -v
~~~

* Pausar los contenedores sin detenerlos:

~~~
rkd pause
~~~

* Reiniciar sólo algunos servicios, con un timeout:

~~~
rkd restart web
rkd restart --timeout 30 web db
~~~

* Pasarle cualquier otra cosa directamente a `docker compose`:

~~~
rkd up -d --scale web=2
rkd down --remove-orphans
~~~

> **Cada uno de estos existe también bajo `rkd docker`.** `rkd docker up`, `rkd docker down`,
> `rkd docker restart`, `rkd docker stop`, `rkd docker pause`, `rkd docker status` y
> `rkd docker logs` son los mismos comandos bajo un nombre de grupo — útil cuando querés que quede
> a la vista que la llamada termina en `docker compose`. `rkd build` existe sólo a nivel raíz.

* Construir la imagen, o construirla y recrear los contenedores:

~~~
rkd build                 # docker build . — los contenedores en marcha siguen con la imagen anterior
rkd build --rebuild       # docker compose up -d --build — construye y recrea
rkd build --tag mi-imagen # ponerle nombre a la imagen
~~~

> **`rkd build` fuerza BuildKit (3.16).** Corre con `DOCKER_BUILDKIT=1`, porque el `Dockerfile`
> generado copia el `requirements.txt` con un glob. El builder clásico rechaza un `COPY` cuya única
> fuente es un glob que no matchea nada, y por eso el glob comparte su línea con
> `install_dependencies.sh` —un archivo que siempre existe—, así los dos builders lo aceptan con y
> sin el archivo. Si exportaste `DOCKER_BUILDKIT=0` a propósito, `rkd build` lo ignora;
> `docker compose build` y `rkd up -d --build` sí lo respetan.

* Reconstruir y reiniciar contenedores en un solo paso:

~~~
rkd build --rebuild
~~~

* Ver los logs de los contenedores:

~~~
rkd logs
~~~

* Seguir los logs en tiempo real de un contenedor específico:

~~~
rkd logs <nombre_contenedor> -f
~~~

---

## Compartir Entornos

* Empaquetar todo tu proyecto Odoo completo para compartir con otros desarrolladores:

~~~
rkd pack                   # entorno completo + backup de la base + filestore
rkd pack --no-db           # sólo los archivos del entorno
rkd pack -o /tmp/mi.zip    # elegir la ruta de salida
rkd pack --db-name demo    # elegir la base, cuando el proyecto tiene varias
rkd pack --yes             # sin preguntar: sigue sin backup si el contenedor de base está caído
~~~

* Desempaquetar el proyecto compartido en un directorio previamente creado:

~~~
rkd unpack                 # configuración completa: puertos, SSH, restore de la base
rkd unpack --build         # reconstruir la imagen Docker primero (recomendado la primera vez)
rkd unpack --no-restore    # saltear el restore de la base
rkd unpack --ssh-key NOMBRE  # usar esta clave de ~/.ssh/ en vez de preguntar
rkd unpack --no-ssh        # el proyecto no tiene repositorios privados
rkd unpack --yes           # aceptar las sugerencias ante conflictos de puertos
~~~

### Qué nunca entra al ZIP

> **Desde la 3.9.2.** `rkd pack` le entregaba las credenciales del emisor a quien recibiera el
> archivo.

El archivo deja afuera `.ssh/`, `.rkd/secrets/`, `.rkd/instance.yaml`, `.rkd/deploy.yaml`,
`traefik/certs/acme.json` y todo `*.env` (salvo `*.env.example`), y **ningún enlace simbólico entra**
— un enlace apuntando a un archivo de secretos sacaba ese archivo del proyecto. Los hard links se
detectan por inodo. También descarta `.rkd/deploy_backups`, que guarda el historial de backups del
emisor y a nadie más le sirve. El panel final nombra todo lo que dejó afuera, que es justamente la
lista que el receptor tiene que reescribir de su lado.

> **Dos credenciales sí viajan, a propósito.** `odoo_pg_pass` y `config/odoo.conf` se empaquetan,
> porque sin ellos el entorno compartido no arranca: Compose monta el primero como secreto de Docker y
> el Dockerfile copia el segundo al construir. Son las credenciales locales del entorno que se está
> entregando, que es el sentido del ZIP — así que tratá un archivo de Rocketdoo como algo que le
> mandás a un compañero, no como algo que publicás.

Desde la 3.10 el verificador lee los primeros 64 KiB de cada entrada buscando cabeceras PEM en vez de
confiar en los nombres de archivo, y separa los dos casos: un aviso **rojo** cuando se coló un archivo
que Rocketdoo declara secreto, y uno **amarillo**, más tranquilo, cuando algo simplemente se lee como
una clave privada — un proyecto Enterprise suele llevar unos cinco, de las localizaciones de Odoo.

El ZIP tampoco se empaqueta a sí mismo, ni arrastra los backups que dejaron packs anteriores (3.8.1).

### La copia restaurada recibe su propia identidad Compose

> **Desde la 3.9.** Cuando el nombre de proyecto Compose que viene en el archivo ya lo usa otro
> directorio de tu host, `rkd unpack` renombra la copia en vez de chocar con el original.

Dos copias compartiendo un nombre de proyecto hacían que Compose tratara los contenedores del
original como propios de la copia —recreándolos y destruyéndolos— y que el restore corriera
`DROP DATABASE` sobre los datos del original. El renombre es todo o nada y cubre `name:`, `image:`,
cada `container_name` (incluido el de Mailpit comentado), definiciones y referencias de volúmenes, y
`db_host` en `config/odoo.conf`.

La detección consulta `docker compose ls` **y** mira las etiquetas de los volúmenes, porque un
proyecto bajado con `rkd down` (sin `-v`) no figura en el primero y sus volúmenes siguen en disco. Si
Docker no responde, no se renombra nada: Rocketdoo nunca adivina. La CLI pregunta —`Rename this copy
to <sugerido>?`—, `--yes` acepta, y la GUI acepta sola.

La copia también se lleva sus propios puertos cuando el original los tiene tomados, y el mensaje
distingue "este puerto está en uso" de "este puerto es de la otra copia, que está apagada".

---

## Utilidades

* Eliminar archivos `.Identifier` generados por WSL2 al copiar archivos desde Windows:

~~~
rkd del -i
~~~

* Previsualizar qué archivos se eliminarían (simulación, sin borrar nada):

~~~
rkd del -i --dry-run
~~~

* Actualizar masivamente los paquetes de módulos cargados como repositorios públicos con Gitman:  
(Este comando debe ejecutarse dentro del contenedor.)

~~~
gitman update
~~~

### Comandos que no están en `--help`

> **Nuevo en la 3.10.** El epílogo de `rkd --help` termina con una línea sobre un cohete que sigue en
> la plataforma. Es una pista.

~~~
rkd launch
~~~

Un cohete sube por un campo de estrellas en la pantalla alternativa de la terminal —como `vim` o
`less`, así que tu scrollback queda intacto— y el vuelo termina en una de seis frases del "Zen de
Odoo" sobre customizar con Studio. La animación se saltea sin TTY, con `TERM` en `dumb` o `unknown`,
o en una terminal menor a 25×13, pero **el mensaje se imprime igual**, así que `rkd launch | cat` se
lee. Respeta `NO_COLOR`.

**Desde la 3.19 la última línea es una pista**, y lleva a un segundo comando oculto:

~~~
rkd snoopy
~~~

Catorce segundos del encendido del Apolo 13, dibujados en braille, y después por qué esos catorce
segundos importan — el encendido que trajo a la tripulación de vuelta se cronometró a mano, con un
reloj pulsera. Igual que `launch`, la animación se saltea sin TTY, con `TERM` en `dumb` o `unknown`,
o donde la terminal no pueda imprimir braille — y necesita más lugar: **40×17**, contra los 25×13 de
`launch`. El texto se imprime igual.

**Desde la 3.23 la cadena sigue**, con dos más:

~~~
rkd server-down     # un chiste viejo de sysadmins, y una verdad sobre los backups
rkd amazing-grace   # un homenaje a Grace Hopper
~~~

Los dos se comportan como los anteriores: la animación necesita una terminal que pueda imprimir
braille, de **60×22** y **60×24**, y el texto sale igual.

---

## 📦 Dependencias del proyecto (`requirements.txt`)

> **Nuevo en la 3.16.** Un `requirements.txt` en la raíz de tu proyecto —al lado del `Dockerfile` y
> del `docker-compose.yaml`— se instala en todos los lugares donde Rocketdoo construye Odoo. Antes de
> la 3.16 el archivo se ignoraba por completo.

Ahí van los paquetes Python que tus propios módulos declaran en `external_dependencies`:

~~~
# requirements.txt
authlib
python-ldap
~~~

Rocketdoo lo instala en los tres lugares donde construye Odoo:

| Camino | Cuándo corre |
|---|---|
| Docker, en local | Al construir la imagen — `rkd build`, `rkd build --rebuild`, `rkd up -d --build` |
| Docker, en el VPS | En cada `rkd instance deploy` de un entorno `docker` |
| Nativo, en el VPS | En cada `rkd instance deploy` de un entorno `native` |

El archivo es opcional. Si no está, el build local imprime `no requirements.txt in the project,
skipping` y sigue; en los caminos del VPS el paso directamente no se genera, en silencio.

> **Un proyecto creado antes de la 3.16 no lo recibe solo.** El `Dockerfile` local se renderiza una
> sola vez, en `rkd init`, y Rocketdoo no lo parcha para los requirements. O regenerás el
> `Dockerfile`, o agregás las dos piezas a mano: `requirements.tx[t]` dentro de la línea
> `COPY ./install_dependencies.sh …` que ya está, y el bloque `RUN` que lo instala. Los caminos del
> VPS no necesitan nada: los dos se regeneran en cada deploy, así que alcanza con redesplegar.

### Cuando el build se detiene porque Odoo dejó de importar

Después de instalar viene un chequeo, y el build falla si no pasa:

~~~
ERROR: Odoo stopped importing after installing requirements.txt. A dependency upgraded a package
Odoo relies on; if the traceback above names OpenSSL/GEN_EMAIL, add 'pyopenssl' to requirements.txt
(#336).
~~~

Una dependencia tuya puede actualizar un paquete del que depende el propio Odoo y dejarlo sin poder
arrancar — el caso medido es `authlib`, que trae un `cryptography` más nuevo y deja incompatible al
`pyOpenSSL` que instaló apt. **La solución es agregar `pyopenssl` a tu `requirements.txt`.**

Sin este chequeo el build terminaba en verde y el contenedor no levantaba, que es el mismo fallo
silencioso un escalón más abajo. Dos cosas que conviene saber: nombra `pyopenssl` porque es el caso
que se midió —cualquier dependencia que pise algo que Odoo necesita falla igual con otro nombre en el
traceback— y lo que prueba es que *el intérprete puede importar Odoo*, no que tus módulos importen.
Un `external_dependencies` mal escrito sigue fallando después, al cargar la base.

> **Una dependencia que no compila ahora frena un build que antes pasaba.** Hasta la 3.15 el archivo
> se ignoraba, así que un proyecto cuya dependencia necesita cabeceras que la imagen no trae
> construía bien y fallaba en runtime. Por eso la 3.16 es minor y no patch.

> **En un VPS nativo la instalación es permanente.** Rocketdoo le saca el marcador
> `EXTERNALLY-MANAGED` al Python del sistema del servidor e instala `python3-pip`, `python3-dev` y
> `build-essential` al lado. Lo que se instala ahí no se desinstala nunca: sacar el
> `requirements.txt` quita el paso, no lo que ya quedó instalado.

---

## 📚 Repos de terceros (`rkd gitman`)

Gitman clona los repositorios Odoo externos de los que depende tu proyecto —módulos de OCA, un addon
de la comunidad, un repositorio propio— así no terminan copiados dentro de tu historia de git. El
clonado ocurre dentro de la imagen, bajo `/usr/lib/python3/dist-packages/odoo/external_addons`, no en
una carpeta de tu proyecto.

~~~
rkd gitman init           # crear gitman.yaml y engancharlo al proyecto
rkd gitman init --force   # sobrescribir un gitman.yaml existente
~~~

El comando escribe `gitman.yaml` y agrega las rutas clonadas al `addons_path` de
`config/odoo.conf`. Cuando declarás al menos un repositorio, además se asegura de que el `Dockerfile`
efectivamente corra `gitman install` al construir. Después, reconstruís:

~~~
rkd build --rebuild
~~~

El mismo archivo se puede editar desde la GUI, en la pantalla **Módulos** — ver
[Repositorios externos](gui.md#modulos).

### Qué cambió en la 3.17

> **Guardar Gitman ahora actualiza el `addons_path`, y además poda.** Hasta la 3.17, agregar un
> repositorio desde la GUI escribía `gitman.yaml` y nada más: el repositorio se clonaba al construir
> y Odoo no lo veía nunca, porque nada lo nombraba en el `addons_path`. Borrar un repositorio dejaba
> su ruta ahí para siempre, porque el código viejo sólo sabía agregar.

Las dos direcciones corren ahora cada vez que se guarda Gitman —con `rkd init`, `rkd gitman init` o
cualquiera de las dos acciones de la GUI— y además en la corrida de `rkd ci prepare` que crea el
`odoo.conf`. **Es un cambio de comportamiento que
conviene tener presente:** la primera corrida después de actualizar saca las rutas que ya no
corresponden a ningún repositorio, y no puede distinguir una que agregaste a mano de un resto viejo,
mientras cuelgue directamente de la raíz de Gitman. No hay flag para conservarla.

Hay cuatro guardas que acotan lo que la poda puede tocar: sólo se administran los *hijos directos* de
la raíz de Gitman, así que un repositorio cuyos módulos viven más abajo (`repo/addons/`) lo agregás
vos y sobrevive; un `gitman.yaml` ilegible se distingue de uno sin repositorios, así que un archivo
agarrado a medio escribir no borra el bloque; un `location` absoluto, o que sea `extra-addons` o un
ancestro suyo, se saltea en vez de obedecerse; y una fuente cuyo `name` sacaría la ruta de la raíz se
descarta.

> **`rkd up`, `rkd restart` y `rkd build --rebuild` no tocan el bloque de Gitman.** Sincronizan el
> bloque que Rocketdoo administra bajo la raíz de addons, que sí podan. Las rutas de Gitman se
> sincronizan al guardar Gitman, no al levantar el proyecto.

> **Tu `location` ya no se pisa.** Guardar desde la GUI antes forzaba `location: external_addons` y
> dejaba huérfano lo que estuviera bajo la raíz vieja.

### Un Dockerfile que no corre Gitman

Un proyecto creado sin repositorios de terceros quedaba con las dos líneas de Gitman comentadas para
siempre, así que escribir `gitman.yaml` más tarde no cambiaba nada: la imagen ni siquiera lo copiaba.
Desde la 3.17, guardar Gitman repara el `Dockerfile` y te lo dice:

~~~
✓ Dockerfile now runs gitman install
~~~

Si el `Dockerfile` fue editado a mano, la reparación no lo reconoce y, en vez de adivinar, no toca el
archivo y te nombra las dos líneas que faltan:

~~~
⚠  Dockerfile does not run gitman; add these lines:
COPY ./gitman.yaml /usr/lib/python3/dist-packages/odoo/
RUN gitman install -r /usr/lib/python3/dist-packages/odoo/
~~~

> **El aviso llega al guardar, no al reconstruir.** Nada chequea el `Dockerfile` al construir, así
> que ignorar la notificación te deja un build en verde que no instala nada.

> **Un `gitman.yaml` sin repositorios está bien (3.17).** Es exactamente lo que deja la GUI cuando
> inicializás el archivo o quitás el último repositorio. El build saltea el paso e imprime
> `no gitman sources in the project, skipping` en vez de fallar, que es lo que hacía antes. Un
> proyecto cuyo `Dockerfile` fue reparado —y no generado— por la 3.17 lleva las dos líneas simples,
> sin esa guarda; regenerá el `Dockerfile` si la querés.

---

## ⚙️ Integración Continua (`rkd ci`)

> **Nuevo en la 3.5.** `rkd ci` escribe un workflow de GitHub Actions **para tu proyecto** — no para
> Rocketdoo. Lintea tus addons y, opcionalmente, los instala contra un Odoo real.

![rkd ci --help](../img/term-ci-help.svg)

* Generar `.github/workflows/rkd-ci.yml`:

~~~
rkd ci init
~~~

En una terminal esto **te pregunta cuándo debe correr el job de instalación**, con `pull_request`
como valor por defecto. Respondé de entrada, o saltate la pregunta:

~~~
rkd ci init -y                              # toma el default, sin preguntar
rkd ci init --install-trigger never         # sólo lint
~~~

![rkd ci init -y](../img/term-ci-init.svg)

| Opción | Descripción |
|--------|-------------|
| `--install-trigger` | Cuándo corre el job de instalación: `pull_request`, `push`, `manual`, `never`. Se pregunta si lo omitís; `pull_request` sin terminal |
| `--force` | Sobreescribir un workflow que difiera del render actual |
| `-y, --yes` | Saltear la pregunta del install-trigger y tomar el default |

Nunca pisa un archivo que difiera de lo que escribiría, sin `--force`, venga la diferencia de una
edición a mano o de un cambio de configuración. Lo que te informa: `Created:` si el archivo es
nuevo, *already up to date* si coincide, una advertencia que nombra `--force` si difiere, y
`Overwritten:` cuando se lo pasás.

* Regenerar los archivos que un clon limpio no trae:

~~~
rkd ci prepare
~~~

![rkd ci prepare](../img/term-ci-prepare.svg)

`config/odoo.conf` y `odoo_pg_pass` están gitignoreados — tienen credenciales —, así que un clon
limpio no los tiene. El build copia `config/odoo.conf` dentro de la imagen
(`COPY ./config/odoo.conf`) y compose le pasa `odoo_pg_pass` como secret al levantar, así que sin
este paso un checkout limpio no llega a ningún lado. También sincroniza el `addons_path`. Nunca
sobreescribe un `odoo.conf` que ya exista, que es lo que está informando la salida de arriba.

Pasá `--admin-passwd` para fijar el master password que escribe; si no, se genera uno.

> **En la corrida que escribe el `odoo.conf`, esperá una línea que se ve peor de lo que es.** Cuando
> `ci prepare` crea el archivo también sincroniza el bloque de Gitman del `addons_path` — y desde la
> 3.17 lo hace use el proyecto Gitman o no, así que un clone perfectamente sano imprime
> `Could not sync gitman paths (skipped): …/gitman.yaml is missing or unreadable`. No hay nada mal:
> no había archivo de Gitman que sincronizar. Una corrida posterior que encuentra el `odoo.conf` ya
> hecho se saltea el paso entero y no dice nada.

* Listar los módulos instalables que Odoo puede realmente alcanzar:

~~~
rkd ci modules
~~~

![rkd ci modules](../img/term-ci-modules.svg)

Los imprime separados por comas en stdout, para `MODULES=$(rkd ci modules)` dentro del workflow.

### Qué hace el workflow generado

| Job | Cuándo corre | Qué cuesta |
|-----|--------------|------------|
| **Lint** | En cada pull request, en los push a la rama por defecto, y a mano | Segundos |
| **Instalación** | En pull requests contra la rama por defecto, por defecto | Varios minutos |

El workflow se dispara con `pull_request`, con `push` **sólo a la rama por defecto**, y con
`workflow_dispatch`. Pushear una rama de feature sin un pull request abierto no corre nada. El job
de lint corre `ruff check` sobre `addons/` y después `rkd deploy validate -p addons`.

El job de instalación es el caro, y por eso viene limitado por defecto. En repos **privados** el
plan Free da 2.000 minutos de Actions por mes compartidos entre toda tu cuenta; los repos
**públicos** no consumen esa cuota. Cambiá el disparador con `--install-trigger` si ese reparto no
te sirve.

> Esos números son de GitHub, no de Rocketdoo, y GitHub los cambia:
> [mirá la facturación de Actions vigente](https://docs.github.com/en/billing/managing-billing-for-github-actions/about-billing-for-github-actions).

**Lint de los manifests.** Las reglas por defecto de ruff marcan `B018` en todo `__manifest__.py` —
por definición de Odoo es un dict literal suelto —, así que el workflow generado pasa
`--extend-per-file-ignores "**/__manifest__.py:B018"`. Sin eso el lint sale rojo en todo proyecto
Odoo.

> `rkd ci init` se despide diciendo *"the lint job runs ruff with its default rules"*. El workflow
> generado sí agrega la excepción de arriba — el impreciso es el mensaje, no el workflow.

### Qué queda fuera del camino generado

- **Enterprise y repos privados por SSH.** El workflow se emite igual, sin el job de instalación y
  con el motivo como comentario: un runner no tiene acceso a tus fuentes privadas.
- **Fuentes privadas de Gitman.** `rkd ci init` avisa si `gitman.yaml` tiene fuentes `git@`/`ssh://`,
  pero no puede distinguir un HTTPS privado de uno público: ese build falla en el runner sin aviso
  previo.
- **Deploy a staging.** Diferido a propósito: `rkd deploy` no tiene forma headless de generar un
  `deploy.yaml`, así que el workflow generado sólo lintea e instala.

---

## 📧 Mail — Testing de Email con Mailpit (`rkd mail`)

Mailpit es un servidor SMTP local con interfaz web que captura todos los emails salientes de Odoo en lugar de enviarlos realmente. Ideal para probar flujos de email sin afectar a usuarios reales.

* Activar Mailpit (inicia el servicio y configura el SMTP de Odoo automáticamente):

~~~
rkd mail on
~~~

* Desactivar Mailpit y restaurar la configuración SMTP predeterminada:

~~~
rkd mail off
~~~

* Ver el estado actual de Mailpit:

~~~
rkd mail status
~~~

![rkd mail status](../img/term-mail-status.svg)

* Abrir la interfaz web de Mailpit en el navegador:

~~~
rkd mail open
~~~

### Mailpit elige un puerto de host libre

> **Desde la 3.9.1.** Los puertos del host ya no son fijos en 1025 y 8025, así que dos proyectos
> Rocketdoo con Mailpit activo ya no chocan.

`rkd mail on` lee los puertos declarados en el compose, los conserva cuando están libres y toma el
siguiente libre cuando no — contando también los puertos que declara un proyecto hermano que está
apagado, no sólo los que están en uso ahora mismo. Imprime cuáles tomó y **los escribe en el compose
al activar Mailpit**; `rkd mail off` sólo comenta el bloque y deja esos números donde están, así el
proyecto conserva los mismos puertos la próxima vez y un favorito del navegador sigue sirviendo.

`rkd mail open` y `rkd mail status` leen el puerto publicado real en vez de dar por sentado el 8025,
que es justamente por lo que el panel de estado es el lugar donde mirar la dirección de la interfaz
web.

**El puerto interno nunca cambia.** Dentro de la red Docker, Odoo siempre le habla a `mailpit:1025`;
lo que se mueve es sólo el lado del host.

### El servidor de correo en Odoo

> **Nuevo en la 3.3.** Además del toggle de compose y `odoo.conf`, `on`/`off`/`status` ahora leen y
> escriben un registro `ir.mail_server` en tu base, llamado **`Mailpit (rkd)`**, con
> `smtp_host = mailpit` y `sequence = 1`. Antes de esto, activar Mailpit configuraba el transporte
> pero dejaba a Odoo apuntando al servidor de correo que tuviera la base.

`off` sólo archiva el registro (`active = false`) — nunca borra, así que un servidor de correo tuyo
no corre riesgo. El registro se identifica por nombre más `smtp_host`: si lo renombrás a mano, `off`
no lo va a encontrar (y te lo dice) y `on` va a crear uno nuevo.

**Los proyectos con varias bases necesitan `--db`:**

~~~
rkd mail on --db mi_base
rkd mail status --db mi_base
rkd mail off --db mi_base
~~~

Con exactamente una base en el proyecto se elige sola. Con dos o más y sin `--db`, el comando no lee
ni escribe el registro, y te lo informa.

Para esta parte el contenedor `db` tiene que estar arriba. Si no lo está, el toggle de compose y
`odoo.conf` se hace igual y el paso del servidor de correo se informa como no realizado — corré
`rkd up -d` y repetí el mismo comando.

> **Límite conocido.** `sequence = 1` no garantiza que gane Mailpit. Odoo filtra los servidores de
> correo por `from_filter` *antes* de ordenar por `sequence`, así que otro servidor activo cuyo
> `from_filter` matchee al remitente puede ganarle igual. `rkd mail status` avisa cuando hay otros
> servidores activos, pero no lee ni escribe `from_filter`.

---

## 🌐 Reverse Proxy Traefik (`rkd traefik`)

Traefik permite exponer tu instancia local de Odoo con un dominio personalizado, tanto para desarrollo local (HTTP) como para entornos de producción (HTTPS con Let's Encrypt).

* Activar Traefik para este proyecto (asistente interactivo — solicita dominio y modo):

~~~
rkd traefik on
~~~

* Activar con opciones específicas:

~~~
rkd traefik on --domain miproyecto.local --mode local
rkd traefik on --domain miproyecto.com --mode production --email ops@example.com
~~~

> **`--email` se agregó en la 3.11.** Con `--domain`, `--mode`, `--traefik-dir` y `--email` el
> asistente corre desatendido, que es lo que necesita un script o un job de CI.

* Desactivar Traefik para este proyecto (restaura el acceso directo por puerto):

~~~
rkd traefik off
~~~

* Ver el estado de la integración con Traefik:

~~~
rkd traefik status
~~~

* Ver la guía paso a paso para configurar dominios locales (`/etc/hosts` y WSL2):

~~~
rkd traefik guide
~~~

> Modos de Traefik:
> - **local** — Solo HTTP, dominio personalizado vía `/etc/hosts`.
> - **production** — HTTPS con certificado Let's Encrypt automático.

> **Los proyectos configurados antes de la 3.16.1 hay que volver a habilitarlos.** Traefik infiere a
> qué servicio apunta un router sólo cuando el contenedor declara exactamente uno — y el de Rocketdoo
> declara dos, Odoo en el 8069 y longpolling en el 8072. Tres de los routers que escribe Rocketdoo no
> decían cuál, así que Traefik los descartaba: **`--mode local` escribía todos los archivos, levantaba el
> proxy, informaba éxito y servía 404 para todo**, y en `production` el HTTP pelado devolvía 404 en
> vez de redirigir. Los renders ahora nombran el servicio explícitamente. Como habilitar se niega a
> correr sobre un override que ya existe, un proyecto afectado se arregla apagándolo y volviéndolo a
> encender:
>
> ~~~
> rkd traefik off
> rkd traefik on --domain miproyecto.local --mode local
> ~~~
>
> Una instancia desplegada no necesita nada: su compose se regenera en cada `rkd instance deploy`.

> **Arreglado en la 3.21: `/websocket` ya no responde 502 sin workers.** Habilitar Traefik ahora lee
> `workers` de `config/odoo.conf`. Sin workers —el scaffold deja `; workers = 4` comentado— no
> escribe el router de longpolling, así que `/websocket` y `/longpolling` caen en el 8069, que es
> donde los sirve un Odoo en modo threaded. Discuss y el chatter vuelven a funcionar por el dominio.
> Te lo avisa cuando lo hace:
>
> ~~~
> No workers in config/odoo.conf: /websocket and /longpolling go to 8069.
> After enabling workers, run rkd traefik off and on again.
> ~~~
>
> El override se escribe una sola vez, así que **cambiar `workers` después significa `rkd traefik
> off` y `on` de nuevo**, en cualquiera de las dos direcciones. Lo mismo para un proyecto cuyo
> directorio tenga un punto en el nombre, que antes hacía que Traefik descartara el router entero.

> **`off` sólo borra el override.** Tu `docker-compose.yaml` no se toca nunca, así que reconfigurar es
> `rkd traefik off` y después `on` de nuevo. Cuando existe `.rkd/instance.yaml`, `rkd traefik status`
> además apunta a [`rkd instance traefik`](#instalar-traefik-en-el-vps), que es la contraparte remota
> de este comando.

Este comando configura el proxy **en tu máquina**. Para instalar Traefik en el servidor al que
despliega un entorno, ver [Instalar Traefik en el VPS](#instalar-traefik-en-el-vps).

---

## 🚀 Despliegue de Instancias en VPS (`rkd instance`)

El comando `instance` despliega una instancia completa de Odoo en un VPS. Soporta dos tipos de despliegue:

- **docker** — transfiere el Dockerfile + compose y construye en el VPS.
- **native** — instala Odoo mediante los paquetes apt oficiales en el servidor.

> **Desde la 3.13, la elección es sobre el empaquetado, no sobre lo que obtenés.** Los dos caminos
> instalan los repositorios de gitman en el mismo lugar y arman el mismo `addons_path` canónico:
> `enterprise, extra-addons, directorios anidados, gitman`. Hasta la 3.13 el camino nativo ponía
> Enterprise último e ignoraba los directorios anidados.

* Configurar los entornos stage/producción de forma interactiva (guarda en `.rkd/instance.yaml`):

~~~
rkd instance init
~~~

> **El asistente agrega, ya no reemplaza (3.11).** Cada entorno se ofrece por separado —
> `Reconfigure stage?`, `Configure a prod environment?`— y lo que no tocás queda exactamente como
> estaba. Reconfigurar `stage` antes borraba `prod`. El tipo de despliegue se pregunta una sola vez y
> aplica a los entornos nuevos; uno existente conserva el suyo. Al final, un resumen informa cada
> entorno como `added`, `kept`, `updated` o `removed`.

* Empezar de cero, descartando lo que no vuelvas a configurar:

~~~
rkd instance init --force
~~~

### Qué pregunta el asistente

Por entorno: tipo de despliegue, host del VPS, puerto y usuario SSH, autenticación (una clave SSH
elegida de `~/.ssh/`, o el nombre de una variable de entorno con la contraseña), versión de Odoo y —en
Docker— tag de la imagen, dominio, mail para Let's Encrypt, versión de PostgreSQL, usuario y nombre de
la base. Después la master password, la **base de origen** (ver abajo), si usa Enterprise y cómo debe
llegar al servidor, si usa gitman, el perfil de recursos de PostgreSQL (`small` para un VPS de menos
de 2 GB de RAM, `medium` para 4–8 GB, `large` para 16+), **los parámetros de rendimiento de Odoo**
(ver abajo) y la ruta remota.

> **Enterprise llega al servidor de dos formas (3.11).** `rsync` transfiere tu directorio
> `enterprise/` local; `clone` trae `odoo/enterprise` en el VPS con el **agente SSH reenviado**, así
> no queda ninguna credencial en el servidor. Antes de la 3.11, elegir Enterprise declaraba el
> directorio en el Dockerfile, en el compose y en los dos `addons_path` — y no lo ponía en ningún
> lado, así que Odoo arrancaba sin los add-ons.

> **Rocketdoo se niega a escribir acá si esto no es un proyecto Rocketdoo** (sin un `Dockerfile` y un
> `docker-compose.yaml` juntos), porque el asistente guarda credenciales bajo `.rkd/`.

### Sembrar un entorno con una base local

> **Nuevo en la 3.14.** Por defecto un entorno desplegado arranca con una base nueva. El asistente
> además ofrece `Restore local database '<nombre>' (with its filestore)` por cada base que encuentra,
> y entonces el deploy la vuelca, la transfiere, la restaura en el servidor y la neutraliza.

Pasa **una sola vez por entorno**: el deploy escribe una marca `rkd.seeded_from` dentro de la base
restaurada y un redeploy nunca vuelve a restaurar. Para sembrar una segunda vez hay que dropear la
base en el VPS a mano — deliberadamente, porque la alternativa es un flag que pisa la producción de un
cliente con un dump de desarrollo. Una base que el destino ya sirve y que Rocketdoo no sembró nunca se
pisa: el deploy se niega y lo dice.

La neutralización difiere según el destino. Los dos regeneran el UUID de la base, desactivan el
servidor de correo de Mailpit —que apunta a un host que en el VPS no existe, así que dejarlo haría
fallar todo el correo saliente en silencio—, borran `web.base.url.freeze` y, **desde la 3.18, borran
los assets web compilados**, que Odoo regenera en el primer request. Cuando el entorno tiene un
`domain` configurado, `web.base.url` se reapunta ahí; sin dominio, conserva lo que tenía el origen.

**Sólo staging** apaga además las acciones programadas, los servidores de correo, fetchmail y los
proveedores de pago, y borra el código de suscripción de Enterprise — hacerle eso a producción
apagaría los crons de la instancia que estás lanzando, y regalaría su suscripción.

> **Hacia staging, Odoo también neutraliza la base (3.20).** Desde Odoo 16 el deploy corre además el
> `odoo neutralize` del propio Odoo, después de los statements de Rocketdoo: el `neutralize.sql` de
> cada módulo instalado, más la marca que hace que Odoo muestre la base como neutralizada. Hacia
> producción no corre. Odoo 15 no tiene ese comando, y una serie que Rocketdoo no pueda leer se trata
> igual — el deploy lo avisa y se aplica sólo la lista de Rocketdoo. **Si ese paso falla, la base se
> dropea y el restore falla**, así que una siembra o una importación hacia staging que antes
> terminaba en verde ahora puede frenar; revisá que `odoo_version` en `.rkd/instance.yaml` esté
> bien.

La contraseña del admin de una base sembrada no se reemplaza —sus usuarios conservan las suyas— y el
panel final lo dice, en vez de prometer una contraseña nueva.

### Afinar Odoo por entorno

> **Nuevo en la 3.15.** El bloque de rendimiento del `odoo.conf` que se despliega —workers, hilos de
> cron, límites de memoria y de tiempo— se configura por entorno, en vez de quedar fijado por el
> nombre del entorno.

El asistente hace una sola pregunta, que viene en no por defecto:

~~~
Performance: 2 workers, 1024 MiB soft limit, 120s request limit.
Tune Odoo's performance settings for this server? [y/n] (n)
~~~

Decir que sí recorre los siete valores con los efectivos como default, así que contestar de corrido
no cambia nada. Quedan guardados bajo `resources`, en la entrada de ese entorno en
`.rkd/instance.yaml`:

~~~
environments:
  prod:
    resources:
      workers: 4
      max_cron_threads: 2
      limit_memory_soft: 2147483648    # bytes, por worker
      limit_memory_hard: 2684354560    # bytes, por worker
      limit_time_cpu: 600              # segundos
      limit_time_real: 1200            # segundos
      limit_request: 8192
~~~

**Todos los campos son opcionales, y uno ausente conserva el default que implica el nombre del
entorno**, que es lo que Rocketdoo emitía antes de que esto existiera — así que un `instance.yaml`
sin bloque `resources` se despliega exactamente igual que siempre.

| | `stage` | `prod` |
|---|---|---|
| `workers` | 1 | 2 |
| `max_cron_threads` | 1 | 1 |
| `limit_memory_soft` | 768 MiB | 1 GiB |
| `limit_memory_hard` | 1 GiB | 1.5 GiB |
| `limit_time_cpu` | 60 s | 60 s |
| `limit_time_real` | 120 s | 120 s |
| `limit_request` | 8192 | 8192 |

El caso para el que existe: un proyecto cuyo `odoo.conf` sube `limit_time_cpu` y `limit_time_real` a
600/1200 para importaciones grandes y reportes pesados. Desplegarlo escribía 60/120 encima de esos
valores, cortando las dos operaciones a la mitad — y editar el archivo en el servidor no era
solución, porque el deploy siguiente lo reescribe, en los dos caminos y sin ninguna guarda, así que
un ajuste a mano se pierde en silencio.

Hay dos errores que se rechazan en vez de desplegarse: un número negativo, y un `limit_memory_hard`
por debajo de `limit_memory_soft` — Odoo mata el worker en lugar de reciclarlo.

> **Los límites de memoria son por worker, no por servidor.** El chequeo `memory` del pre-flight suma
> `workers + max_cron_threads + 2` procesos al límite blando, más la parte de PostgreSQL, y desde la
> 3.15 usa **los valores efectivos de ese entorno** en vez de las constantes de Rocketdoo — así que un
> `resources` que no entra en el VPS bloquea el deploy antes de escribir nada, y lo nombra con esos
> números. Su sugerencia ahora apunta a `workers` y `limit_memory_soft`, que es la perilla que existe.

> **No está en la GUI.** La pantalla Instancias no tiene campos de rendimiento: se configuran con
> `rkd instance init` o editando `.rkd/instance.yaml`. Desde la 3.15, guardar un entorno desde la GUI
> conserva el bloque `resources` existente en vez de borrarlo.

> **El dimensionamiento no se lee del servidor, a propósito.** La RAM física no es la RAM disponible
> —un VPS puede tener PostgreSQL y otra cosa al lado—, así que Rocketdoo no adivina un número por vos;
> chequea el que elegiste contra lo que midió.

> **`resources` y el perfil de recursos de PostgreSQL son perillas distintas.**
> `small`/`medium`/`large` dimensiona **PostgreSQL** (shared buffers y conexiones); `resources` afina
> **Odoo**.

> **Un cambio de comportamiento para los deploys nativos (3.15).** El template de Docker fijaba
> `limit_request = 8192` mientras que el `odoo.conf` nativo no declaraba ninguno de los tres límites
> de tiempo y caía en los defaults de Odoo. Ahora los dos caminos escriben la misma respuesta, así
> que un entorno nativo existente pasa de `limit_request` 65536 a 8192 — el worker se recicla más
> seguido, que es la más conservadora de las dos. Los otros dos límites no se mueven.

### El pre-flight, y un dry run que no escribe nada

> **Desde la 3.11.** Los dos deployers arrancan por un pre-flight: una sola sesión SSH de sólo lectura
> que junta hechos del servidor y los clasifica en **bloqueantes** y **avisos**. Un bloqueante corta el
> deploy antes de escribir nada.

Los chequeos: `vps connection`, `docker`, `sudo`, `remote path`, `remote path syntax`, `disk space`, `memory`,
`ssh key file`, `ssh agent`, `ssh agent socket`, `gitman file`, `gitman repositories`,
`gitman dependency script`, `enterprise directory`, `enterprise repository`, `postgresql version`,
`database identifiers`, `native host`, `seed database`, `traefik` y `public url`. Sembrar agrega dos
bloqueantes propios —la base de origen tiene que seguir existiendo, y un dump de un PostgreSQL más
nuevo que el del servidor no restaura— y sube el piso de `disk space` en el doble de lo que se va a
sembrar.

El `--dry-run` antes imprimía "Deployment successful" sin tocar el VPS, y además escribía un archivo
de secretos en local. Ahora corre ese mismo pre-flight, conecta sólo para leer, **no escribe nada** y
sale con código distinto de cero cuando algo bloquea — así que esta cadena por fin significa lo que
parece:

~~~
rkd instance deploy --env prod --dry-run && rkd instance deploy --env prod
~~~

* Desplegar en el entorno staging:

~~~
rkd instance deploy --env stage
~~~

* Desplegar en producción (con confirmación):

~~~
rkd instance deploy --env prod
~~~

* Desplegar en producción omitiendo la confirmación:

~~~
rkd instance deploy --env prod --yes
~~~

* Correr el pre-flight sin desplegar (dry run):

~~~
rkd instance deploy --env prod --dry-run
~~~

> **Confirmaciones.** `Deploy <env> to <host>?` viene en no por defecto, `prod` agrega un aviso, y un
> entorno configurado para sembrarse pregunta otra vez — en `prod` hay que escribir `prod` literal.

* Ver el estado de todos los destinos de despliegue configurados:

~~~
rkd instance status
~~~

![rkd instance status](../img/term-instance-status.svg)

> **Dos avisos nuevos del pre-flight (3.26).** `admin password`, cuando la master password de `prod`
> es débil, y `config format`, cuando `.rkd/instance.yaml` tiene el formato viejo que Rocketdoo 4.0 no
> va a leer: reconfigurar un entorno con `rkd instance init` reescribe el archivo entero. Ninguno de
> los dos frena el deploy.

### Salud y logs de una instancia

> **Nuevo en la 3.26.** Saber si lo que desplegaste sigue andando, sin entrar por SSH.

~~~
rkd instance health --env prod
~~~

![rkd instance health](../img/term-instance-health.svg)

Es una sola sesión SSH que **sólo lee**. Revisa que Odoo y PostgreSQL estén corriendo, que la pantalla
de login conteste, que la base esté inicializada, el espacio libre en disco y, en Docker, que el
dominio responda. Lo que rompe el servicio sale con **1**; los avisos solos —poco disco, un dominio que
no contesta— salen con 0. Sirve tal cual en un cron o en un script.

Los logs, desde tu terminal:

~~~
rkd instance logs --env prod                     # las últimas 100 líneas de Odoo
rkd instance logs --env prod -n 500 -f           # 500 líneas y seguir; Ctrl-C para cortar
rkd instance logs --env prod --service db        # los de PostgreSQL
~~~

Y todos los entornos de un vistazo:

~~~
rkd instance status --remote
~~~

![rkd instance status --remote](../img/term-instance-status-remote.svg)

Suma a la configuración la salud de cada uno, el último deploy, el commit que se desplegó y si
coincide con tu `HEAD`. Sale con 1 si algún entorno tiene problemas o no responde. El último deploy y
el commit salen del historial **de tu máquina**: lo que desplegó otra persona no figura ahí.

### Respaldar y restaurar

> **Nuevo en la 3.26.** La base y el filestore de un entorno desplegado, guardados en su propio VPS.

~~~
rkd instance backup create --env prod
rkd instance backup list --env prod
rkd instance backup restore --env prod                              # el más nuevo
rkd instance backup restore --env prod --backup 20261230T220935Z    # uno en particular
~~~

![rkd instance backup list](../img/term-instance-backup-list.svg)

- **`create`** se toma con Odoo andando y conserva los 3 más nuevos; `--keep N` cambia cuántos. Los
  anteriores se borran recién cuando el nuevo terminó bien.
- **`restore`** reemplaza la base y el filestore **exactamente como estaban**: no neutraliza nada, ni
  siquiera en `stage`, y no borra el respaldo. Odoo se detiene durante el restore y vuelve a arrancar.
  En `prod` hay que escribir `prod`; `-y` saltea la confirmación.

Los respaldos y las restauraciones quedan en [`rkd deploy
history`](deployment.md#que-se-desplego).

> **Un respaldo en el mismo servidor no te salva de perder el servidor.** Sirve para volver atrás de
> una importación o de un error, no como copia de resguardo. Viven bajo
> `~/.rkd/instance_backups/` del usuario SSH: copiá afuera los que te importen.

### Importar una base a un entorno

> **Nuevo en la 3.18.** `rkd instance import-db` reemplaza la base y el filestore de un entorno
> desplegado, con los de otro entorno del mismo servidor o con un archivo que tengas.

~~~
rkd instance import-db --env stage --from-env prod    # copiar prod sobre stage
rkd instance import-db --env prod --file backup.zip   # restaurar un archivo sobre prod
rkd instance import-db --env stage --file dump.sql --dry-run
~~~

| Opción | Qué hace |
|---|---|
| `-e, --env [stage\|prod]` | **Requerida.** El entorno que *recibe* la base. |
| `--from-env [stage\|prod]` | Copiar desde otro entorno del mismo servidor. |
| `--file FILE` | Restaurar desde un zip de base de Odoo, un dump custom de `pg_dump` o un `.sql`. |
| `--backup` | *(3.26)* Respaldar antes la base que se va a reemplazar. No borra respaldos anteriores. |
| `--dry-run` | Correr el pre-flight y describir qué pasaría, sin cambiar nada. |
| `-y, --yes` | Saltear la confirmación. |

`--from-env` y `--file` son mutuamente excluyentes, y una de las dos es obligatoria. `--from-env`
tiene que nombrar un entorno distinto de `--env`.

**La fuente no se toca nunca.** Lo único que cambia es el destino: su base y su filestore se
reemplazan, y el Odoo de ahí se detiene para el restore y se vuelve a levantar después.

> **Los usuarios y las contraseñas pasan a ser los de la fuente.** Importar prod sobre stage
> significa entrar a stage con las credenciales de prod. La base anterior sólo queda guardada si
> pasaste `--backup`.

> **La confirmación es proporcional a lo que vas a pisar.** En `stage` la pregunta viene en no por
> defecto. En `prod` hay que escribir `prod` literal, bajo un aviso de que los datos de producción no
> se recuperan después.

Un archivo se reconoce por su contenido y no por su extensión, y un archivo comprimido con un solo
miembro inválido se rechaza entero en vez de desempaquetarse a medias.

El destino se neutraliza exactamente como uno sembrado, y con la misma regla — ver
[la lista en la sección de siembra](#sembrar-un-entorno-con-una-base-local). **Sólo una importación a
`stage`** apaga los crons, los servidores de correo, fetchmail y los proveedores de pago, y borra el
código de suscripción de Enterprise; una importación a `prod` deja todo eso andando.

> **Pasá `--backup` si la base del destino te importa (3.26).** La base del destino se dropea antes de
> restaurar la nueva. Con `--backup` se guarda primero y se imprime el id del respaldo, que sirve para
> volver atrás con `rkd instance backup restore --env stage --backup <id>`; si la importación falla,
> Rocketdoo te imprime ese comando armado. **Sin `--backup` no queda ninguna copia.** Si el restore
> falla a mitad, la base a medio restaurar se borra y el entorno queda sin base hasta que restaures el
> respaldo o importes algo que funcione.

> **Si importás hacia `stage` con una versión anterior a la 3.26, actualizá.** Un corte de la conexión
> SSH —o de PostgreSQL— en el momento justo podía dejar a Odoo levantado sobre la base recién
> restaurada **sin neutralizar**: stage con los datos de producción y sus acciones programadas y
> servidores de correo activos. Desde la 3.26 el restore, una vez empezado, no depende de la
> conexión, y Odoo no vuelve a arrancar sobre una base a medio preparar: si no la puede borrar, lo dice
> y deja a Odoo detenido.

> **Importá sólo archivos en los que confíes.** Con `--file`, el SQL que viene adentro se restaura
> con privilegios altos — como superusuario de PostgreSQL en el camino Docker, como `postgres` en el
> nativo. Un `pg_dump` legítimo puede contener legítimamente `COPY … TO PROGRAM` o `CREATE
> EXTENSION`, así que filtrarlo rompería los backups buenos y Rocketdoo no lo filtra; es el mismo
> modelo de confianza con el que Odoo restaura su propio zip. Lo que *sí* se valida son las rutas de
> adentro del zip y el nombre del archivo. Entonces: un backup que bajaste de tu propio servidor, no
> uno que te mandó alguien. `--from-env` no tiene este riesgo, porque el origen es una base que ya
> corre en tu propio servidor.

### Qué chequea el pre-flight de la importación

Igual que el deploy, la importación arranca por un pre-flight de sólo lectura — primero los chequeos
locales y, sólo si pasan, una sesión SSH. Todos bloquean; no hay avisos. **Cuatro corren sólo con
`--from-env`**, que conviene saberlo porque significa que el camino `--file` se chequea menos:

| Chequeo | Qué rechaza |
|---|---|
| `database identifiers` | Un `db_user` o `db_name` que PostgreSQL no aceptaría |
| `remote path syntax` | *(3.21)* Un `remote_path` que no sirve dentro de un comando remoto: tiene que ser absoluto, por debajo de `/`, y de letras, dígitos y `. _ - / @ + :` — sin espacios. El asistente y la GUI también lo rechazan, antes de escribir nada |
| `same host` | *(`--from-env`)* Los dos entornos están en servidores distintos — bajá un dump y usá `--file`. Compara el host y el puerto tal como están escritos en `instance.yaml`, así que la misma máquina escrita una vez como IP y otra como nombre cuenta como dos |
| `native pair` | *(`--from-env`)* Dos entornos `native` en un mismo host: comparten el servicio de Odoo, así que pararlo pararía los dos |
| `odoo version` | Una base de una serie de Odoo distinta de la que corre el destino. Con `--file` sólo puede saberlo si es un zip de Odoo, que trae un `manifest.json`: un `.sql` o un dump custom no dicen nada de su serie y el chequeo pasa sin comparar |
| `import file` | Un archivo que no es un zip de Odoo, un dump custom ni un `.sql` |
| `vps connection` | Un servidor que no responde |
| `destination` | Un entorno que no está desplegado — **este comando no levanta nada** |
| `source database` | *(`--from-env`)* Una base que no está en ese servidor |
| `postgresql version` | *(`--from-env`)* El entorno origen corre un PostgreSQL más nuevo que el del destino. Compara los dos servidores vivos, nunca el contenido de un dump |
| `disk space` | Menos de 5 GiB más el doble de lo que se va a importar |

> **Con `--file` no hay nada que chequee la versión de PostgreSQL.** Esa comparación existe sólo
> entre dos entornos. Un dump tomado de un PostgreSQL más nuevo que el que corre el destino va a
> fallar durante el restore — y para entonces la base vieja ya no está.

Hay dos cosas que se informan después sin bloquear: una importación que no trae filestore, que
significa adjuntos faltantes, y un restore que ignoró algunos statements — normalmente roles y ACLs,
pero conviene comparar contra el origen.

> **El archivo de secretos deja de describir al admin.** Después de una importación,
> `.rkd/secrets/instance_<env>_db.env` ya no se corresponde con los usuarios de la base que ese
> entorno sirve ahora — esos vinieron con el origen.

> **La marca que deja cambia lo que hace un deploy posterior.** Una importación escribe la misma
> marca `rkd.seeded_from` que escribe una siembra, así que un `rkd instance deploy` posterior de ese
> entorno ve la base como ya sembrada y la deja en paz. Importar protege lo que importaste de que un
> redeploy lo pise.

### Sembrar e importar son cosas distintas

Las dos ponen una base existente en un servidor, así que conviene ser explícito sobre cuál querés:

| | [`seed_database`](#sembrar-un-entorno-con-una-base-local) | `rkd instance import-db` |
|---|---|---|
| Cuándo corre | En `rkd instance deploy`, una vez por entorno | Cuando quieras, las veces que quieras |
| De dónde salen los datos | Una base de **tu máquina** | **Otro entorno** del mismo servidor, o un archivo |
| Qué le hace a una base existente | Se niega ante una que ya sirve un Odoo y no sembró ella | **La reemplaza** — ése es el punto |
| Neutralización | Sí, y difiere según el destino | La misma, y también difiere según el destino |

En resumen: sembrar es cómo un entorno *nuevo* arranca con datos reales; importar es cómo un entorno
que *ya existe* pasa a tener otros datos — refrescar staging desde producción es el caso típico.

### Instalar Traefik en el VPS

> **Nuevo en la 3.12.** El contenedor de Odoo sólo expone su puerto. Alguien tiene que contestar en el
> 80 y el 443 y conseguir el certificado, y ese alguien es Traefik.

~~~
rkd instance traefik --env prod
rkd instance traefik --env stage --traefik-dir /opt/traefik --email ops@example.com
~~~

Instala Traefik en el servidor de ese entorno —una vez por host— con la misma configuración que `rkd
traefik` renderiza en local, leyendo `host`, `user` y la dirección de Let's Encrypt de
`.rkd/instance.yaml`. Volver a correrlo es seguro: los archivos que retocaste y los certificados ya
emitidos se conservan, y una instalación propia tuya se respeta y se reporta, no se reemplaza. Sale
con error cuando los puertos 80/443 los tiene otra cosa, o cuando al final nada termina sirviendo ese
Odoo.

Los entornos nativos se rechazan: hoy no tienen un proxy inverso adelante.

**El deploy nunca lo corre por vos.** Los puertos 80 y 443 son del host, no de un proyecto, así que
instalar un proxy ahí es una decisión que tomás una vez, explícitamente.

> **El panel final ya no afirma una URL que no probó (3.12).** Después de desplegar, Rocketdoo sondea
> el dominio desde el VPS por HTTP y por HTTPS y distingue cuatro desenlaces: Odoo responde, Traefik
> responde pero no alcanza a Odoo, el certificado no se emitió, o no responde nada. Cuando no responde
> nada, nombra `rkd instance traefik --env <env>` como el arreglo. Un deploy nativo promete
> `http://<host>:8069` y dice sin vueltas que todavía no hay proxy inverso.

---

## 🖥️ Interfaz Gráfica (`rkd gui`)

Lanza la GUI web de Rocketdoo en tu navegador: todos tus entornos en una pantalla y, adentro de cada uno, contenedores, módulos, instancias, despliegues y su historial — sin escribir comandos.

* Iniciar la GUI en el puerto predeterminado (8070):

~~~
rkd gui
~~~

> **Desde la 3.4, leé la URL que imprime.** Cada ejecución genera un token de sesión y la GUI no
> carga sin él: `http://127.0.0.1:8070/?token=<token>`. Reiniciar `rkd gui` emite uno nuevo. Ver
> [Interfaz Gráfica (GUI)](gui.md#el-token-de-sesion).

> **Desde la 3.8, llegar sin el token ya no es un callejón sin salida.** `http://localhost:8070` a
> secas —que es a donde te manda el aviso de puertos de VSCode— ahora muestra una tarjeta con un campo
> para pegar el token, y la pestaña del navegador recuerda el último que funcionó.

> **Desde la 3.8, un puerto ocupado falla con honestidad.** `rkd gui` antes imprimía el panel completo
> con un token recién emitido y el error de bind debajo; copiar esa URL más nueva daba un 401, porque
> el único que conoce su token es el servidor que está escuchando. Ahora chequea el bind antes de
> imprimir nada, explica que la URL que sirve es la que imprimió la otra sesión, ofrece un puerto
> libre y sale con error.

* Iniciar la GUI en un puerto personalizado:

~~~
rkd gui --port 9090
~~~

* Iniciar la GUI y abrir el navegador automáticamente:

~~~
rkd gui --open
~~~

* Iniciar la GUI para un proyecto en un directorio específico:

~~~
rkd gui --cwd /ruta/al/proyecto
~~~

> La GUI está disponible en `http://localhost:8070` por defecto — **en la URL con el token que
> imprime**. Presioná `Ctrl+C` para detenerla.

>>> [Más información sobre la GUI](gui.md)
