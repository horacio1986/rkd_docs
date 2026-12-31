# Command Line Interface

Here are the most common commands you can use in **RKD** **ROCKETDOO**.

> You can use either `rocketdoo` or the shorter alias `rkd` — both are equivalent.

> **TIP:** Combine any command with `--help` to see its flags and options.  
> Example: `rkd build --help`

---

## General

* Display Rocketdoo version:

~~~
rkd --version
~~~

![rkd --version](../img/term-version.svg)

* Display help and available commands:

~~~
rkd --help
~~~

![rkd --help](../img/term-help.svg)

* Show the help of one command, without the flag:

~~~
rkd help              # the same as rkd --help
rkd help instance     # the help of rkd instance
~~~

### Global options

| Option | What it does |
|---|---|
| `--version` | Prints the version and exits. |
| `-v, --verbose` | Extra output on four commands: `rkd scaffold` names every file it copies, `rkd deploy run` and `rkd instance deploy` print the Python traceback when they fail, and `rkd del` — which already lists each file — keeps listing them when you also pass `-q`. |
| `-c, --config PATH` | Accepted and stored, but nothing reads it yet — it has no effect today. |
| `--help` | Help for the command. |

> **A global option goes before the subcommand.** `rkd -v instance deploy --env prod` works;
> `rkd instance deploy -v` does not, because `-v` belongs to `rkd`, not to `instance deploy`.

---

## Project Setup

* Generate the directory and file structure:

~~~
rkd scaffold
rkd scaffold --force      # overwrite what is already there
~~~

> **`--template` exists and does nothing today.** `rkd scaffold -t basic|advanced|minimal` is
> accepted, but the three values copy the same files: the value never reaches the code that picks
> them.
> Without `--force`, anything that already exists is skipped with a notice rather than overwritten.

* Launch the initialization wizard:

~~~
rkd init
~~~

* Or create the environment straight from a supported profile, with no questions asked:

~~~
rkd init --profile odoo18-ce
~~~

* Display detailed information about the current project:

~~~
rkd info
~~~

![rkd info](../img/term-info.svg)

> Since 3.5, `rkd info` also warns when a module under `addons/` sits in a subdirectory that Odoo's
> `addons_path` does not cover. It only warns, never writes. What writes the path: `rkd up`,
> `rkd restart`, `rkd build --rebuild`, `rkd ci prepare`, the GUI's Up and the per-module update.

---

## Golden Paths (`rkd profiles`)

> **New in 3.2, extended in 3.7.** A *golden path* is a named, supported combination of Odoo
> version, edition and PostgreSQL version. Rocketdoo ships twelve of them — Odoo 15 to **20**,
> Community and Enterprise — and they are the source of truth for both the `rkd init` wizard and
> `rkd init --profile`.

* List the whole matrix:

~~~
rkd profiles list
~~~

![Golden paths matrix: twelve profiles, Odoo 15 to 20, Community and Enterprise, with their PostgreSQL version and support level](../img/term-profiles-list.svg)

* Show the details of a single profile:

~~~
rkd profiles show odoo19-ce
~~~

![rkd profiles show odoo19-ce](../img/term-profiles-show.svg)

* Create that environment end to end, without the wizard:

~~~
mkdir my-project && cd my-project
rkd scaffold
rkd init --profile odoo18-ce
rkd up -d
~~~

### Support levels

| Level | What it means |
|---|---|
| **golden** | CI renders **and builds** this combination on every release PR. These are the ones to choose. |
| **best effort** | Within Odoo's stated requirements and offered by the wizard, but not built by CI. Reports are welcome, but there is no guarantee. |

The golden combinations today are `odoo15-ce`, `odoo18-ce`, `odoo19-ee` and `odoo20-ce`: between
them they cover the three different base images the `odoo:` images use, both editions, and the
current release.

### Compatibility matrix

Per-image data was read from the published `odoo:` images; the PostgreSQL minimums come from Odoo's
own installation documentation.

| Odoo | Base | Python | pip | Minimum PostgreSQL | Recommended |
|---|---|---|---|---|---|
| 15.0 | debian-bullseye | 3.9 | 20.3.4 | 12 | 14 |
| 16.0 | debian-bullseye | 3.9 | 20.3.4 | 12 | 14 |
| 17.0 | ubuntu-jammy | 3.10 | 22.0.2 | 12 | 15 |
| 18.0 | ubuntu-noble | 3.12 | 24.0 | 12 | 16 |
| 19.0 | ubuntu-noble | 3.12 | 24.0 | **13** | 16 |
| 20.0 | ubuntu-noble | 3.12 | 24.0 | **16** | 17 |

Odoo 19 raised the PostgreSQL minimum from 12 to 13, and **Odoo 20 raised it again to 16** — the
biggest jump in the series. Rocketdoo validates the pairing when the profile is loaded: a
`db_version` below the minimum for that Odoo version is an error, not a warning, so the wizard can no
longer produce an environment that will not start.

> **Moving an existing project to Odoo 20.** Because the image shares its base with 18 and 19, the
> generated `Dockerfile` needs no change — but a project sitting on PostgreSQL 14 or 15 cannot simply
> switch versions. Migrate the database to 16 or newer first; the matrix now refuses the pairing
> instead of letting it through and failing at startup.

> **Odoo 19 and AI:** Odoo 19's AI features need the `pgvector` extension, which ships for
> PostgreSQL 15 and above. `rkd profiles show odoo19-*` warns you when the profile uses a lower version.

> **Enterprise:** any `*-ee` profile expects an `./enterprise` directory with the Odoo Enterprise
> add-ons (subscription required) next to `addons/` before you run `rkd up -d`.

---

## Container Management

* Deploy Odoo (start containers in detached mode):

~~~
rkd up -d
~~~

* Check the status of your containers and your last deployments:

~~~
rkd status
~~~

![rkd status](../img/term-status.svg)

> **`rkd status` grew two tables in 3.22.** Besides the raw `docker compose ps` it always printed, it
> now compares what is *declared* against what is *there*: a **Services** table with every service
> your `docker-compose.yaml` declares and whether it is running, and a **Deployments** table with the
> last recorded outcome for every target in `.rkd/deploy.yaml` and every environment in
> `.rkd/instance.yaml`. A target that was never deployed says so. Without Docker installed the
> command now says it on stderr and still prints the deployment table, instead of stopping at the
> first line.

* Stop all containers:

~~~
rkd stop
~~~

* Restart the containers:

~~~
rkd restart
~~~

* Remove containers:

~~~
rkd down
~~~

