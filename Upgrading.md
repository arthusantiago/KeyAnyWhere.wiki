# Upgrading

A new KeyAnyWhere version is a Git tag. Upgrading means backing up, switching the code to the new tag, installing its dependencies, running its migrations and clearing the cache. This page walks through it for an installation made with the [production path](Production-Overview).

## Before you start

Read the release notes of every version between yours and the new one on the [Releases](https://github.com/arthusantiago/KeyAnyWhere/releases) page. A version that needs a manual step says so there.

See which version you are on and which versions exist:

```bash
cd /var/www/keyanywhere
```

```bash
git fetch --tags && git describe --tags
```

```bash
git tag --sort=-v:refname | head -n 5
```

Set the version you are upgrading to (the first line of the previous command):

```bash
KAW_VERSION=v2.4.0
```

## 1. Back up

Take a database backup as in [Backup and Restore](Backup-and-Restore). If the upgrade goes wrong, this backup and the previous tag bring you back.

## 2. Switch the code to the new version

`git status` must show no changes in the project: local changes belong in `config/app_local.php` and in [local plugins](Plugins), which Git ignores.

```bash
git status --short
```

```bash
git checkout "$KAW_VERSION"
```

## 3. Install the dependencies of the new version

```bash
composer install --no-dev --optimize-autoloader --no-interaction
```

## 4. Update the database and clear the cache

The migrations of the new version update the tables; the cache may still hold the old table structure.

```bash
sudo -u www-data kaw-cake migrations migrate
```

```bash
sudo -u www-data kaw-cake cache clear_all
```

## 5. Restore the permissions and restart

New files come with your user's default permissions. Run the steps of [File Permissions](File-Permissions) again, then restart Apache so PHP drops the old code from its cache (OPcache):

```bash
sudo chown -R "$USER":www-data /var/www/keyanywhere && sudo chmod -R u=rwX,g=rX,o= /var/www/keyanywhere
```

```bash
sudo setfacl -R -m u:www-data:rwX -m u:"$USER":rwX /var/www/keyanywhere/tmp /var/www/keyanywhere/logs && sudo setfacl -R -d -m u:www-data:rwX -m u:"$USER":rwX /var/www/keyanywhere/tmp /var/www/keyanywhere/logs
```

```bash
sudo systemctl restart apache2
```

## 6. Check that it worked

```bash
git describe --tags
```

```bash
sudo -u www-data kaw-cake migrations status
```

The first command prints the new version, and every migration reads `up`. Then log in and open a few entries.

## Going back

If something fails, go back to the previous tag and restore the backup taken in step 1. Restoring is needed when the new version had already changed the database.

```bash
git checkout PREVIOUS_TAG && composer install --no-dev --optimize-autoloader --no-interaction
```

Replace `PREVIOUS_TAG` with the version printed by `git describe --tags` at the start, then follow [Backup and Restore](Backup-and-Restore).

## Upgrading to 2.4.1 or later

Since 2.4.1, the connection to PostgreSQL requires SSL (`sslmode=require`). Until 2.4.0 the setting was in a place CakePHP ignores, so a PostgreSQL without SSL was accepted, without encryption. Before upgrading, check that your database accepts SSL:

```bash
psql "host=127.0.0.1 dbname=keyanywhere user=kaw" -tAc 'SHOW ssl;'
```

If the answer is `off`, turn SSL on or set `ssl_mode` in `config/app_local.php` first, as in [Troubleshooting](Troubleshooting#the-database-refuses-the-connection-server-does-not-support-ssl). Otherwise the site stops connecting to the database right after the upgrade.

## Upgrading from a version before 2.4.0

Version 2.4.0 changed how the configuration is organized, so an installation on 2.3.x or older needs a few extra steps, on top of the ones above. This section lists them in the order to do them. There are no new migrations in 2.4.0.

### Your installation doesn't use `kaw-cake` yet

The steps above use the environment file and the `kaw-cake` command from [Environment Variables](Environment-Variables). If your installation keeps the variables elsewhere (for example `SetEnv` lines in the Apache site), create them first, following that page with **your current values**.

> [!WARNING]
> Don't let that page generate new keys for an existing installation: with a new `KEY_CRIPTOGRAFIC`, every stored secret becomes unreadable. Write the file by hand with the values you already use.

### Save `config/app.php` before switching versions

Up to 2.3.x, `config/app.php` was your own copy of `config/app.example.php`, ignored by Git. Since 2.4.0 it is part of the code, and `git checkout` **replaces an ignored file without asking**. Save your copy before step 2:

```bash
cd /var/www/keyanywhere
```

```bash
cp config/app.php ~/app.php.before-2.4.0
```

After the upgrade, compare your old copy with the example it came from. Every difference is a change you made, and it now goes into `config/app_local.php` ([Configuration Files](Configuration-Files)) or into an environment variable:

```bash
git diff --no-index <(git show v2.3.0:config/app.example.php) ~/app.php.before-2.4.0
```

### Environment variables that changed

| Before 2.4.0 | Since 2.4.0 |
|---|---|
| `DEBUG` turned on `debug` | `config/app.php` keeps `debug` off; `DEBUG` is only read by a `config/app_local.php` made from the development example. |
| `DB_DEFAULT_SSLMODE` | Removed. It never had an effect (CakePHP didn't read it where it was set). Since 2.4.1 the connection requires SSL; see below. |
| — | `DB_DEFAULT_PORT` (default `5432`). |
| `EMAIL_TRANSPORT_DEFAULT_URL` | Replaced by `EMAIL_TRANSPORT_DEFAULT_HOST`, `_PORT`, `_TLS`, `_USER`, `_PASSWORD` and `EMAIL_DEFAULT_FROM`. The core doesn't send e-mail yet. |
| `LOG_DEBUG_URL`, `LOG_ERROR_URL` | Removed: logs are one JSON file per level ([Logs and Security Events](Logs-and-Security-Events)). Change them in `config/app_local.php`. |
| — | `CONFIG_INICIAL_TOKEN`: only needed while the system has no configured user, so an installation that is already configured is not affected. |

The full list is in the [Environment Variables reference](Environment-Variables#reference).

### Check `SECURITY_SALT`

Since 2.4.0, KeyAnyWhere refuses to start when `SECURITY_SALT` is empty or shorter than 32 characters. Versions up to 2.3.x also shipped a fixed `SECURITY_SALT` in `config/.env.example`: an installation that copied it uses a value that anyone can read in the repository. This command looks for that value in the environment file and in the Apache configuration:

```bash
KAW_OLD_SALT=$(git show v2.3.0:config/.env.example | sed -n 's/^export SECURITY_SALT="\(.*\)"/\1/p')
```

```bash
sudo grep -rlF "$KAW_OLD_SALT" /etc/keyanywhere /etc/apache2 2>/dev/null || echo "SECURITY_SALT: not the old example value"
```

If it lists a file, generate a new salt ([Generating Security Keys](Generating-Security-Keys)) and replace it there. Users are logged out; nothing is lost. `KEY_CRIPTOGRAFIC` was never shipped with a value, so it doesn't need this check (and must never be changed).
