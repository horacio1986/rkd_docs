# Rocketdoo Structure

This section provides a detailed overview of how Rocketdoo is organized, enabling you to better understand its internal workings and grasp the significance and usage of key folders and files.

![rocketdoo-img-structure](../img/rkd-structure.png)

As shown in the image, there is an extensive list of folders and files that comprise the complete Rocketdoo structure.  
However, we will focus on the folders and files most relevant to developers.

These folders and files should be familiar to any Odoo developer.

---

## /Addons

First, let's discuss the **addons** folder.

Once your development environment is set up, whether working in Visual Studio Code or directly from the terminal, this folder will be used to host the developments you create, as well as some individually required modules.

You can create a folder with your module name and add its contents, or use the **Docker** extension for VSCode. With the *Attach Shell* option, you can open a terminal and navigate to the directory containing the modules:  
`/usr/lib/python/dist-packages/odoo/extra-addons`.

From there, you can use Odoo's **scaffold** command to generate a new module.

![rocketdoo-img-attach](../img/rocketdoo-docs-attach.png)

![rocketdoo-img-shell](../img/rocketdoo-docs-shell.png)

![rocketdoo-img-into-shell](../img/rocketdoo-docs-into-shell.png)

![rocketdoo-img-shell2](../img/rocketdoo-docs-shell2.png)

> **Important:** The "addons" folder within the development container is mapped as a volume to the "extra-addons" folder.  
> This is why we must navigate to that folder within the container.  
> Remember that the original `addons` folder belongs to the Odoo core, which becomes more evident when debugging code from within the container.

To create a new module using the `scaffold` command, execute it as follows:

~~~
odoo scaffold <my_module> .

~~~

This will generate a module with the necessary files and structure to start developing in the current directory.

Once created, the new module will also appear in your working environment within the **addons** folder in VSCode.

> **Remember:** The `addons` folder in your working directory is called `extra-addons` inside the Odoo container.

---

## /Config/odoo.conf

