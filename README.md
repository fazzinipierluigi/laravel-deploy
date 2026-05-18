# 🚀 Laravel Deploy

A Bash script to automate Laravel application deployments in production, syncing code from Git and handling migrations, cache, queues, and permissions.

---

## Installation

Run one of the following commands on your server to install the script globally under `/usr/local/bin/deploy`:

**With curl:**
```bash
sudo curl -fsSL https://raw.githubusercontent.com/fazzinipierluigi/laravel-deploy/main/deploy -o /usr/local/bin/deploy && sudo chmod +x /usr/local/bin/deploy
```

**With wget:**
```bash
sudo wget -qO /usr/local/bin/deploy https://raw.githubusercontent.com/fazzinipierluigi/laravel-deploy/main/deploy && sudo chmod +x /usr/local/bin/deploy
```

Once installed, the `deploy` command is available from any directory.

---

## Usage

Run the script from the **Laravel project root**:

```bash
deploy [options]
```

### Options

| Option | Description |
|---|---|
| `-b <branch>` | Git branch to deploy. Defaults to the currently active branch in the repository. |
| `-f` | Force a fresh migration with seed (`migrate:fresh --seed`). ⚠️ Destroys and recreates the entire database! |
| `-s` | Skip Composer dependency update. Useful for fast deployments where dependencies have not changed. |
| `-h` | Show the help message and exit. |

### Examples

```bash
# Standard deploy on the current branch
deploy

# Deploy from the 'main' branch
deploy -b main

# Deploy with fresh migration and seed
deploy -f

# Deploy from the 'staging' branch without updating Composer
deploy -b staging -s
```

---

## What the script does

The script runs the following steps in sequence:

1. **Maintenance** — Puts the application in maintenance mode with `artisan down`.
2. **Sync** — Fetches and applies code from the selected Git branch.
3. **Dependencies** — Updates PHP dependencies with `composer update` (skippable with `-s`).
4. **Migrations** — Runs `artisan migrate`, or with `-f`, runs `artisan migrate:fresh --seed` after interactive confirmation.
5. **Cache** — Clears and rebuilds config, route, view, and event cache.
6. **Queue** — Restarts workers with `artisan queue:restart` only if active `queue:work` processes are detected.
7. **Permissions** — Runs `artisan permission:import` only if the command is available in the application.
8. **Back online** — Brings the application back online with `artisan up`.

If any step fails, the script halts the deployment and automatically brings the application back online.

---

## Updating

To update the script to the latest version, simply re-run the installation command — it will overwrite the existing file.
