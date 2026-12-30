# Interfaz Gráfica (GUI)

**Rocketdoo** incluye una Interfaz Gráfica web que te permite gestionar todos tus entornos de
desarrollo Odoo desde el navegador — sin escribir comandos Docker.

> **Rediseñada en la 3.24.** Dejó de ser el panel de un solo proyecto y pasó a ser un tablero de
> todos: una pantalla de inicio con una tarjeta por entorno, un asistente para crear uno nuevo, y
> cada proyecto en su propia vista con nueve pestañas. Desaparecieron la barra lateral y la idea de
> "proyecto activo". La 3.25 sumó agregar y eliminar destinos en **Despliegue**, y la 3.26 la salud,
> los logs y los respaldos en **Instancias**.

## Iniciar la GUI

~~~
rkd gui
~~~

Rocketdoo imprime la URL que tenés que abrir. **Lleva un token de sesión, y sin él la GUI no te
muestra más que un cartel pidiéndote uno:**

~~~
  Open this URL (it carries the session token):

  http://127.0.0.1:8070/?token=B0aITaQp0PaUQLodowmXCFGafXJtabZZQr-twSnxNIs
~~~

Presioná `Ctrl+C` en la terminal para detener el servidor.

### Opciones

| Opción | Descripción | Valor por defecto |
|--------|-------------|-------------------|
| `--port` | Puerto en el que corre el servidor de la GUI | `8070` |
| `--host` | Dirección de host a usar | `127.0.0.1` |
| `--open` | Abrir el navegador automáticamente en esa URL exacta | `false` |
| `--cwd` | El proyecto que se abre primero | directorio actual |

**Ejemplos:**

~~~
rkd gui --port 9090               # Puerto personalizado
rkd gui --open                    # Abre el navegador en la URL con el token
rkd gui --cwd /ruta/al/proyecto   # Abrir en ese proyecto
~~~

> **No hace falta estar parado en un proyecto.** Desde la 3.24 podés lanzar `rkd gui` en cualquier
> carpeta y llegar a tus entornos desde el inicio. Si la lanzás adentro de un proyecto, se abre
> directamente en él.

### El token de sesión

Cada `rkd gui` genera un token nuevo que vive solo en la memoria del servidor. La API (`/api/*` y
`/ws/*`) rechaza cualquier pedido que no lo lleve: `401` por HTTP, y en WebSocket cierra la
conexión. Tres consecuencias que conviene saber:

- **Entrar a `http://localhost:8070` a secas no te da una GUI funcionando.** La página en sí carga,
  pero se rechaza todo pedido de datos, así que muestra *Se requiere un token de sesión*. Usá la URL
  impresa, o `--open`. El aviso no es un callejón sin salida: trae un campo para pegar el token y un
  botón **Usar token**, que es lo que te hace falta cuando el aviso de puertos de VSCode te manda a la
  dirección pelada. La pestaña del navegador recuerda el último token que funcionó, mientras siga
  abierta.
- **Reiniciar `rkd gui` invalida el token anterior.** Las pestañas viejas dejan de funcionar: abrí
  la URL nueva.
