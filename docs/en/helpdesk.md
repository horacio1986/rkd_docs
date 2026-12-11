# Help Desk

Support for **Rocketdoo** runs by email. Write to
<a href="mailto:rkd-help@hdmsoft.com.ar">rkd-help@hdmsoft.com.ar</a> and the team will pick
your request up from there — no portal account, no ticket form.

> **The old self-service portal is gone.** Earlier versions of this page pointed at a help desk on
> `odoo.hdmsoft.com.ar`, together with the store that lived beside it. That address no longer serves
> anything; the mailbox above is the channel. `rkd info` still prints an older address in its footer
> — use the one above.

## What to put in the message

A report that carries these is one somebody can act on without a round trip:

~~~
rkd --version            # the version you are running
rkd info                 # Odoo and PostgreSQL versions, ports, container names
~~~

Paste the output of both, say which command you ran and what happened instead of what you expected,
and include the error exactly as the terminal printed it — the last twenty lines are usually enough.
If it involves a deployment, say whether the environment is `docker` or `native`.

> **Leave your secrets out.** `rkd info` masks the master password, but only past the first three
> characters — read the output before you paste it. `config/odoo.conf`, `odoo_pg_pass` and anything
> under `.rkd/secrets/` do not belong in an email at all. Nothing in a bug report needs them.

---

## Support the project

Rocketdoo is free and maintained in the open. If it saves you time and you want to give something
back, you can buy the developers a coffee:

<a href="https://cafecito.app/horacio1986" target="_blank"><img src="https://cdn.cafecito.app/imgs/buttons/button_6.svg" alt="Invitame un café en cafecito.app" /></a>

It is entirely optional, and nothing in Rocketdoo depends on it.

---

For anything that is not support — commercial questions, or the company itself — there is
<a href="https://hdmsoft.com.ar/contacto/" target="_blank">hdmsoft.com.ar/contacto</a>.