The **odoo.conf** file, located in the **/config/** directory, is particularly important for experienced Odoo developers.

This file contains all system configuration at the server level.  
It manages the mapping of third-party and custom modules, master password configuration, log file paths, and more.

However, do not worry, as you typically will not need to modify this file manually, since it is automatically configured during framework startup.

---

## /.rkd

> **Since version 3.** Everything Rocketdoo needs to remember about *this* project, beyond the files
> Odoo and Docker read, lives in the hidden `.rkd/` directory.

| File | What it holds |
|---|---|
| `.rkd/instance.yaml` | The stage and prod environments `rkd instance` deploys to: host, user, domain, Odoo and PostgreSQL versions, Enterprise and Gitman settings, the PostgreSQL resource profile, Odoo's own [performance settings](command.md#tuning-odoo-per-environment) under `resources` (3.15), the remote path, and the source database when the environment is seeded. |
| `.rkd/deploy.yaml` | The targets `rkd deploy` pushes modules to (`vps` or `odoo-sh`). |
| `.rkd/traefik.yaml` | The local reverse proxy configuration written by `rkd traefik on`. |
| `.rkd/secrets/` | Generated credentials — **never share this directory.** |
| `.rkd/history.jsonl` | One line per deploy, instance deploy and database import (3.22), and per backup and restore (3.26) — read it with [`rkd deploy history`](deployment.md). |
| `.rkd/deploy.log` | The output of those runs. The `logging` section of `deploy.yaml` existed before, but nothing wrote this file until 3.22. |

Two files in the project root are worth naming on their own:

| File | What it is for |
|---|---|
| `requirements.txt` | The Python packages your own modules need (3.16). Optional, and installed wherever Rocketdoo builds Odoo — locally and on the VPS. See [Project dependencies](command.md#project-dependencies-requirementstxt). |
| `gitman.yaml` | The external Odoo repositories the project pulls in. See [Third-party repos](command.md#third-party-repos-rkd-gitman). |

`rkd scaffold` adds those paths to `.gitignore` — `.rkd/secrets/`, `.rkd/instance.yaml`,
`.rkd/deploy.yaml`, `.rkd/deploy_backups/`, `.rkd/deploy.log` and, since 3.22, `.rkd/history.jsonl`.
When a rule is missing, `rkd info` prints a **Secret rules missing** panel. It was called *Secrets at
risk* until 3.20, and renamed because of what it actually measures: it compares the lines of your
`.gitignore` against the rules Rocketdoo expects, so a rule you wrote differently — or one in a
parent `.gitignore` — showed up as a risk that was not there.

`.rkd/traefik.yaml` is *not* among those rules: it holds no credential, only the local proxy
settings.

`.rkd/history.jsonl` and `.rkd/deploy.log` know your hosts, your targets and your remote errors.
Their credentials are redacted before being written, but by a heuristic — a secret in an unusual
shape could still get through.

> **A pack is not sanitized to the point of being publishable.** `rkd pack` keeps the ignored
> paths above out of the ZIP, but `odoo_pg_pass` and `config/odoo.conf` travel on purpose — the
> shared environment does not start without them — and so does anything else under `.rkd/` that is
> not on that list, such as `.rkd/traefik.yaml`. Send the archive to a teammate; do not publish it.
> [What never enters the ZIP](command.md#what-never-enters-the-zip) has the exact list.

Two more directories belong to the same generated layout: `instance/` holds the Jinja templates the
VPS deploy renders, and `deploy/` the ones the module deploy uses. You do not normally edit either.

---

## Nested addons

> **Since 3.5.** Odoo reads a static `addons_path`, so a module sitting at
> `addons/oca/web_responsive` was invisible unless that subdirectory was listed explicitly.

`rkd up`, `rkd restart`, `rkd build --rebuild` and `rkd ci prepare` keep the path in step with what
is actually under `addons/`, and `rkd info` warns about a stale path without writing to it. Entries
that are not Rocketdoo's own — Odoo's default, `enterprise`, any path you added — are kept exactly as
they are, in order. The GUI's **Start**, **Restart** and **Rebuild** do the same — since 3.17: until
then the button the interface actually used went through a different path that did not sync.

> **Gitman's paths are the exception since 3.17.** Saving Gitman — from `rkd gitman init`, `rkd init`
> or the GUI — now syncs its block of the `addons_path` in both directions: it adds
> the repositories it clones and removes the ones that are no longer there. A path you added by hand
> directly under the Gitman root looks the same as a leftover and is removed with them. Paths deeper
> than that root are left alone. See
> [Third-party repos](command.md#third-party-repos-rkd-gitman).

> **If an earlier version broke your `addons_path`, 3.10.1 repairs it.** `config/odoo.conf` is an INI
> file, where a value may continue on indented lines. Before 3.10.1 Rocketdoo rewrote only the first
> line and left the continuations orphaned, and Odoo silently dropped the whole entry — on one real
> instance a single `rkd up` took `extra-addons` out of the path and with it five of the project's
> own addons. Reading and writing now go through a parser that understands the full option, so
> rewriting the file repairs what an older version mangled.

---

## Launch.json

Within the hidden *.vscode/* directory, you will find the ***launch.json*** file, which allows you to configure code debugging options within the development container.
This file provides two primary debugging types plus an additional configuration that combines both. These two main configurations allow you to choose between debugging Python backend code or the second option for debugging the POS (Point of Sale) for JavaScript developments.
The third option is a hybrid of both configurations simultaneously.
Additionally, we have some parameters that allow you to define what and how to restart your containers to quickly reflect the changes you are making. In these parameters, you can uncomment the lines:

//"-u",
//"your-module",
//"--dev=all",

and define the name of your module under development to update changes instantly.

![rocketdoo-img-shell2](../img/rkd-debug.png)
![rocketdoo-img-shell2](../img/rkd-debug2.png)

---

## Enterprise

As you may have noticed, when launching **ROCKETDOO**, you are asked whether you wish to work with the Community or Enterprise version of Odoo.

Great! If your answer is `"ce"` (Community Edition), no additional steps are needed.

However, if your answer is `"ee"` (Enterprise Edition), it is very important that **before** launching Rocketdoo with the command ***rocketdoo up -d*** or ***rkd up -d***, you have the **Enterprise** folder in your working directory, at the same level as the **addons** folder.

This way, the system will be able to correctly map the Enterprise modules and perform the necessary configuration in the environment to run this Odoo edition.