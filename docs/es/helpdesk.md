# Mesa de Ayuda

El soporte de **Rocketdoo** funciona por correo. Escribí a
<a href="mailto:rkd-help@hdmsoft.com.ar">rkd-help@hdmsoft.com.ar</a> y el equipo toma tu
pedido desde ahí — sin usuario de portal y sin formulario de ticket.

> **El portal de autogestión ya no está.** Versiones anteriores de esta página apuntaban a una mesa
> de ayuda en `odoo.hdmsoft.com.ar`, junto con la tienda que vivía al lado. Esa dirección ya no sirve
> nada; el canal es la casilla de arriba. `rkd info` todavía imprime una dirección anterior en su pie
> — usá la de acá.

## Qué conviene poner en el mensaje

Un reporte que traiga esto es uno sobre el que se puede actuar sin pedirte nada más:

~~~
rkd --version            # la versión que estás usando
rkd info                 # versiones de Odoo y PostgreSQL, puertos, nombres de contenedor
~~~

Pegá la salida de los dos, contá qué comando corriste y qué pasó en vez de lo que esperabas, e
incluí el error tal cual lo imprimió la terminal — con las últimas veinte líneas suele alcanzar. Si
es algo de un despliegue, aclará si el entorno es `docker` o `native`.

> **Dejá tus secretos afuera.** `rkd info` enmascara la master password, pero sólo a partir del
> cuarto carácter — leé la salida antes de pegarla. `config/odoo.conf`, `odoo_pg_pass` y cualquier
> cosa bajo `.rkd/secrets/` directamente no van en un correo. Ningún reporte de bug los necesita.

---

## Colaborar con el proyecto

Rocketdoo es libre y se mantiene a la vista de todos. Si te ahorra tiempo y querés devolver algo,
podés invitarles un café a los desarrolladores:

<a href="https://cafecito.app/horacio1986" target="_blank"><img src="https://cdn.cafecito.app/imgs/buttons/button_6.svg" alt="Invitame un café en cafecito.app" /></a>

Es completamente opcional, y nada de Rocketdoo depende de eso.

---

Para lo que no es soporte —consultas comerciales, o la empresa en sí— está
<a href="https://hdmsoft.com.ar/contacto/" target="_blank">hdmsoft.com.ar/contacto</a>.