- El token viaja como parámetro de la URL, así que puede quedar en el historial del navegador. El
  modelo de amenazas completo está en
  [SECURITY.md](https://github.com/HDM-soft/rocketdoo/blob/main/SECURITY.md).

---

## Inicio: todos tus proyectos

![Inicio, con una tarjeta por proyecto](../img/gui-projects-es.png)

Una tarjeta por cada proyecto Rocketdoo que hay en las **carpetas escaneadas**:

- **El estado**: en ejecución, *parcial* —algunos servicios sí y otros no—, detenido, o *Docker no
  disponible*, que no es lo mismo que detenido.
- Versión de Odoo, edición, PostgreSQL y puerto, y el resultado del último deploy si hubo uno.
- **Iniciar / Detener**, **Abrir Odoo** cuando está corriendo, y **Entrar →** para ir al proyecto.

Arriba, un buscador por nombre o ruta y los filtros *Todos*, *Corriendo* y *Detenidos*. **Escanear
carpeta…** suma otra ubicación, y las que agregaste se quitan con su cruz: eso las saca de la
lista, no borra nada del disco. El navegador recuerda tus carpetas.

> Un proyecto es una carpeta con un `Dockerfile` y un `docker-compose.yaml` juntos.

### Crear un proyecto

![El asistente, en el paso de perfiles](../img/gui-setup-es.png)

La tarjeta **Nuevo proyecto** abre un asistente de cuatro pasos:

| Paso | Qué elegís |
|---|---|
| **Ubicación** | La carpeta que lo va a contener y el nombre del proyecto |
| **Perfil** | Uno de los doce [golden paths](command.md#golden-paths-rkd-profiles), de Odoo 15 a 20 en Community y Enterprise, o **Personalizado** para elegir versión, edición y PostgreSQL. Los que construye CI llevan la marca *probado en CI* |
| **Opciones** | Los puertos de Odoo y de depuración —verificados en el momento, con un botón **Sugerir**—, la master password, la política de reinicio y la clave SSH |
| **Resumen** | Qué se va a crear, y dónde, antes de crearlo |

Personalizado sólo ofrece las versiones de PostgreSQL que esa versión de Odoo acepta. **Si algo falla
a mitad de camino, el asistente nombra la carpeta que quedó creada**: no borra nada por su cuenta.

### Abrir un entorno compartido

**Abrir ZIP compartido** toma la ruta absoluta de un ZIP de [`rkd
pack`](command.md#compartir-entornos), lo extrae en una carpeta nueva y muestra qué va a pasar antes
de restaurar: si hay que reasignar un puerto, y si la copia se renombra porque el nombre de proyecto
ya está en uso. Podés no restaurar la base o reconstruir la imagen.

---

## La vista de un proyecto

![Un proyecto, en la pestaña Resumen](../img/gui-dashboard-es.png)

La cabecera queda fija arriba de las nueve pestañas: nombre, estado, versión, puerto, y las acciones
**Iniciar** o **Detener**, **Reiniciar**, **Reconstruir** y **Abrir Odoo**. La salida de cada acción
aparece en vivo en una terminal, ahí mismo.

> **Reconstruir** es `rkd build --rebuild`: construye la imagen *y* recrea los contenedores con ella.
> Iniciar, reiniciar y reconstruir sincronizan primero el `addons_path`, igual que la CLI.

> **Cerrar una terminal no cancela lo que está corriendo (3.24).** Podés cambiar de pestaña, volver
> al inicio o cerrar el navegador: el build, la actualización o el despliegue terminan igual. No hay
> botón de cancelar, a propósito — cortar una restauración por la mitad deja un entorno sin base.

### Resumen

Los servicios que tu `docker-compose.yaml` declara contra los que están corriendo, el último
resultado de cada destino y entorno de despliegue, y los accesos: la URL de Odoo, el puerto de
depuración, las bases y Mailpit.

### Contenedores

![Pestaña Contenedores](../img/gui-containers-es.png)

Cada servicio con sus botones de iniciar, detener, reiniciar y logs en vivo. Para el proyecto entero:

- **Actualizar imágenes** — `docker compose pull`.
- **Bajar entorno** — detiene y elimina los contenedores. Los datos se conservan.
- **Bajar y borrar volúmenes** — **borra la base local y el filestore, sin vuelta atrás.** Por eso
  te hace escribir el nombre del proyecto.

### Módulos

![Pestaña Módulos](../img/gui-modules-es.png)

- **Addons locales** — los módulos instalables bajo `addons/` (**Mostrar todos** suma el resto), también los de subdirectorios como
  `oca/web_responsive`, con su versión, si es instalable y **si está instalado en la base** que
  elijas en el selector **BD**. **Actualizar** corre `odoo -u` sobre ese módulo con el log en vivo.
- **Repositorios externos (Gitman)** — agregá, editá o quitá repositorios de `gitman.yaml`. Guardar
  sincroniza además el `addons_path` y repara un `Dockerfile` que no instala gitman; después falta
  **Reconstruir**. Ver [Repos de terceros](command.md#repos-de-terceros-rkd-gitman).

> Una actualización de módulo y una reconstrucción no corren a la vez: la segunda te avisa que la
> primera está en curso.

### Servicios

![Pestaña Servicios](../img/gui-services-es.png)

- **Mailpit** — el interruptor, los puertos realmente publicados y el botón para abrirlo. Con dos o
  más bases te pide elegir en cuál escribir el servidor de correo, y te avisa si otro servidor activo
  puede ganarle.
- **Traefik** — el proxy inverso local: modo, dominio y habilitar o deshabilitar. En modo local
  muestra además qué línea agregar al archivo `hosts`, y bajo WSL también la de Windows.

### Instancias

![Pestaña Instancias](../img/gui-instances-es.png)

Una tarjeta por entorno de `.rkd/instance.yaml`. **Agregar stage** y **Agregar prod** abren el
formulario para crearlo, y **Editar** cambia sólo los campos que toques.

- **Desplegar**, con la casilla **Simulación (dry run)**. En `prod`, o si el entorno se va a sembrar
  con una base local, hay que escribir el nombre del entorno para confirmar.
- **Base de datos de origen** — con qué base local arranca un entorno nuevo. Ver [Sembrar un entorno
  con una base local](command.md#sembrar-un-entorno-con-una-base-local).
- **Importar base** — desde el otro entorno del mismo servidor o desde un archivo. Ver [Importar una
  base](command.md#importar-una-base-a-un-entorno).
- **Instalar Traefik en el VPS**, en los entornos Docker.

> **Nuevo en la 3.26.** **Salud** revisa el entorno desplegado sin tocarlo, **Logs** muestra las
> últimas 200 líneas de Odoo o de PostgreSQL (para seguirlas en vivo, `rkd instance logs -f`), **Respaldar** guarda la base y el filestore en el VPS, y la
> casilla **Respaldar antes de importar** guarda la base que se va a reemplazar sin borrar respaldos anteriores.
> **Restaurar un respaldo se hace sólo desde la terminal**, a propósito: ver [Respaldar y
> restaurar](command.md#respaldar-y-restaurar).

![Salud de una instancia, con la salida en vivo](../img/gui-health-es.png)

> **Lo que se importa trae sus usuarios.** Después de importar prod sobre stage, a stage se entra con
> las credenciales de prod.

> **Un entorno cuya contraseña vive en una variable de entorno necesita que la exportes antes de
> arrancar `rkd gui`.** Si no, la operación se rechaza antes de lanzar nada.

> **Los parámetros de rendimiento no están en esta pantalla.** Los workers y los límites viven bajo
> `resources` en `.rkd/instance.yaml`; guardar desde la GUI los conserva. Ver [Afinar Odoo por
> entorno](command.md#afinar-odoo-por-entorno).

El campo del archivo acepta una ruta de Windows pegada del Explorador (`C:\Users\yo\db.zip`) y la
traduce a su equivalente en WSL.

### Despliegue

![Pestaña Despliegue](../img/gui-deploy-es.png)

Una tarjeta por destino de `.rkd/deploy.yaml` para llevar **módulos** a un Odoo que ya existe:

- **Desplegar** manda todos los módulos instalables, o los que marques en **Elegir módulos**.
- **Simulación (dry run)** revisa la configuración del destino y que exista la clave SSH, **sin
  conectarse** al servidor. No mira los módulos: para eso está **Validar módulos**.
- **Omitir el backup previo** y **Omitir la validación** son por corrida.
- **Validar módulos** revisa los de `addons/` sin desplegar.

> **Nuevo en la 3.25.** **Agregar destino** suma un VPS sin tocar los que ya tenés —por ejemplo
> `staging` al lado de `production`— y **Eliminar** lo quita junto con su contraseña guardada, si la
> hay. Ninguno de los dos toca el servidor, y el único destino que queda no se puede eliminar. Odoo.sh
> y la autenticación por contraseña se configuran con [`rkd deploy init`](deployment.md).

### Historial

![Pestaña Historial](../img/gui-history-es.png)

Lo mismo que [`rkd deploy history`](deployment.md#que-se-desplego): despliegues de módulos y de
instancias, importaciones, respaldos y restauraciones, con filtro por destino. Los fallidos también
figuran.

### Compartir

![Pestaña Compartir](../img/gui-pack-es.png)

`rkd pack` desde el navegador: el proyecto con su base y su filestore en un ZIP. Con más de una base
te pide elegir cuál.

### Configuración

![Pestaña Configuración](../img/gui-settings-es.png)

Los datos del proyecto y la tarjeta de **CI**: genera el workflow de GitHub Actions, prepara el build
y lista los módulos que el CI instalaría. Ver [Integración
Continua](command.md#integracion-continua-rkd-ci).

---

## Ayuda

![Pantalla Ayuda](../img/gui-help-es.png)

Qué hace cada pantalla con su comando equivalente, y una referencia con buscador de los
comandos (salvo `del`, `pause` y `gui`). La referencia se genera desde la propia CLI que tenés instalada, así que siempre corresponde
a tu versión.

## Idioma y tema

Dos botones en la barra superior:

- **ES / EN** cambia toda la interfaz. Sin una elección guardada, arranca según el idioma del
  navegador. Lo que la GUI sólo reproduce queda intacto a propósito: los logs, los nombres de addons
  y contenedores, y la referencia de comandos, que está en inglés igual que `rkd --help`.
- **El botón de sol/luna** cambia entre el tema claro y el oscuro. Sin una elección guardada sigue al
  de tu sistema operativo. Las capturas de esta página usan el oscuro.

---

## Notas

- La GUI maneja tu Docker local a través de la CLI — Docker tiene que estar corriendo para que las
  acciones sobre contenedores funcionen.
- No hace falta acceso a internet para usar la interfaz: todo corre localmente.
- Los cambios hechos desde la GUI quedan escritos en los archivos de tu proyecto en el momento
  (`docker-compose.yaml`, `odoo.conf`, `gitman.yaml`, `Dockerfile`, `.rkd/`), así que podés alternar
  con la terminal cuando quieras.
- La API sólo acepta pedidos del navegador que vengan del propio origen de la GUI, y sólo opera sobre
  proyectos que ella misma encontró o creó.
- **`rkd gui --host 0.0.0.0` no es la configuración recomendada.** Expuesta así, el token pasa a ser
  la única barrera real y viaja sin cifrar por HTTP plano.
