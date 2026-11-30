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
sudo -u www-data kaw-cake migrations migrate --no-lock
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

## Upgrading from a version before 2.4.0

Since 2.4.0, the [first-run setup](First-Run-Setup) requires `CONFIG_INICIAL_TOKEN`. An installation that is already configured is not affected: the variable is only needed while the system has no configured user.