* Remove containers and their associated volumes:

~~~
rkd down -v
~~~

* Pause the containers without stopping them:

~~~
rkd pause
~~~

* Restart only some services, with a timeout:

~~~
rkd restart web
rkd restart --timeout 30 web db
~~~

* Pass anything else straight through to `docker compose`:

~~~
rkd up -d --scale web=2
rkd down --remove-orphans
~~~

> **Each of these also exists under `rkd docker`.** `rkd docker up`, `rkd docker down`,
> `rkd docker restart`, `rkd docker stop`, `rkd docker pause`, `rkd docker status` and
> `rkd docker logs` are the same commands under a group name — useful when you want it obvious that
> the call lands on `docker compose`. `rkd build` is top level only.

* Build the image, or build it and recreate the containers:

~~~
rkd build                 # docker build . — the running containers keep the previous image
rkd build --rebuild       # docker compose up -d --build — builds and recreates
rkd build --tag my-image  # name the image
~~~

> **`rkd build` forces BuildKit (3.16).** It runs with `DOCKER_BUILDKIT=1`, because the generated
> `Dockerfile` copies `requirements.txt` through a glob. The classic builder refuses a `COPY` whose
> only source is a glob that matches nothing, which is why the glob shares its line with
> `install_dependencies.sh` — a file that always exists — so both builders accept it either way. If
> you export `DOCKER_BUILDKIT=0` on purpose, `rkd build` ignores it; `docker compose build` and
> `rkd up -d --build` still honour it.

* Build and restart containers in one step:

~~~
rkd build --rebuild
~~~

* View container logs:

~~~
rkd logs
~~~

* Follow logs in real-time for a specific container:

~~~
rkd logs <container_name> -f
~~~

---

## Environment Sharing

* Package your entire environment to share with other developers:

~~~
rkd pack                   # full environment + database backup + filestore
rkd pack --no-db           # environment files only
rkd pack -o /tmp/my.zip    # choose the output path
rkd pack --db-name demo    # pick the database, when the project has several
rkd pack --yes             # no prompt: continue without a backup if the DB container is down
~~~

* Unpackage a shared `.zip` project into your directory:

~~~
rkd unpack                 # full setup: ports, SSH, database restore
rkd unpack --build         # rebuild the Docker image first (recommended on a first run)
rkd unpack --no-restore    # skip the database restore
rkd unpack --ssh-key NAME  # use this key from ~/.ssh/ instead of asking
rkd unpack --no-ssh        # the project has no private repositories
rkd unpack --yes           # accept the suggested fixes for port conflicts
~~~

### What never enters the ZIP

> **Since 3.9.2.** `rkd pack` used to hand the sender's own credentials to whoever received the file.

The archive leaves out `.ssh/`, `.rkd/secrets/`, `.rkd/instance.yaml`, `.rkd/deploy.yaml`,
`traefik/certs/acme.json` and every `*.env` (except `*.env.example`), and **no symbolic link enters
it** — a link pointing at a secrets file used to carry that file out of the project. Hard links are
caught by inode. It also drops `.rkd/deploy_backups`, which holds the sender's own backup history and
is of no use to anybody else. The closing panel names everything that was left out, which is exactly
the list the receiver has to rewrite on their side.

> **Two credentials do travel, on purpose.** `odoo_pg_pass` and `config/odoo.conf` are packed,
> because without them the shared environment does not start: Compose mounts the first as a Docker
> secret and the Dockerfile copies the second at build time. They are the local credentials of the
> environment being handed over, which is the point of the ZIP — so treat a Rocketdoo archive as
> something you send to a teammate, not something you publish.

Since 3.10 the verifier reads the first 64 KiB of each entry looking for PEM headers instead of
trusting filenames, and separates the two cases: a **red** warning when a file Rocketdoo declares
secret slipped in, and a calmer **amber** one when something merely reads like a private key — an
Enterprise project typically carries about five of those, from Odoo's own localizations.

The ZIP also no longer packs itself, nor the backups left by previous packs (3.8.1).

### A restored copy gets its own Compose identity

> **Since 3.9.** When the Compose project name in the archive is already used by another directory on
> your host, `rkd unpack` renames the copy instead of colliding with the original.

Two copies sharing one project name meant Compose treated the original's containers as belonging to
the copy — recreating and destroying them — and the restore ran `DROP DATABASE` against the
original's data. The rename is all-or-nothing and covers `name:`, `image:`, every `container_name`
(including the commented Mailpit one), volume definitions and references, and `db_host` in
`config/odoo.conf`.

Detection asks `docker compose ls` **and** looks at volume labels, because a project brought down
with `rkd down` (no `-v`) is absent from the first while its volumes are still on disk. If Docker
does not answer, nothing is renamed: Rocketdoo never guesses. The CLI asks — `Rename this copy to
<suggested>?` — `--yes` accepts, and the GUI accepts automatically.

The copy also takes its own ports when the original holds them, and the message distinguishes "this
port is in use" from "this port belongs to the other copy, which is switched off".

---

## Utilities

* Delete `.Identifier` files generated by WSL2 when copying files from Windows:

~~~
rkd del -i
~~~

* Preview which files would be deleted (dry run, no files removed):

~~~
rkd del -i --dry-run
~~~

* Bulk update module packages loaded as public repositories using Gitman:  
(This command must be executed inside the container.)

~~~
gitman update
~~~

### Commands that are not in `--help`

> **New in 3.10.** The epilogue of `rkd --help` ends with a line about a rocket still on the pad.
> It is a hint.

~~~
rkd launch
~~~

A rocket climbs a field of stars on the terminal's alternate screen — like `vim` or `less`, so your
scrollback is left alone — and the flight ends on one of six lines of the "Zen of Odoo" about
customizing with Studio. The six lines are in Spanish, whatever your locale. The animation is skipped
without a TTY, with `TERM` set to `dumb` or `unknown`, or on a terminal smaller than 25×13, but **the
message is printed anyway**, so `rkd launch | cat` still reads. It respects `NO_COLOR`.

**Since 3.19 the last line is a hint**, and it leads to a second hidden command:

~~~
rkd snoopy
~~~

Fourteen seconds of the Apollo 13 burn, drawn in braille, followed by why those fourteen seconds
matter — the burn that brought the crew home was timed by hand on a wristwatch. Like `launch`, the
animation is skipped without a TTY, with `TERM` set to `dumb` or `unknown`, or where the terminal
cannot print braille — and it needs more room: **40×17**, against `launch`'s 25×13. The text is
printed either way.

