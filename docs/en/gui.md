# Graphical User Interface (GUI)

**Rocketdoo** ships a web-based Graphical User Interface that lets you manage all your Odoo
development environments from a browser — no Docker commands required.

> **Redesigned in 3.24.** It stopped being a panel for a single project and became a board for all of
> them: a home screen with one card per environment, a wizard to create a new one, and each project
> in its own view with nine tabs. The sidebar and the idea of an "active project" are gone. 3.25
> added creating and removing targets on **Deploy**, and 3.26 added health, logs and backups on
> **Instances**.

## Starting the GUI

~~~
rkd gui
~~~

Rocketdoo prints the URL you have to open. **It carries a session token, and without it the GUI
shows you nothing but a notice asking for one:**

~~~
  Open this URL (it carries the session token):

  http://127.0.0.1:8070/?token=B0aITaQp0PaUQLodowmXCFGafXJtabZZQr-twSnxNIs
~~~

Press `Ctrl+C` in the terminal to stop the server.

### Options

| Option | Description | Default |
|--------|-------------|---------|
| `--port` | Port to run the GUI server on | `8070` |
| `--host` | Host address to bind | `127.0.0.1` |
| `--open` | Open the browser automatically on that exact URL | `false` |
| `--cwd` | The project that opens first | current dir |

**Examples:**

~~~
rkd gui --port 9090             # Custom port
rkd gui --open                  # Open the browser on the tokenised URL
rkd gui --cwd /path/to/project  # Open on that project
~~~

> **You do not have to stand inside a project.** Since 3.24 you can launch `rkd gui` from any folder
> and reach your environments from the home screen. Launched inside a project, it opens straight on
> it.

### The session token

Every `rkd gui` run generates a fresh token that lives only in the server's memory. The API
(`/api/*` and `/ws/*`) rejects any request that does not carry it: `401` over HTTP, and the socket
is closed for WebSockets. Three consequences worth knowing:

- **Browsing to `http://localhost:8070` on its own does not get you a working GUI.** The page itself
  loads, but every call for data is refused, so it shows *Session token required*. Use the printed
  URL, or `--open`. The notice is not a dead end: it carries a field to paste the token into and a
  **Use token** button, which is what you need when the VSCode port notification sends you to the
  bare address. The browser tab remembers the last token that worked, for as long as it is open.
