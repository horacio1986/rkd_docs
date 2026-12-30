# Deployments

This new functionality in **RKD** allows us, either during or after completing and locally testing our developments, to deploy the corresponding module to an Odoo environment. This can include Odoo SH, a VPS, or Dockerized Odoo instances.

To perform this action, our framework now provides a set of new commands to simplify the configuration of deployment targets. These commands allow the developed modules to be tested in a development or staging environment by functional consultants or QA testers.

It is no longer sufficient to test our modules only in a local environment and validate their correct behavior. We can now move this validation process closer to a production-like instance and, at the same time, ensure that the module is permanently deployed within the client’s system.

In this section of the documentation, we will list these new commands and explain how to use them according to each use case.

---

> **Two different commands, two different jobs.** `rkd deploy` — this page — ships **modules** to an
> Odoo that already exists, whether that is Odoo.sh or a server of your own. [`rkd
> instance`](command.md#vps-instance-deployment-rkd-instance) does the other half: it installs **the
> whole Odoo instance** on a VPS, from the Docker image or the native packages up to the database and
> the reverse proxy. If there is nothing running on the server yet, you want `rkd instance` first.

---

## Before Getting Started:

> It is important to note that in our development environment, the directory intended for the modules we develop is  
*addons/*

Therefore, the Odoo developer must always create or clone the module they want to work with inside this directory, since the framework will search for modules in this location by default.

---

## Deployment Commands:

Five of the eight subcommands also exist as a top-level alias, which is what `rkd --help` lists:

| Subcommand | Alias | What it does |
|---|---|---|
| `rkd deploy init [-f/--force]` | `rkd deploy-init` | Add targets to `.rkd/deploy.yaml` through the wizard |
| `rkd deploy remove -t NAME [-y/--yes]` | — | Remove a target and its saved password |
| `rkd deploy config [-e/--edit]` | `rkd deploy-config` | Show the configuration, or open it in your editor |
| `rkd deploy targets` | — | List the configured targets with their status |
| `rkd deploy list-modules [-p PATH] [-a/--all]` | `rkd deploy-list` | List the modules found under `addons/` |
| `rkd deploy validate [-p PATH]` | `rkd deploy-validate` | Validate the modules before sending them |
| `rkd deploy run -t NAME [-m MOD]… [--dry-run] [--skip-backup] [--skip-validation] [-y/--yes]` | `rkd deploy-run` | Deploy to a target |
| `rkd deploy history [-n N] [-t NAME]` | — | Show what has been deployed, newest first |

Note the alias of `list-modules` is `deploy-list`, not `deploy-list-modules`.

~~~
rkd deploy --help
~~~

* Help command for *deploy*

![deploy-help](../img/rkd-deploy-help.png)

~~~
rkd deploy init
~~~

* Command to start the deployment configuration process

### Several targets: staging and production

> **New in 3.25.** `rkd deploy init` **adds** targets, it no longer offers to overwrite the file.
> Running it again with `production` already configured shows what is there, proposes `staging` and
> leaves `production` as it was.

~~~
rkd deploy init                          # add another target
rkd deploy run -t staging -m my_module   # try it there
rkd deploy run -t production -m my_module
rkd deploy remove -t staging             # remove it
~~~

- Typing a name that already exists asks `Reconfigure it?`, which defaults to no.
- Names take letters, digits, `-` and `_`.
- `rkd deploy init --force` starts over: **it discards every previous target**.
- `remove` touches neither the server nor the history, and refuses to remove the last target left.
- The file is rewritten whole, so comments you added by hand are lost.

The same is available on the GUI's [Deploy](gui.md#deploy) tab, for VPS targets with an SSH key.

~~~
rkd deploy list-modules
~~~

![rkd deploy list-modules](../img/term-deploy-list.svg)

* Command to list the modules prepared for deployment

~~~
rkd deploy config
~~~

* Command to fully verify the deployment targets defined

~~~
rkd deploy run
~~~

* Command to execute the deployment

~~~
rkd deploy run --target
~~~

* Allows specifying the configured target for deployment

~~~
rkd deploy run --target <test> --module <my_module>
~~~

* This command allows you to explicitly specify which module you want to deploy

~~~
rkd deploy validate
~~~

* Validates the modules before deployment

> **`rkd deploy run --dry-run` never contacts the target.** It scans `addons/`, lists the modules
> and refuses a `--module` that does not exist, and then prints `Dry-run completed successfully`
> without talking to the server at all. Treat it as a placeholder rather than a rehearsal —
> `rkd deploy validate` is what actually inspects your modules. The dry run of
> [`rkd instance deploy`](command.md#the-pre-flight-and-a-dry-run-that-writes-nothing) is a different
> thing entirely: it runs the full pre-flight against the server and reports real blockers.

> **On a password target, the dry run still asks for the password and stores it.** The deployer is
> built before the dry-run branch is reached, so a target configured with password authentication
> prompts `VPS Password:` and writes `.rkd/secrets/vps_<target>.env` (mode 600) — a dry run that
> leaves a credential on disk. Use key authentication, or export the password variable, if that
> matters to you.

> **Fixed in 3.14.3, if you deploy from the GUI.** The **Deploy** and **Validate Modules** buttons
> failed on every call — the first through a method that did not exist, hidden behind a wide `except`
> that reported success anyway, the second showing an empty *Validation errors* card for every
> project. Both now go through the same entry point as the CLI. On 3.14.2 and earlier, deploy from the
> terminal.

> **`rkd deploy run` tells you through its exit code (3.23).** It exits with **1** when the deploy
> fails or you answer no to the confirmation, with **130** when you stop it with `Ctrl-C` while it is deploying, and with 0
> only when it finished well. It used to exit 0 every time: if a script of yours calls it, a failure
> will now stop it.

### What a deploy does now, step by step

> **Rewritten in 3.21.** Validations, backup and rollback used to be read from the wrong place in
> `deploy.yaml`: `rkd deploy init` writes them at the top level, and the deployer looked for them
> inside the target. **The validations never ran** — and the rollback was worse than useless: the
> backup copied the modules from your local source, so rolling back uploaded the very code that had
> just failed.

A run now goes through six steps, in this order:

~~~
Validating configuration...
Validating modules...
Checking connectivity...
Creating backup...
Deploying modules...
Executing post-deploy actions...
~~~

A failure in any of the first three stops the deploy before the server is touched at all; the
backup is the first step that writes there, and it writes only the copy it is taking. A failure
while deploying triggers the rollback. A failure in the post-deploy actions is reported as a
warning — the modules are already there, so the deploy counts as `partial` rather than failed.

> **The validations run for real now, so a deploy that used to pass can stop.** A broken XML or a
> bad manifest is caught before SSH is opened, where before it travelled to the server. If you need
> the old behaviour for one run, `--skip-validation` turns them off — it is a real switch now, not a
> no-op.

### The backup lives on the server

> **Changed in 3.21.** `backup.path` in `deploy.yaml` used to describe a directory on your machine;
> nothing writes there any more. It now names a directory **on the VPS**, and a relative path hangs
> off the SSH user's home — not off your project.

Before copying anything, the deployer copies each module it is about to replace into
`<backup.path>/<key>/<timestamp>/`, where `<key>` is the remote addons path with its slashes turned
into underscores — `/mnt/extra-addons` becomes `mnt_extra-addons`. It keeps the newest `keep_last`
(3 by default).
Odoo.sh has no backup step: there, the rollback reverts the commit this deployer pushed.

Three configuration mistakes are now refused before connecting: an addons path that is not absolute,
a `backup.path` starting with `~`, and a `keep_last` that is not an integer. The last two are only
checked when the backup is enabled, so `--skip-backup` skips them too.

> **Rollback restores what the backup holds.** If deploying fails, each module of that run is removed
> from the destination and the backed-up copy is put back; Odoo is restarted only if your
> `post_deploy` asks for it. With `--skip-backup` there is nothing to restore, and the deploy says
> so rather than pretending it rolled back. The old copies in your local `.rkd/deploy_backups/` are
> leftovers now and can be deleted.

> **Module `*.env` files no longer travel (3.21).** The packager excluded `.env` by exact name, so a
> `prod.env` inside a module reached the VPS or the Odoo.sh repository. Any `*.env` is excluded now;
> `*.env.example` still travels. Also, declaring `modules.exclude_patterns` in `deploy.yaml` used to
> **replace** the built-in exclusions (`.git`, `__pycache__`, `tests`…) — now yours are added to
> them.

### What has been deployed

> **New in 3.22.** Every real deploy — modules, instances, database imports and, since 3.26, backups
> and restores, from the CLI or the GUI — appends a line to `.rkd/history.jsonl`, and `rkd deploy history` reads it back.

~~~
rkd deploy history                 # the last 20, newest first
rkd deploy history -n 0            # all of them
rkd deploy history -t production   # one target or environment
~~~

![rkd deploy history](../img/term-deploy-history.svg)

A dry run records nothing, and neither does answering *no* to the confirmation — that returns
before the deploy starts. A deploy that failed is recorded, and so is one you interrupt with
`Ctrl-C` once it is under way: that is the point. Each line carries the target, the host, the outcome, when it ran and how long it took,
the git commit, and for a module deploy the modules it carried.

`.rkd/deploy.log` gets the same treatment: the `logging` section of `deploy.yaml` existed before but
nothing read it, and now it is written for real. Both files are gitignored, both are kept out of
`rkd pack`, and both have their credentials redacted — by a heuristic, so a secret in an unusual
shape could still get through. Treat them as files that know your hosts.

---

## Deployment to Odoo SH

To get started, the developer must have developer access to the Odoo SH environment and repository permissions in order to execute a deployment on an Odoo SH instance. For this reason, when creating the development environment, it is also essential to select the option to manage private repositories, as this will list the SSH keys connected to the developer’s GitHub repository.

For this and all deployment scenarios, we will use the following command:

~~~
rkd deploy init
~~~

This command initializes the deployment configuration by guiding us step by step through the required parameters to later execute the application deployment.

![deploy-init](../img/deploy-init.png)

Let’s review the steps one by one:

* If there are targets already, it lists them and keeps them: since 3.25 the wizard adds instead of overwriting. (The screenshots in this section are from an earlier version, which offered to overwrite.)
* Then, it asks whether we want to auto-detect the module(s) to deploy. If there is more than one module in the *addons/* directory, it is recommended to select "n" (No) and later specify the module using the **--module <my_module>** option.
* Next, it asks for the directory where the module is located. By default, it suggests *addons*, so we enter **addons**.
* We indicate that we want to create a deployment target.
* We then select the environment where the deployment will be performed. In this case, we select **Odoo SH**.

![deploy-target-set](../img/deploy-target-set.png)

> This section is critically important, as the requested parameters correspond to the deployment target itself.

### Project

* In the Odoo SH configuration, the system first asks for the project ID. This can be obtained by checking the project in the dashboard, either from its URL or its name. The URL usually follows this structure:  
  *odoo.sh/project/project-id*  
  where *project-id* is the project ID.

* Next, it asks for the deployment branch and suggests *development* or *staging* by default. It is important to know the name of the branch created under *Staging* (in this example, it is "test"). If a branch name that does not exist in the project states is provided, Odoo SH will create the branch during deployment under the **Development** state, as is standard behavior.

* In the next step, it asks whether we will connect to the environment via API. If the developer has an existing token, this option can be used; otherwise, selecting NO will use the repository permissions instead.

* The Git remote name is almost always **origin**, which is why this option is suggested by default (RECOMMENDED).

* Finally, at this stage, it is necessary to copy and paste or enter the repository URL where the application will be deployed.

* After creating and naming the target, the system confirms that it has been added and asks whether we want to create another target.

### Backup Configuration

* The system offers the option to create backups of our deployments.

### Module Validations

* In this section, the system requests validation of the module structure.
* Finally, it indicates that the deployment configuration has been successfully created.

![deploy-end-config](../img/deploy-end-config.png)

> This configuration can also be reviewed using the **rkd deploy config** command, which lists all the created targets.

![deploy-view-config](../img/deploy-view-config.png)

## Running a Deployment on Odoo SH

~~~
rkd deploy run --help
~~~

![deploy-run-help](../img/deploy-run-help.png)

* This command displays the available options and flags to execute the deployment. It is recommended to explicitly define the target and module when managing more than one.

~~~
rkd deploy run --target "my target"
~~~

![deploy-first-run](../img/deploy-first-run.png)

![deploy-run-view](../img/deploy-run-view.png)

* This view shows the entire deployment process, allowing us to verify the checks performed by **Rocketdoo**, such as access to the target repository, correct module copying, successful commits and pushes, and finally a message indicating that the deployment was completed successfully.

![deploy-success-sh](../img/deploy-success-sh.png)

* Finally, we can verify the deployment in the Odoo SH administration panel on the corresponding branch.

![deploy-odoosh-done](../img/deploy-odoosh-done.png)

![deploy-view-done](../img/deploy-view-done.png)

---------------------------------

## Deployment on VPS (Native)

For this deployment, we will follow the initial steps in the same way as for an Odoo SH deployment. The difference is that when selecting the deployment type, we must choose **VPS (Native)**.

It is then important to have sufficient information about the target server, such as:

1. The public IP address of the server.
2. The SSH connection port enabled on the server.
3. The SSH key that will be used to access the server. If you do not use an SSH key,
    the system will indicate that it will request the password at the time of deployment.
4. Define the SSH key by its name, or provide the server password.
5. The Odoo installation path on the server.
6. The path for development or third-party modules.
7. The name of the Odoo service on the server, used for restarts.

![deploy-vps](../img/deploy-vps.png)