**Since 3.23 the chain goes on**, with two more:

~~~
rkd server-down     # an old sysadmin joke, and a truth about backups
rkd amazing-grace   # a tribute to Grace Hopper
~~~

Both behave like the earlier ones: the animation needs a terminal that can print braille, of
**60×22** and **60×24**, and the text — in Spanish — comes out either way.

---

## 📦 Project dependencies (`requirements.txt`)

> **New in 3.16.** A `requirements.txt` in the root of your project — next to `Dockerfile` and
> `docker-compose.yaml` — is installed wherever Rocketdoo builds Odoo. Before 3.16 the file was
> ignored entirely.

This is where the Python packages your own modules declare in `external_dependencies` belong:

~~~
# requirements.txt
authlib
python-ldap
~~~

Rocketdoo installs it in the three places it builds Odoo:

| Path | When it runs |
|---|---|
| Docker, locally | At image build time — `rkd build`, `rkd build --rebuild`, `rkd up -d --build` |
| Docker, on the VPS | On every `rkd instance deploy` of a `docker` environment |
| Native, on the VPS | On every `rkd instance deploy` of a `native` environment |

The file is optional. Without it the local build prints `no requirements.txt in the project,
skipping` and carries on; on the VPS paths the step is simply not generated, in silence.

> **A project created before 3.16 does not get this for free.** The local `Dockerfile` is rendered
> once, at `rkd init`, and Rocketdoo does not patch it for requirements. Either regenerate the
> `Dockerfile`, or add the two pieces by hand — `requirements.tx[t]` inside the existing
> `COPY ./install_dependencies.sh …` line, and the `RUN` block that installs it. The VPS paths need
> nothing: both are regenerated on every deploy, so redeploying is enough.

### When the build stops because Odoo no longer imports

The install is followed by a check, and the build fails if it does not pass:

