# Despliegues

Esta nueva funcionalidad en **RKD** nos permite, durante o una vez finalizado y probado nuestros desarrollos de manera local; realizar
un despliegue del modulo en cuestion, hacia una ambiente Odoo, ya sea en Odoo SH como en un VPS o tambien en instancias del sistema
dockerizados.

Para realizar dicha accion nuestro framework ahora nos ofrece un conjunto de nuevos comandos para facilitar la configuracion de
nuestros targets de despliegue. Permitiendo que los modulos desarrollados puedan ser probados en un ambiente de desarrollo o 
de pruebas para nuestro equipo de funcionales o testers.

Ya no es suficiente con probar nuestros modulos en local y validar el funcionamiento correcto, sino que ahora podemos llevar
esta validacion a un punto mas aproximado a una instancia de produccion y a su vez permitir que el modulo ya quede de manera definitiva
en el sistema de nuestros clientes.

Dentro de este apartado en la documentacion, listaremos estos nuevos comandos y como usuarlos segun el caso...

-----------------------------------------------------------------------------------------------------------------

> **Dos comandos distintos, dos trabajos distintos.** `rkd deploy` —esta página— lleva **módulos** a
> un Odoo que ya existe, sea Odoo.sh o un servidor propio. [`rkd
> instance`](command.md#despliegue-de-instancias-en-vps-rkd-instance) hace la otra mitad: instala **la
> instancia Odoo entera** en un VPS, desde la imagen Docker o los paquetes nativos hasta la base de
> datos y el proxy inverso. Si en el servidor todavía no corre nada, lo que querés primero es `rkd
> instance`.

---

## Antes de comenzar:

> Es importante destacar que en nuestro ambiente de desarrollo, el directorio destinado para los modulos que desarrollemos es 
*addons/*
Por lo tanto siempre el programador Odoo, debera crear o clonar en este directorio el modulo con el que quiera trabajar, ya que el
framework por defecto buscara los modulos en dicho directorio.

---------------------------------------

## Comandos para los Despliegues:

Cinco de los ocho subcomandos existen también como alias de nivel raíz, que es lo que lista `rkd --help`:

| Subcomando | Alias | Qué hace |
|---|---|---|
| `rkd deploy init [-f/--force]` | `rkd deploy-init` | Agregar destinos a `.rkd/deploy.yaml` con el asistente |
| `rkd deploy remove -t NOMBRE [-y/--yes]` | — | Quitar un destino y su contraseña guardada |
| `rkd deploy config [-e/--edit]` | `rkd deploy-config` | Ver la configuración, o abrirla en tu editor |
| `rkd deploy targets` | — | Listar los destinos configurados con su estado |
| `rkd deploy list-modules [-p RUTA] [-a/--all]` | `rkd deploy-list` | Listar los módulos que hay bajo `addons/` |
| `rkd deploy validate [-p RUTA]` | `rkd deploy-validate` | Validar los módulos antes de mandarlos |
| `rkd deploy run -t NOMBRE [-m MOD]… [--dry-run] [--skip-backup] [--skip-validation] [-y/--yes]` | `rkd deploy-run` | Desplegar a un destino |
| `rkd deploy history [-n N] [-t NOMBRE]` | — | Ver qué se desplegó, lo más reciente primero |

Ojo que el alias de `list-modules` es `deploy-list`, no `deploy-list-modules`.

~~~
rkd deploy --help
~~~

* Comando de ayuda para *deploy*

![deploy-help](../img/rkd-deploy-help.png)

~~~
rkd deploy init
~~~

* Comando para dar comienzo a nuestra configuracion para realizar despliegues

### Varios destinos: staging y producción

> **Nuevo en la 3.25.** `rkd deploy init` **agrega** destinos, ya no ofrece sobrescribir el archivo.
> Volver a correrlo con `production` ya configurado te muestra lo que hay, propone `staging` y deja
> `production` como estaba.

~~~
rkd deploy init                          # agregar otro destino
rkd deploy run -t staging -m mi_modulo   # probar ahí
rkd deploy run -t production -m mi_modulo
rkd deploy remove -t staging             # quitarlo
~~~

- Si escribís un nombre que ya existe, pregunta `Reconfigure it?`, y por defecto es no.
- Los nombres aceptan letras, números, `-` y `_`.
- `rkd deploy init --force` empieza de cero: **descarta todos los destinos anteriores**.
- `remove` no toca el servidor ni el historial, y se niega a quitar el único destino que queda.
- El archivo se reescribe entero, así que los comentarios que hayas puesto a mano se pierden.

Lo mismo está en la pestaña [Despliegue](gui.md#despliegue) de la GUI, para destinos VPS con clave SSH.

~~~
rkd deploy list-modules
~~~

![rkd deploy list-modules](../img/term-deploy-list.svg)

* Comando para listar los modulos preparados para lanzar el despliegue

~~~
rkd deploy config
~~~

* Comando para verificar de manera completa nuestros targets definidos para despliegues

~~~
rkd deploy run
~~~

* Comando para ejecutar el despliegue

~~~
rkd deploy run --target
~~~

* Nos permite determinar el target configurado para el despliegue

~~~
rkd deploy run --target <test> --module <my_module>
~~~

* Este comando nos permite determinar de manera mas enfatica que modulo deseamos desplegar

~~~
rkd deploy validate
~~~

* Permite validar nuestros modulos antes de un despliegue

> **`rkd deploy run --dry-run` nunca contacta al destino.** Escanea `addons/`, lista los módulos y
> rechaza un `--module` que no existe, y después imprime `Dry-run completed successfully` sin hablar
> con el servidor. Tratalo como un lugar reservado y no como un ensayo — el que de verdad inspecciona
> tus módulos es `rkd deploy validate`. El dry run de
> [`rkd instance deploy`](command.md#el-pre-flight-y-un-dry-run-que-no-escribe-nada) es otra cosa por
> completo: corre el pre-flight entero contra el servidor e informa bloqueantes reales.

> **Con un destino por contraseña, el dry run igual te la pide y la guarda.** El deployer se
> construye antes de llegar a la rama del dry run, así que un destino configurado con autenticación
> por contraseña abre el `VPS Password:` y escribe `.rkd/secrets/vps_<destino>.env` (permisos 600):
> una simulación que deja una credencial en disco. Si eso te importa, usá autenticación por clave, o
> exportá la variable con la contraseña.

> **Arreglado en la 3.14.3, si desplegás desde la GUI.** Los botones **Desplegar** y **Validar
> módulos** fallaban en cada llamada — el primero por un método que no existía, tapado por un `except`
> ancho que informaba éxito igual, y el segundo mostrando una tarjeta vacía de *Validation errors*
> para todo proyecto. Los dos pasan ahora por el mismo punto de entrada que la CLI. En 3.14.2 y
> anteriores, desplegá desde la terminal.

> **`rkd deploy run` avisa con su código de salida (3.23).** Sale con **1** si el despliegue falla o si
> respondés que no a la confirmación, con **130** si lo cortás con `Ctrl-C` durante el despliegue, y con 0 sólo si terminó
> bien. Antes salía siempre con 0: si lo usás en un script, ahora un fallo lo va a frenar.

---------------------------------

### Qué hace un despliegue ahora, paso a paso

> **Reescrito en la 3.21.** Las validaciones, el backup y el rollback se leían del lugar equivocado
> del `deploy.yaml`: `rkd deploy init` las escribe en el nivel superior, y el deployer las buscaba
> adentro del target. **Las validaciones no corrían nunca** — y el rollback era peor que inútil: el
> backup copiaba los módulos desde tu fuente local, así que revertir volvía a subir el mismísimo
> código que acababa de fallar.

Una corrida pasa ahora por seis pasos, en este orden:

~~~
Validating configuration...
Validating modules...
Checking connectivity...
Creating backup...
Deploying modules...
Executing post-deploy actions...
~~~

Que falle cualquiera de los primeros tres corta el despliegue sin tocar el servidor; el backup es
el primer paso que escribe ahí, y lo único que escribe es la copia que está tomando. Que falle
mientras despliega dispara el rollback. Que fallen las acciones post-deploy se
informa como aviso — los módulos ya están puestos, así que el despliegue cuenta como `partial` y no
como fallido.

> **Las validaciones ahora corren de verdad, así que un despliegue que antes pasaba puede frenar.**
> Un XML roto o un manifiesto mal escrito se detecta antes de abrir SSH, donde antes viajaba al
> servidor. Si para una corrida necesitás el comportamiento anterior, `--skip-validation` las apaga —
> ahora es un interruptor real, no un no-op.

### El backup vive en el servidor

> **Cambió en la 3.21.** El `backup.path` del `deploy.yaml` describía un directorio de tu máquina;
> ahí ya no escribe nadie. Ahora nombra un directorio **en el VPS**, y una ruta relativa cuelga del
> home del usuario SSH, no de tu proyecto.

Antes de copiar nada, el deployer copia cada módulo que va a reemplazar a
`<backup.path>/<clave>/<timestamp>/`, donde `<clave>` es la ruta remota de addons con sus barras
convertidas en guiones bajos — `/mnt/extra-addons` queda como `mnt_extra-addons`. Conserva los
`keep_last` más nuevos (3 por defecto). Odoo.sh no tiene paso de backup: ahí el rollback revierte el commit que empujó este
deployer.

Hay tres errores de configuración que ahora se rechazan antes de conectarse: una ruta de addons que
no sea absoluta, un `backup.path` que empiece con `~`, y un `keep_last` que no sea un entero. Los dos
últimos sólo se chequean con el backup habilitado, así que `--skip-backup` también los saltea.

> **El rollback restaura lo que el backup tenga.** Si el despliegue falla, cada módulo de esa corrida
> se saca del destino y se vuelve a poner la copia guardada; Odoo se reinicia sólo si tu
> `post_deploy` lo pide. Con `--skip-backup` no hay nada que restaurar, y el despliegue lo dice en
> vez de simular que revirtió. Las copias viejas en tu `.rkd/deploy_backups/` local quedaron
> huérfanas y se pueden borrar.

> **Los `*.env` de los módulos ya no viajan (3.21).** El empaquetador excluía `.env` por nombre
> exacto, así que un `prod.env` adentro de un módulo llegaba al VPS o al repositorio de Odoo.sh.
> Ahora se excluye cualquier `*.env`; el `*.env.example` sigue viajando. Además, declarar
> `modules.exclude_patterns` en el `deploy.yaml` antes **reemplazaba** las exclusiones de fábrica
> (`.git`, `__pycache__`, `tests`…) — ahora las tuyas se suman a ellas.

### Qué se desplegó

> **Nuevo en la 3.22.** Cada despliegue real —de módulos, de instancias, de importaciones de base y, desde la 3.26, de respaldos y restauraciones,
> desde la CLI o desde la GUI— agrega una línea a `.rkd/history.jsonl`, y `rkd deploy history` la
> lee de vuelta.

~~~
rkd deploy history                 # los últimos 20, lo más reciente primero
rkd deploy history -n 0            # todos
rkd deploy history -t production   # un destino o entorno
~~~

![rkd deploy history](../img/term-deploy-history.svg)

Una simulación no registra nada, y responder *no* a la confirmación tampoco: eso vuelve antes de
que el despliegue arranque. Un despliegue que falló sí queda registrado, y también uno que
interrumpís con `Ctrl-C` una vez en marcha: justamente de eso se trata. Cada línea lleva el destino, el host, el resultado, cuándo
corrió y cuánto tardó, el commit de git, y para un despliegue de módulos los módulos que llevó.

`.rkd/deploy.log` corre la misma suerte: la sección `logging` del `deploy.yaml` existía desde antes
pero no la leía nadie, y ahora se escribe de verdad. Los dos archivos están gitignoreados, los dos
quedan afuera de `rkd pack`, y a los dos se les redactan las credenciales — por una heurística, así
que un secreto con una forma inusual podría colarse igual. Tratalos como archivos que conocen tus
hosts.

---

## Despliegue en Odoo SH

Para comenzar es necesario primero que nada el desarrollador, debe tener acceso como desarrollador en el ambiente Odoo SH y permisos con su repositorio
para poder ejecutar un despligue en una instancia en Odoo SH. Por esto es clave tambien, en el momento de haber creado el ambiente de desarrollo, elegir
la opcion de gestionar repositorios privados; ya que esto le listara sus llaves ssh conectados con su repositorio en Github.

En esta y en todas las ocaciones de despliegue usaremos el comando:

~~~
rkd deploy init
~~~

Este comando nos dara inicio a la configuracion de nuestro depspliegue, siguiendo paso a paso los parametros necesarios para poder luego correr el 
despliegue de nuestra aplicacion.

![deploy-init](../img/deploy-init.png)

Revisemos los pasos uno a uno: 

* Si ya tenemos destinos configurados los lista y los conserva: desde la 3.25 el asistente agrega, no sobrescribe. (Las capturas de esta sección son de una versión anterior, que ofrecía sobrescribir.)
* Luego nos indica si deseamos que autodetecte el o los modulos para desplegar. En el caso de tener mas de un modulo en el directorio *addons/*
es recomendable seleccionar "n" para "No" y luego pasar con el comando **--module <my_module>**
* Luego nos solicita el directorio donde se aloja el modulo, y por defecto nos indica *addons*, por ende escribimos **addons**.
* Determinamos que vamos a crear un target.
* Seleccionamos ahora en que ambiente realizaremos el despliegue y para este caso seleccionamos **Odoo SH**.

![deploy-target-set](../img/deploy-target-set.png)

> Este apartado de es gran importancia definir los parametros solicitados, ya que corresponden al target como tal.


### Proyecto

* En la configuracion de Odoo.Sh nos pide primero, el ID del proyecto, el mismo lo podemos obtener verificando el proyecto en el dashboard
ya sea en su URl como tambien el nombre de este. Generalmente en la URL se puede ver de la siguiente manera:
*odoo.sh/project/id-de-proyecto*
donde *id-de-proyecto* es nuestro ID.

* Acto seguido nos solicita la rama de despliegue y nos sugiere por default las opciones *development or staging* donde es importante conocer
el nombre de la rama crada en *Staging* (en este ejemplo es "test"), en el caso de definir un nombre de rama que no existe en los estados del
proyecto, Odoo SH creara la rama durante el despliegue en el estado **Development**, como es habitual.

* En el siguiente paso nos pregunta si nos conectaremos con el ambiente mediante API. En este caso si el desarrollador tiene un token creado
puede usar esta configuracion o bien determinar NO para usar simplemente nuestro permiso en el repositorio.

* El nombre remoto de Git es el que casi de manera inequivoca se usa **origin** por esta razon nos sugiere por defecto esta opcion (RECOMENDADA).

* Por ultimo en esta etapa, es necesario copiar y pegar o escribir la URL del repositorio donde desplegaremos nuestra aplicacion.

* Luego de crear y nombrar nuestro target, nos indica que ha sido agregado, y nos solicita si deseamos crear un nuevo target..

### Configuracion de Copias de Seguridad.

* El sistema nos ofrece la opcion de crear copias de nuestros despliegues.

### Validaciones de nuestro modulo.

* En este segmento, nos pide validar la estructura de nuestro modulo.
* Y por ultimo nos indica que nuestra configuracion de despliegue se creo correctamente.

![deploy-end-config](../img/deploy-end-config.png)

> Esto lo podemos ver tambien usando el comando **rkd deploy config**
el mismo nos listara todos los targets creados.

![deploy-view-config](../img/deploy-view-config.png)

## Ejecutando un despliegue en ODOO SH

~~~
rkd deploy run --help
~~~

![deploy-run-help](../img/deploy-run-help.png)

* Este comando nos muestra las opciones y banderas para lanzar el despliegue, recomendable determinar el target y el modulo cuando gestionemos mas de uno.

~~~
rkd deploy run --target "my target"
~~~


![deploy-first-run](../img/deploy-first-run.png)

![deploy-run-view](../img/deploy-run-view.png)

* Esta vista nos muestra todo el proceso de depliegue, donde podremos verificar los checks que **Rocketdoo** realiza, como por ejemplo, el acceso
al repositorio destino, si el modulo se copio de manera correcta y si se efectuaron los commits y push y al final nos deja un mensaje de despliegue
realizado satisfactoriamente.

![deploy-success-sh](../img/deploy-success-sh.png)

* Por ultimo podremos verificar en el panel administracion en la rama en cuestion de Odoo SH

![deploy-odoosh-done](../img/deploy-odoosh-done.png)

![deploy-view-done](../img/deploy-view-done.png)

------------------------

## Despliegue en VPS (Nativo)

En este despliegue realizaremos los primeros pasos de la misma forma que lo hacemos para el despliegue de Odoo SH, solo que al momento de elegir
que tipo de Despliegue elegiremos, debera ser **VPS (Native)**

Luego es importante contar con la suficiente informacion del servidor destino, tales como:

1. La IP publica del servidor.
2. Puerto de conexion SSH habilitado en el servidor.
3. La llave SSH de conexion que usaremos para acceder al servidor. En el caso de no usar llave ssh
    el sistema indica que al momento del despliegue solicitara la contraseña.
4. Definir la llave SSH por su nombre, o escribir la contraseña del servidor.
5. La ruta de instalacion de Odoo en el servidor.
6. La ruta para los modulos en desarrollo o de terceros.
7. El nombre del serivcio Odoo en el servidor para reinicios.

![deploy-vps](../img/deploy-vps.png)