- **Restarting `rkd gui` invalidates the previous token.** Old tabs stop working; open the new URL.
- The token travels as a query parameter, so it can end up in your browser history. The full threat
  model is in [SECURITY.md](https://github.com/HDM-soft/rocketdoo/blob/main/SECURITY.md).

---

## Home: all your projects

![Home, with one card per project](../img/gui-projects-en.png)

One card for each Rocketdoo project found in the **scanned folders**:

- **The state**: running, *partial* — some services up and some not —, stopped, or *Docker
  unavailable*, which is not the same as stopped.
- Odoo version, edition, PostgreSQL and port, plus the outcome of the last deploy if there was one.
- **Start / Stop**, **Open Odoo** while it runs, and **Open →** to go into the project.

Above them, a search by name or path and the *All*, *Running* and *Stopped* filters. **Scan folder…**
adds another location, and the cross on a folder you added takes it off the list — it deletes nothing
from disk. The browser remembers your folders.

> A project is a folder holding a `Dockerfile` and a `docker-compose.yaml` together.

### Creating a project

![The wizard, on the profile step](../img/gui-setup-en.png)

The **New project** card opens a four-step wizard:

| Step | What you choose |
|---|---|
| **Location** | The folder that will contain it, and the project name |
| **Profile** | One of the twelve [golden paths](command.md#golden-paths-rkd-profiles), from Odoo 15 to 20 in Community and Enterprise, or **Custom** to pick version, edition and PostgreSQL. The ones CI builds are marked *built by CI* |
| **Options** | The Odoo and debug ports — checked on the spot, with a **Suggest** button —, the master password, the restart policy and the SSH key |
| **Summary** | What will be created, and where, before creating it |

Custom only offers the PostgreSQL versions that Odoo version accepts. **If something fails halfway,
the wizard names the folder it left behind**: it never deletes anything on its own.

### Opening a shared environment

**Open shared ZIP** takes the absolute path of an [`rkd pack`](command.md#environment-sharing) ZIP,
extracts it into a new folder and shows what will happen before restoring: whether a port has to
move, and whether the copy gets renamed because its project name is already taken. You can skip
restoring the database, or rebuild the image.

---

## Inside a project

![A project, on the Summary tab](../img/gui-dashboard-en.png)

The header stays put above the nine tabs: name, state, version, port, and the **Start** or **Stop**,
**Restart**, **Rebuild** and **Open Odoo** actions. The output of each one shows live in a terminal
right there.

> **Rebuild** is `rkd build --rebuild`: it builds the image *and* recreates the containers from it.
> Starting, restarting and rebuilding sync the `addons_path` first, exactly like the CLI.

> **Closing a terminal does not cancel what is running (3.24).** You can switch tabs, go back home or
> close the browser: the build, the update or the deploy finishes anyway. There is no cancel button,
> on purpose — cutting a restore in half leaves an environment without a database.

### Summary

The services your `docker-compose.yaml` declares against the ones actually running, the last outcome
of every deploy target and environment, and the ways in: the Odoo URL, the debug port, the databases
and Mailpit.

### Containers

![Containers tab](../img/gui-containers-en.png)

Every service with its own start, stop, restart and live logs buttons. For the whole project:

- **Pull images** — `docker compose pull`.
- **Down** — stops and removes the containers. The data stays.
- **Down and delete volumes** — **deletes the local database and filestore, for good.** That is why
  it makes you type the project name.

### Modules

![Modules tab](../img/gui-modules-en.png)

- **Local Addons** — the installable modules under `addons/` (**Show all** adds the rest), including those in subdirectories such as
  `oca/web_responsive`, with its version, whether it is installable and **whether it is installed in
  the database** you pick in the **DB** selector. **Update** runs `odoo -u` on that module with a live
  log.
- **External Repos (Gitman)** — add, edit or remove repositories in `gitman.yaml`. Saving also
  syncs the `addons_path` and repairs a `Dockerfile` that does not install gitman; what is left after
  that is **Rebuild**. See [Third-party
  repos](command.md#third-party-repos-rkd-gitman).

> A module update and a rebuild never run at once: the second one tells you the first is in progress.

### Services

![Services tab](../img/gui-services-en.png)

- **Mailpit** — the switch, the ports actually published, and the button to open it. With two or more
  databases it asks which one gets the mail server, and it warns you when another active server may
  win over it.
- **Traefik** — the local reverse proxy: mode, domain, enable and disable. In local mode it also shows
  the line to add to the `hosts` file and, under WSL, the Windows one too.

### Instances

![Instances tab](../img/gui-instances-en.png)

One card per environment in `.rkd/instance.yaml`. **Add stage** and **Add prod** open the form that
creates it, and **Edit** changes only the fields you touch.

- **Deploy**, with the **Dry run** checkbox. On `prod`, or when the environment is going to be seeded
  from a local database, you type the environment name to confirm.
- **Seed database** — the local database a new environment starts with. See [Seeding an environment
  with a local database](command.md#seeding-an-environment-with-a-local-database).
- **Import database** — from the other environment on the same server, or from a file. See [Importing
  a database](command.md#importing-a-database-into-an-environment).
- **Install Traefik on the VPS**, on Docker environments.

> **New in 3.26.** **Health** checks the deployed environment without touching it, **Logs** shows
> the last 200 lines of Odoo or PostgreSQL (to follow them live, `rkd instance logs -f`), **Back up** saves the database and the filestore on the VPS, and the
> **Back up before importing** checkbox saves the database about to be replaced without deleting older backups. **Restoring a
> backup is terminal-only**, on purpose: see [Backing up and
> restoring](command.md#backing-up-and-restoring).

![Health of an instance, with live output](../img/gui-health-en.png)

> **Whatever you import brings its users along.** After importing prod over stage, you log into stage
> with prod's credentials.

> **An environment whose password lives in an environment variable needs you to export it before
> starting `rkd gui`.** Otherwise the operation is refused before anything launches.

> **The performance settings are not on this screen.** Workers and limits live under `resources` in
> `.rkd/instance.yaml`; saving from the GUI keeps them. See [Tuning Odoo per
> environment](command.md#tuning-odoo-per-environment).

The file field accepts a Windows path pasted from Explorer (`C:\Users\me\db.zip`) and translates it
to its WSL equivalent.

### Deploy

![Deploy tab](../img/gui-deploy-en.png)

One card per target in `.rkd/deploy.yaml`, to ship **modules** to an Odoo that already exists:

- **Deploy** sends every installable module, or the ones you tick in **Choose modules**.
- **Dry run** checks the target's configuration and that the SSH key exists, **without
  connecting** to the server. It does not look at the modules: that is **Validate Modules**.
- **Skip the pre-deploy backup** and **Skip validation** apply to that run only.
- **Validate Modules** checks the ones in `addons/` without deploying.

> **New in 3.25.** **Add target** adds a VPS without touching the ones you already have — `staging`
> next to `production`, for instance — and **Remove** drops one along with its saved password, if
> there is one. Neither touches the server, and the last remaining target cannot be removed. Odoo.sh
> and password authentication are configured with [`rkd deploy init`](deployment.md).

### History

![History tab](../img/gui-history-en.png)

The same thing as [`rkd deploy history`](deployment.md#what-has-been-deployed): module and instance
deploys, imports, backups and restores, with a filter by target. Failures are listed too.

### Share

![Share tab](../img/gui-pack-en.png)

`rkd pack` from the browser: the project with its database and filestore in one ZIP. With more than
one database it asks which.

### Settings

![Settings tab](../img/gui-settings-en.png)

The project's data and the **CI** card: it generates the GitHub Actions workflow, prepares the build
and lists the modules CI would install. See [Continuous
Integration](command.md#continuous-integration-rkd-ci).

---

## Help

![Help screen](../img/gui-help-en.png)

What each screen does next to its equivalent command, and a searchable reference of the commands
(all but `del`, `pause` and `gui`).
The reference is generated from the CLI you have installed, so it always matches your version.

## Language and theme

Two buttons on the top bar:

- **ES / EN** switches the whole interface. Without a saved choice it follows the browser's language.
  What the GUI merely reproduces is left alone on purpose: logs, addon and container names, and the
  command reference, which is in English just like `rkd --help`.
- **The sun/moon button** switches between the light and dark themes. Without a saved choice it
  follows your operating system. The screenshots on this page use the dark one.

---

## Notes

- The GUI drives your local Docker through the CLI — Docker has to be running for container actions
  to work.
- No internet access is needed to use the interface: everything runs locally.
- Changes made from the GUI are written to your project's files right away (`docker-compose.yaml`,
  `odoo.conf`, `gitman.yaml`, `Dockerfile`, `.rkd/`), so you can switch to the terminal and back
  whenever you want.
- The API only accepts browser requests coming from the GUI's own origin, and only operates on
  projects it found or created itself.
- **`rkd gui --host 0.0.0.0` is not the recommended setup.** Exposed that way, the token becomes the
  only real barrier and travels unencrypted over plain HTTP.