~~~
ERROR: Odoo stopped importing after installing requirements.txt. A dependency upgraded a package
Odoo relies on; if the traceback above names OpenSSL/GEN_EMAIL, add 'pyopenssl' to requirements.txt
(#336).
~~~

A dependency of yours can upgrade a package Odoo itself relies on and leave Odoo unable to start —
the measured case is `authlib`, which pulls a newer `cryptography` and strands the `pyOpenSSL` that
apt installed. **The fix is to add `pyopenssl` to your `requirements.txt`.**

Without this check the build went green and the container did not come up, which is the same silent
failure one level down. Two things worth knowing about it: it names `pyopenssl` because that is the
case that was measured — any dependency that overwrites something Odoo needs fails the same way with
another name in the traceback — and it proves that *the interpreter can import Odoo*, not that your
modules import. A wrong `external_dependencies` still fails later, when the database loads.

> **A dependency that does not compile now stops a build that used to pass.** Until 3.15 the file
> was ignored, so a project whose dependency needs headers the image does not ship built fine and
> failed at runtime instead. That is why 3.16 is a minor and not a patch.

> **On a native VPS the install is permanent.** Rocketdoo removes the `EXTERNALLY-MANAGED` marker
> from the server's system Python and installs `python3-pip`, `python3-dev` and `build-essential`
> alongside it. Packages installed there are never uninstalled: dropping the `requirements.txt`
> removes the step, not what it already installed.

---

## 📚 Third-party repos (`rkd gitman`)

Gitman clones the external Odoo repositories your project depends on — OCA modules, a community
addon, a repository of your own — so they are not vendored into your git history. The clone happens
inside the image, under `/usr/lib/python3/dist-packages/odoo/external_addons`, not in a folder of
your project.

~~~
rkd gitman init           # create gitman.yaml and wire it into the project
rkd gitman init --force   # overwrite an existing gitman.yaml
~~~

The command writes `gitman.yaml` and adds the cloned paths to the `addons_path` in
`config/odoo.conf`. When you declare at least one repository it also makes sure the `Dockerfile`
actually runs `gitman install` at build time. Then rebuild:

~~~
rkd build --rebuild
~~~

The same file can be edited from the GUI, on the **Modules** screen — see
[External repos](gui.md#modules).

### What changed in 3.17

> **Saving Gitman now updates the `addons_path`, and prunes it.** Until 3.17 adding a repository
> from the GUI wrote `gitman.yaml` and nothing else: the repository was cloned at build time and
> Odoo never saw it, because nothing named it in the `addons_path`. Removing a repository left its
> path behind forever, because the old code only knew how to add.

Both directions now run whenever Gitman is saved — by `rkd init`, `rkd gitman init` or either GUI
action — and also on the `rkd ci prepare` run that creates the `odoo.conf`. **This is a behaviour change worth knowing about:** the first run after
upgrading removes the paths that no longer correspond to a repository, and it cannot tell one you
added by hand from a leftover, as long as it sits directly under the Gitman root. There is no flag
to keep it.

Four guards bound what the prune may touch: only *direct children* of the Gitman root are managed, so
a repository whose modules live deeper (`repo/addons/`) is yours to add and survives; an unreadable
`gitman.yaml` is told apart from one with no repositories, so a file caught half-written does not
erase the block; a `location` that is absolute, or that is `extra-addons` or an ancestor of it, is
skipped rather than obeyed; and a source whose `name` would escape the root is dropped.

> **`rkd up`, `rkd restart` and `rkd build --rebuild` do not touch the Gitman block.** They sync the
> block Rocketdoo manages under the addons root, which they do prune. Gitman's own paths are synced
> when Gitman is saved, not when the project starts.

> **Your `location` is no longer overwritten.** Saving from the GUI used to force
> `location: external_addons`, orphaning whatever was under the old root.

### A Dockerfile that does not run Gitman

A project created without third-party repositories used to have the two Gitman lines commented out
forever, so writing `gitman.yaml` later changed nothing — the image did not even copy it. Since 3.17
saving Gitman repairs the `Dockerfile` and tells you so:

~~~
✓ Dockerfile now runs gitman install
~~~

If the `Dockerfile` was edited by hand the repair does not recognise it, and rather than guess it
leaves the file alone and names the two lines you need:

~~~
⚠  Dockerfile does not run gitman; add these lines:
COPY ./gitman.yaml /usr/lib/python3/dist-packages/odoo/
RUN gitman install -r /usr/lib/python3/dist-packages/odoo/
~~~

> **The warning arrives when you save, not when you rebuild.** Nothing checks the `Dockerfile` at
> build time, so ignoring the notice gives you a green build that installs nothing.

> **A `gitman.yaml` with no repositories is fine (3.17).** It is exactly what the GUI leaves when you
> initialise the file or remove the last repository. The build skips the step and prints
> `no gitman sources in the project, skipping` instead of failing, which is what it used to do.
> A project whose `Dockerfile` was repaired rather than generated by 3.17 carries the plain two
> lines, without that guard; regenerate the `Dockerfile` if you want it.

---

## ⚙️ Continuous Integration (`rkd ci`)

> **New in 3.5.** `rkd ci` writes a GitHub Actions workflow **for your project** — not for
> Rocketdoo. It lints your addons and, optionally, installs them against a real Odoo.

![rkd ci --help](../img/term-ci-help.svg)

* Generate `.github/workflows/rkd-ci.yml`:

~~~
rkd ci init
~~~

On a terminal this **asks you when the install job should run**, defaulting to `pull_request`.
Answer up front, or skip the question entirely:

~~~
rkd ci init -y                              # take the default, no question
rkd ci init --install-trigger never         # lint only
~~~

![rkd ci init -y](../img/term-ci-init.svg)

| Option | Description |
|--------|-------------|
| `--install-trigger` | When the install job runs: `pull_request`, `push`, `manual`, `never`. Asked interactively if omitted; `pull_request` without a terminal |
| `--force` | Overwrite a workflow that differs from the current render |
| `-y, --yes` | Skip the install-trigger question and take the default |

It never overwrites a file that differs from what it would write, without `--force`, whether the
difference came from you editing it by hand or from a config change. What it tells you: `Created:`
for a new file, *already up to date* when it matches, a warning naming `--force` when it differs,
and `Overwritten:` when you pass it.

* Regenerate the files a clean clone does not carry:

~~~
rkd ci prepare
~~~

![rkd ci prepare](../img/term-ci-prepare.svg)

`config/odoo.conf` and `odoo_pg_pass` are gitignored — they hold credentials — so a fresh clone does
not have them. The build copies `config/odoo.conf` into the image (`COPY ./config/odoo.conf`) and
compose feeds `odoo_pg_pass` in as a secret at startup, so without this step a clean checkout gets
nowhere. It also syncs the `addons_path`. It never overwrites an `odoo.conf` that already exists,
which is what the output above is reporting.

Pass `--admin-passwd` to set the master password it writes; otherwise one is generated.

> **On the run that writes the `odoo.conf`, expect a line that looks worse than it is.** When
> `ci prepare` creates the file it also syncs the Gitman block of the `addons_path` — and since 3.17
> it does so whether or not the project uses Gitman, so a perfectly healthy clone prints
> `Could not sync gitman paths (skipped): …/gitman.yaml is missing or unreadable`. Nothing is wrong:
> there was no Gitman file to sync. A later run that finds the `odoo.conf` already there skips the
> whole step and says nothing.

* List the installable modules Odoo can actually reach:

~~~
rkd ci modules
~~~

![rkd ci modules](../img/term-ci-modules.svg)

Prints them comma-separated on stdout, for `MODULES=$(rkd ci modules)` inside the workflow.

### What the generated workflow does

| Job | When it runs | What it costs |
|-----|--------------|---------------|
| **Lint** | Every pull request, pushes to the default branch, and manually | Seconds |
| **Install** | Pull requests against the default branch, by default | Several minutes |

The workflow triggers on `pull_request`, on `push` **to the default branch only**, and on
`workflow_dispatch`. Pushing a feature branch with no pull request open runs nothing. The lint job
runs `ruff check` over `addons/` and then `rkd deploy validate -p addons`.

The install job is the expensive one, which is why it is limited by default. On **private** repos
the Free plan gives 2,000 Actions minutes a month shared across your whole account; **public** repos
do not consume that quota. Change the trigger with `--install-trigger` if that split does not suit
you.

> Those numbers are GitHub's, not Rocketdoo's, and GitHub changes them:
> [check the current Actions billing](https://docs.github.com/en/billing/managing-billing-for-github-actions/about-billing-for-github-actions).

**Manifest linting.** Ruff's default rules flag `B018` on every `__manifest__.py` — by Odoo's own
definition it is a bare dict literal — so the generated workflow passes
`--extend-per-file-ignores "**/__manifest__.py:B018"`. Without it the lint job is red on every Odoo
project.

> `rkd ci init` signs off with *"the lint job runs ruff with its default rules"*. The generated
> workflow does add the exception above — the message is the thing that is imprecise, not the
> workflow.

### What is outside the generated path

- **Enterprise, and private repos over SSH.** The workflow is still written, without the install job
  and with the reason as a comment: a runner has no access to your private sources.
- **Private Gitman sources.** `rkd ci init` warns if `gitman.yaml` has `git@`/`ssh://` sources, but
  it cannot tell a private HTTPS repo from a public one — that build fails on the runner with no
  warning up front.
- **Deploying to staging.** Deliberately left out for now: `rkd deploy` has no headless way to
  generate a `deploy.yaml`, so the generated workflow only lints and installs.

---

## 📧 Mail — Mailpit Email Testing (`rkd mail`)

Mailpit is a local SMTP server and web UI that captures all outgoing emails from Odoo instead of actually sending them. Ideal for testing email workflows without affecting real users.

* Enable Mailpit (start service + configure Odoo SMTP automatically):

~~~
rkd mail on
~~~

* Disable Mailpit and restore default SMTP settings:

~~~
rkd mail off
~~~

* Check the current Mailpit status:

~~~
rkd mail status
~~~

![rkd mail status](../img/term-mail-status.svg)

* Open the Mailpit web interface in the browser:

~~~
rkd mail open
~~~

### Mailpit picks a free host port

> **Since 3.9.1.** The host ports are no longer fixed at 1025 and 8025, so two Rocketdoo projects
> with Mailpit enabled no longer collide.

`rkd mail on` reads the ports declared in the compose file, keeps them when they are free, and takes
the next free one when they are not — counting ports declared by a sibling project that is currently
switched off, not only ports in use right now. It prints which ones it took and **writes them into
the compose file as it enables Mailpit**; `rkd mail off` only comments the block out and leaves those
numbers in place, so the project keeps the same ports next time and a browser bookmark keeps
working.

`rkd mail open` and `rkd mail status` read the real published port rather than assuming 8025, which
is why the status panel is the place to look for the web UI address.

**The internal port never changes.** Inside the Docker network Odoo always talks to `mailpit:1025`;
only the host side moves.

### The mail server record in Odoo

> **New in 3.3.** On top of the compose and `odoo.conf` toggle, `on`/`off`/`status` now read and
> write an `ir.mail_server` record in your database, named **`Mailpit (rkd)`**, with
> `smtp_host = mailpit` and `sequence = 1`. Before this, enabling Mailpit configured the transport
> but left Odoo still pointing at whatever mail server the database had.

`off` only archives the record (`active = false`) — it never deletes, so a mail server of your own
is never at risk. The record is matched by name plus `smtp_host`: if you rename it by hand, `off`
will not find it (and says so) and `on` will create a new one.

**Multi-database projects need `--db`:**

~~~
rkd mail on --db my_database
rkd mail status --db my_database
rkd mail off --db my_database
~~~

With exactly one database in the project it is picked automatically. With two or more and no
`--db`, the command neither reads nor writes the record, and tells you.

The `db` container has to be up for this part. If it is not, the compose and `odoo.conf` toggle
still happens and the mail server step is reported as not done — run `rkd up -d` and retry the same
command.

> **Known limit.** `sequence = 1` does not guarantee Mailpit wins. Odoo filters mail servers by
> `from_filter` *before* ordering by `sequence`, so another active server whose `from_filter`
> matches the sender can beat Mailpit anyway. `rkd mail status` warns when other active servers
> exist, but it does not read or write `from_filter`.

---

## 🌐 Traefik Reverse Proxy (`rkd traefik`)

Traefik allows you to expose your local Odoo instance using a custom domain, both for local development (HTTP) and production environments (HTTPS with Let's Encrypt).

* Enable Traefik for this project (interactive wizard — prompts for domain and mode):

~~~
rkd traefik on
~~~

* Enable with specific options:

~~~
rkd traefik on --domain myproject.local --mode local
rkd traefik on --domain myproject.com --mode production --email ops@example.com
~~~

> **`--email` was added in 3.11.** With `--domain`, `--mode`, `--traefik-dir` and `--email` the
> wizard runs unattended, which is what a script or a CI job needs.

* Disable Traefik for this project (restores direct port access):

~~~
rkd traefik off
~~~

* Show Traefik integration status:

~~~
rkd traefik status
~~~

* Show step-by-step guide to configure local domains (`/etc/hosts` and WSL2):

~~~
rkd traefik guide
~~~

> Traefik modes:
> - **local** — HTTP only, custom domain via `/etc/hosts`.
> - **production** — HTTPS with automatic Let's Encrypt certificate.

> **Projects set up before 3.16.1 need to be re-enabled.** Traefik only infers which service a
> router points at when the container declares exactly one — and Rocketdoo's declares two, Odoo on
> 8069 and longpolling on 8072. Three of the routers Rocketdoo writes did not say which, so Traefik
> discarded them: **`--mode local` wrote every file, started the proxy, reported success and served 404 for
> everything**, and in `production` plain HTTP returned 404 instead of redirecting. The renders now
> name the service explicitly. Since enabling refuses to run over an existing override, an affected
> project is fixed by turning it off and on again:
>
> ~~~
> rkd traefik off
> rkd traefik on --domain myproject.local --mode local
> ~~~
>
> A deployed instance needs nothing: its compose file is regenerated on every `rkd instance deploy`.

> **Fixed in 3.21: `/websocket` no longer answers 502 without workers.** Enabling Traefik now reads
> `workers` from `config/odoo.conf`. With no workers — the scaffold leaves `; workers = 4` commented
> — it does not write the longpolling router at all, so `/websocket` and `/longpolling` land on 8069,
> where a threaded Odoo serves them. Discuss and the chatter work through the domain again. It tells
> you when it does that:
>
> ~~~
> No workers in config/odoo.conf: /websocket and /longpolling go to 8069.
> After enabling workers, run rkd traefik off and on again.
> ~~~
>
> The override is written once, so **changing `workers` later means `rkd traefik off` and `on`
> again** — in either direction. Same for a project whose directory name contains a dot, which used
> to make Traefik discard the router entirely.

> **`off` only removes the override.** Your `docker-compose.yaml` is never touched, so reconfiguring
> means `rkd traefik off` and then `on` again. When `.rkd/instance.yaml` exists, `rkd traefik status`
> also points at [`rkd instance traefik`](#installing-traefik-on-the-vps), which is the remote
> counterpart of this command.

This command configures the proxy **on your machine**. To install Traefik on the server an
environment deploys to, see [Installing Traefik on the VPS](#installing-traefik-on-the-vps).

---

## 🚀 VPS Instance Deployment (`rkd instance`)

The `instance` command deploys a complete Odoo instance to a VPS. It supports two deployment types:

- **docker** — transfers Dockerfile + compose files and builds on the VPS.
- **native** — installs Odoo via official apt packages on the server.

> **Since 3.13, the choice is about packaging, not about what you get.** Both paths install the
> Gitman repositories in the same place and build the same canonical `addons_path` —
> `enterprise, extra-addons, nested directories, gitman`. Until 3.13 the native path put Enterprise
> last and ignored nested directories.

* Configure stage/production environments interactively (saves to `.rkd/instance.yaml`):

~~~
rkd instance init
~~~

> **The wizard adds, it no longer replaces (3.11).** Each environment is offered separately —
> `Reconfigure stage?`, `Configure a prod environment?` — and whatever you do not touch is kept
> exactly as it was. Reconfiguring `stage` used to delete `prod`. The deployment type is asked once
> and applies to new environments; an existing one keeps its own. A summary at the end reports each
> environment as `added`, `kept`, `updated` or `removed`.

* Start over, dropping whatever you do not configure again:

~~~
rkd instance init --force
~~~

### What the wizard asks

Per environment: deployment type, VPS host, SSH port and user, authentication (an SSH key chosen
from `~/.ssh/`, or the name of an environment variable holding a password), Odoo version, and — for
Docker — image tag, domain, Let's Encrypt email, PostgreSQL version, database user and name. Then the
master password, the **source database** (see below), whether to use Enterprise and how it should
reach the server, whether to use Gitman, the PostgreSQL resource profile (`small` for a VPS under
2 GB RAM, `medium` for 4–8 GB, `large` for 16+), **Odoo's own performance settings** (see below) and
the remote path.

> **Enterprise reaches the server two ways (3.11).** `rsync` transfers your local `enterprise/`
> directory; `clone` fetches `odoo/enterprise` on the VPS through a **forwarded SSH agent**, so no
> credential is left on the server. Before 3.11 choosing Enterprise declared the directory in the
> Dockerfile, the compose file and both `addons_path` entries — and put it nowhere, so Odoo started
> without the add-ons.

> **Rocketdoo refuses to write here if this is not a Rocketdoo project** (no `Dockerfile` and
> `docker-compose.yaml` side by side), because the wizard stores credentials under `.rkd/`.

### Seeding an environment with a local database

> **New in 3.14.** By default a deployed environment starts from a fresh database. The wizard also
> offers `Restore local database '<name>' (with its filestore)` for each database it finds, and the
> deploy then dumps it, transfers it, restores it on the server and neutralizes it.

It happens **once per environment**: the deploy writes a `rkd.seeded_from` mark inside the restored
database and a redeploy never restores again. To seed a second time you have to drop the database on
the VPS by hand — deliberately so, because the alternative is a flag that overwrites a client's
production with a development dump. A database the target already serves and Rocketdoo did not seed
is never overwritten: the deploy refuses and says so.

Neutralization differs by target. Both regenerate the database UUID, disable the Mailpit mail
server — which points at a host that does not exist on the VPS, so leaving it would make every
outgoing mail fail silently — drop `web.base.url.freeze`, and **since 3.18 clear the compiled web
assets**, which Odoo rebuilds on the first request. When the environment has a `domain` configured,
`web.base.url` is repointed at it; without one it keeps whatever the source had.

**Staging only** also switches off scheduled actions, mail servers, fetchmail and payment providers,
and clears the Enterprise subscription code — doing that to production would stop the crons of the
instance you are launching, and give away its subscription.

> **Towards staging, Odoo neutralizes the database too (3.20).** From Odoo 16 the deploy also runs
> Odoo's own `odoo neutralize` after Rocketdoo's own statements: the `neutralize.sql` of every
> installed module, plus the mark that makes Odoo show the database as neutralized. It does not run
> towards production. Odoo 15 has no such command, and a series Rocketdoo cannot read is treated the
> same way — the deploy says so and only Rocketdoo's list is applied. **If that step fails the
> database is dropped and the restore fails**, so a seed or an import into staging that used to end
> green can now stop; check that `odoo_version` in `.rkd/instance.yaml` is right.

The admin password of a seeded database is not replaced — its users keep theirs — and the closing
panel says so instead of promising a new one.

### Tuning Odoo per environment

> **New in 3.15.** The performance block of the deployed `odoo.conf` — workers, cron threads, memory
> and time limits — is configurable per environment instead of being fixed by the environment's name.

The wizard asks one question, defaulting to no:

~~~
Performance: 2 workers, 1024 MiB soft limit, 120s request limit.
Tune Odoo's performance settings for this server? [y/n] (n)
~~~

Saying yes walks through the seven values with the effective ones as defaults, so answering through
changes nothing. They are stored under `resources` in that environment's entry of
`.rkd/instance.yaml`:

~~~
environments:
  prod:
    resources:
      workers: 4
      max_cron_threads: 2
      limit_memory_soft: 2147483648    # bytes, per worker
      limit_memory_hard: 2684354560    # bytes, per worker
      limit_time_cpu: 600              # seconds
      limit_time_real: 1200            # seconds
      limit_request: 8192
~~~

**Every field is optional, and an absent one keeps the default the environment name implies**, which
is what Rocketdoo emitted before this existed — so an `instance.yaml` without a `resources` block
deploys exactly as it used to.

| | `stage` | `prod` |
|---|---|---|
| `workers` | 1 | 2 |
| `max_cron_threads` | 1 | 1 |
| `limit_memory_soft` | 768 MiB | 1 GiB |
| `limit_memory_hard` | 1 GiB | 1.5 GiB |
| `limit_time_cpu` | 60 s | 60 s |
| `limit_time_real` | 120 s | 120 s |
| `limit_request` | 8192 | 8192 |

The case this exists for: a project whose `odoo.conf` raises `limit_time_cpu` and `limit_time_real`
to 600/1200 for large imports and heavy reports. Deploying it used to write 60/120 over those
values, cutting both operations in half — and editing the file on the server was no fix, because the
next deploy rewrites it, on both paths and with no guard, so a hand-tuned value is silently lost.

Two mistakes are refused rather than deployed: a negative number, and a `limit_memory_hard` below
`limit_memory_soft` — Odoo kills the worker instead of recycling it.

> **Memory limits are per worker, not per server.** Rocketdoo's `memory` pre-flight check adds up
> `workers + max_cron_threads + 2` processes at the soft limit, plus PostgreSQL's share, and since
> 3.15 it uses **this environment's effective values** rather than Rocketdoo's own constants — so a
> `resources` block that does not fit the VPS blocks the deploy before anything is written, naming
> the figures. Its hint now points at `workers` and `limit_memory_soft`, which is the knob that
> exists.

> **Not in the GUI.** The Instances screen has no performance fields: configure them with
> `rkd instance init` or by editing `.rkd/instance.yaml`. Since 3.15 saving an environment from the
> GUI carries an existing `resources` block over instead of wiping it.

> **Sizing is not read from the server, on purpose.** Physical RAM is not available RAM — a VPS may
> be running PostgreSQL and something else beside it — so Rocketdoo does not guess a number for you;
> it checks the one you chose against what it measured.

> **`resources` and the PostgreSQL resource profile are different knobs.** `small`/`medium`/`large`
> sizes **PostgreSQL** (shared buffers and connections); `resources` tunes **Odoo**.

> **One behaviour change for native deploys (3.15).** The Docker template pinned
> `limit_request = 8192` while the native `odoo.conf` declared none of the three time limits and fell
> back to Odoo's own defaults. Both paths now write the same answer, so an existing native
> environment moves from `limit_request` 65536 to 8192 — the worker recycles more often, which is the
> more conservative of the two. The other two limits do not move.

### The pre-flight, and a dry run that writes nothing

> **Since 3.11.** Both deployers open with a pre-flight: a single read-only SSH session that collects
> facts about the server and sorts them into **blockers** and **warnings**. A blocker stops the
> deploy before anything is written.

The checks: `vps connection`, `docker`, `sudo`, `remote path`, `remote path syntax`, `disk space`, `memory`,
`ssh key file`, `ssh agent`, `ssh agent socket`, `gitman file`, `gitman repositories`,
`gitman dependency script`, `enterprise directory`, `enterprise repository`, `postgresql version`,
`database identifiers`, `native host`, `seed database`, `traefik` and `public url`. Seeding adds two
blockers of its own — the source database must still exist, and a dump from a PostgreSQL newer than
the server's will not restore — and raises the disk space floor by twice the size being seeded.

`--dry-run` used to print "Deployment successful" without touching the VPS, while still writing a
secrets file locally. It now runs that same pre-flight, connects only to read, **writes nothing**,
and exits non-zero when something blocks — so this chain finally means what it looks like:

~~~
rkd instance deploy --env prod --dry-run && rkd instance deploy --env prod
~~~

* Deploy to the staging environment:

~~~
rkd instance deploy --env stage
~~~

* Deploy to production (with confirmation prompt):

~~~
rkd instance deploy --env prod
~~~

* Deploy to production skipping the confirmation:

~~~
rkd instance deploy --env prod --yes
~~~

* Run the pre-flight without deploying (dry run):

~~~
rkd instance deploy --env prod --dry-run
~~~

> **Confirmations.** `Deploy <env> to <host>?` defaults to no, `prod` adds a warning, and an
> environment configured to be seeded asks again — on `prod` you have to type `prod` literally.

* Show status of all configured deployment targets:

~~~
rkd instance status
~~~

![rkd instance status](../img/term-instance-status.svg)

> **Two new pre-flight warnings (3.26).** `admin password`, when the master password of `prod` is
> weak, and `config format`, when `.rkd/instance.yaml` has the old shape that Rocketdoo 4.0 will not
> read: reconfiguring one environment with `rkd instance init` rewrites the whole file. Neither stops
> the deploy.

### Health and logs of an instance

> **New in 3.26.** Find out whether what you deployed still works, without opening an SSH session.

~~~
rkd instance health --env prod
~~~

![rkd instance health](../img/term-instance-health.svg)

It is a single SSH session that **only reads**. It checks that Odoo and PostgreSQL are running, that
the login page answers, that the database is initialised, the free disk space and, on Docker, that the
domain responds. Whatever breaks the service exits with **1**; warnings alone — low disk, a domain that
does not answer — exit 0. It works as is in a cron job or a script.

The logs, from your terminal:

~~~
rkd instance logs --env prod                     # Odoo's last 100 lines
rkd instance logs --env prod -n 500 -f           # 500 lines and follow; Ctrl-C to stop
rkd instance logs --env prod --service db        # PostgreSQL's
~~~

And every environment at a glance:

~~~
rkd instance status --remote
~~~

![rkd instance status --remote](../img/term-instance-status-remote.svg)

On top of the configuration it adds the health of each one, the last deploy, the commit that was
deployed and whether it matches your `HEAD`. It exits 1 when any environment has problems or does not
answer. The last deploy and the commit come from the history **on your machine**: what somebody else
deployed is not in there.

### Backing up and restoring

> **New in 3.26.** The database and filestore of a deployed environment, saved on its own VPS.

~~~
rkd instance backup create --env prod
rkd instance backup list --env prod
rkd instance backup restore --env prod                              # the newest one
rkd instance backup restore --env prod --backup 20261230T220935Z    # a specific one
~~~

![rkd instance backup list](../img/term-instance-backup-list.svg)

- **`create`** runs while Odoo is up and keeps the 3 newest; `--keep N` changes how many. The older
  ones are deleted only once the new one has finished well.
- **`restore`** replaces the database and filestore **exactly as they were**: it neutralizes nothing,
  not even on `stage`, and does not delete the backup. Odoo is stopped during the restore and started
  again. On `prod` you have to type `prod`; `-y` skips the confirmation.

Backups and restores are recorded in [`rkd deploy
history`](deployment.md#what-has-been-deployed).

> **A backup on the same server does not save you from losing the server.** It is there to undo an
> import or a mistake, not as your safekeeping copy. They live under `~/.rkd/instance_backups/` of the
> SSH user: copy the ones you care about somewhere else.

### Importing a database into an environment

> **New in 3.18.** `rkd instance import-db` replaces the database and filestore of a deployed
> environment, either with those of another environment on the same server or with a file you have.

~~~
rkd instance import-db --env stage --from-env prod    # copy prod onto stage
rkd instance import-db --env prod --file backup.zip   # restore a file onto prod
rkd instance import-db --env stage --file dump.sql --dry-run
~~~

| Option | What it does |
|---|---|
| `-e, --env [stage\|prod]` | **Required.** The environment that *receives* the database. |
| `--from-env [stage\|prod]` | Copy from another environment on the same server. |
| `--file FILE` | Restore from an Odoo database zip, a `pg_dump` custom dump or a `.sql` file. |
| `--backup` | *(3.26)* Back up the database about to be replaced first. Older backups are not deleted. |
| `--dry-run` | Run the pre-flight and describe what would happen, changing nothing. |
| `-y, --yes` | Skip the confirmation prompt. |

`--from-env` and `--file` are mutually exclusive, and one of them is required. `--from-env` has to
name an environment other than `--env`.

**The source is never touched.** Only the destination changes: its database and its filestore are
replaced, and Odoo there is stopped for the restore and started again afterwards.

> **The users and passwords become the source's.** Importing prod onto stage means signing in to
> stage with prod's credentials. The old database is kept only if you passed `--backup`.

> **Confirmation is proportional to what you are about to overwrite.** On `stage` the prompt defaults
> to no. On `prod` you have to type `prod` literally, under a warning that the data of production
> cannot be recovered afterwards.

A file is recognised by its content, not by its extension, and an archive with a single bad member
is rejected whole rather than partly unpacked.

The destination is neutralized exactly as a seeded one is, and by the same rule — see
[the list under seeding](#seeding-an-environment-with-a-local-database). **Only an import into
`stage`** switches off crons, mail servers, fetchmail and payment providers and clears the Enterprise
subscription code; an import into `prod` leaves all of that running.

> **Pass `--backup` if you care about the destination database (3.26).** The destination database is
> dropped before the new one is restored. With `--backup` it is saved first and the backup id is
> printed, which is what `rkd instance backup restore --env stage --backup <id>` needs to go back; if
> the import fails, Rocketdoo prints that command ready to run. **Without `--backup` no copy is kept.**
> If the restore fails halfway, the half-restored database is dropped and the environment is left without
> one until you restore the backup or import something that works.

> **If you import into `stage` with a version before 3.26, upgrade.** Losing the SSH connection — or
> PostgreSQL — at the wrong moment could leave Odoo running on the freshly restored database **without
> neutralizing it**: stage with production's data and its scheduled actions and mail servers active.
> Since 3.26 the restore, once started, does not depend on the connection, and Odoo never starts
> again on a half-prepared database: if it cannot be dropped, the command says so and leaves Odoo
> stopped.

> **Only import files you trust.** With `--file`, the SQL inside is restored with high privileges —
> as the PostgreSQL superuser on the Docker path, as `postgres` on the native one. A legitimate
> `pg_dump` may legitimately contain `COPY … TO PROGRAM` or `CREATE EXTENSION`, so filtering it would
> break good backups and Rocketdoo does not filter it; it is the same trust model under which Odoo
> restores its own zip. What *is* validated are the paths inside the zip and the file name. So: a
> backup you took from your own server, not one somebody sent you. `--from-env` does not carry this
> risk, because the source is a database already running on your own server.

### What the import pre-flight checks

Like the deploy, the import opens with a read-only pre-flight — local checks first, and only if they
pass, one SSH session. Every one of them blocks; there are no warnings. **Four of them only run with
`--from-env`**, which is worth knowing because it means the `--file` path is checked less:

| Check | What it refuses |
|---|---|
| `database identifiers` | A `db_user` or `db_name` PostgreSQL would not accept |
| `remote path syntax` | *(3.21)* A `remote_path` that is not usable inside a remote command: it has to be absolute, below `/`, and made of letters, digits and `. _ - / @ + :` — no spaces. The wizard and the GUI refuse it too, before writing anything |
| `same host` | *(`--from-env`)* The two environments are on different servers — download a dump and use `--file`. It compares the host and port as written in `instance.yaml`, so the same machine spelled once as an IP and once as a name counts as two |
| `native pair` | *(`--from-env`)* Two `native` environments on one host: they share the Odoo service, so stopping it would stop both |
| `odoo version` | A database from a different Odoo series than the destination runs. With `--file` it can only tell for an Odoo zip, which carries a `manifest.json`: a `.sql` or a custom dump says nothing about its series and the check passes without comparing |
| `import file` | A file that is not an Odoo zip, a custom dump or a `.sql` |
| `vps connection` | A server that does not answer |
| `destination` | An environment that is not deployed — **this command starts nothing** |
| `source database` | *(`--from-env`)* A database that is not on that server |
| `postgresql version` | *(`--from-env`)* The source environment runs a PostgreSQL newer than the destination's. It compares the two live servers, never the contents of a dump |
| `disk space` | Less than 5 GiB plus twice the size being imported |

> **With `--file`, nothing checks the PostgreSQL version.** That comparison exists only between two
> environments. A dump taken from a newer PostgreSQL than the destination runs will fail during the
> restore — and by then the old database is already gone.

Two things are reported afterwards without blocking: an import that carries no filestore, which
means missing attachments, and a restore that ignored some statements — usually roles and ACLs, but
worth comparing against the source.

> **The secrets file stops describing the admin.** After an import, `.rkd/secrets/instance_<env>_db.env`
> no longer matches the users of the database that environment now serves — those came with the
> source.

> **The mark it leaves changes what a later deploy does.** An import writes the same
> `rkd.seeded_from` mark a seed does, so a later `rkd instance deploy` of that environment sees the
> database as already seeded and leaves it alone. Importing protects what you imported from being
> overwritten by a redeploy.

### Seeding and importing are different operations

They both put an existing database on a server, so it is worth being explicit about which one you
want:

| | [`seed_database`](#seeding-an-environment-with-a-local-database) | `rkd instance import-db` |
|---|---|---|
| When it runs | On `rkd instance deploy`, once per environment | Any time, as often as you like |
| Where the data comes from | A database on **your machine** | **Another environment** on the same server, or a file |
| What it does to an existing database | Refuses one that already serves an Odoo it did not seed | **Replaces it** — that is the point |
| Neutralization | Yes, and it differs by target | The same, and it also differs by target |

In short: seeding is how a *new* environment starts with real data; importing is how an environment
that already exists gets *different* data — refreshing staging from production being the usual case.

### Installing Traefik on the VPS

> **New in 3.12.** The Odoo container only exposes its port. Something has to answer on 80 and 443
> and obtain the certificate, and that is Traefik.

~~~
rkd instance traefik --env prod
rkd instance traefik --env stage --traefik-dir /opt/traefik --email ops@example.com
~~~

It installs Traefik on that environment's server — once per host — with the same configuration `rkd
traefik` renders locally, reading `host`, `user` and the Let's Encrypt address from
`.rkd/instance.yaml`. Running it again is safe: files you tuned and certificates already issued are
kept, and an installation of your own is respected and reported rather than replaced. It exits with
an error when ports 80/443 are held by something else, or when nothing ends up serving that Odoo.

Native environments are refused: they have no reverse proxy in front today.

**The deploy never runs it for you.** Ports 80 and 443 belong to the host, not to one project, so
installing a proxy there is a decision you make once, explicitly.

> **The closing panel no longer claims a URL it did not test (3.12).** After deploying, Rocketdoo
> probes the domain from the VPS over HTTP and HTTPS and distinguishes four outcomes: Odoo answers,
> Traefik answers but cannot reach Odoo, the certificate was not issued, or nothing answers. When
> nothing answers it names `rkd instance traefik --env <env>` as the fix. A native deploy promises
> `http://<host>:8069` and says plainly that there is no reverse proxy yet.

---

## 🖥️ Graphical User Interface (`rkd gui`)

Launch the Rocketdoo web GUI in your browser: all your environments on one screen and, inside each, containers, modules, instances, deploys and their history — without typing commands.

* Start the GUI on the default port (8070):

~~~
rkd gui
~~~

> **Since 3.4, read the URL it prints.** Every run generates a session token and the GUI does not
> load without it: `http://127.0.0.1:8070/?token=<token>`. Restarting `rkd gui` issues a new one.
> See [Graphical Interface (GUI)](gui.md#the-session-token).

> **Since 3.8, reaching it without the token is not a dead end.** `http://localhost:8070` on its own
> — which is where the VSCode port notification sends you — now shows a card with a field to paste
> the token into, and the browser tab remembers the last one that worked.

> **Since 3.8, an occupied port fails honestly.** `rkd gui` used to print the full panel with a
> freshly minted token and the bind error underneath; copying that newer URL got you a 401, because
> only the server that is actually listening knows its own token. It now checks the bind before
> printing anything, explains that the URL which works is the one the other session printed, offers
> a free port, and exits with an error.

* Start the GUI on a custom port:

~~~
rkd gui --port 9090
~~~

* Start the GUI and open the browser automatically:

~~~
rkd gui --open
~~~

* Start the GUI for a project in a specific directory:

~~~
rkd gui --cwd /path/to/project
~~~

> The GUI is available at `http://localhost:8070` by default — **on the tokenised URL it prints**.
> Press `Ctrl+C` to stop it.

>>> [Learn more about the GUI](gui.md)