# KeyAnyWhere documentation

This wiki is the technical documentation of **KeyAnyWhere (KAW)**, a self-hosted manager for credentials such as usernames, passwords and other sensitive notes. It explains how to install, run, upgrade, secure and extend the community edition. For what the project is, why it exists and how the hosted edition works, read the [project README](https://github.com/arthusantiago/KeyAnyWhere#readme).

The pages are written as tutorials: follow a path from top to bottom and you finish with a working result. Every command is in its own block, so you can copy it with the button in the corner of the block and paste it into your terminal as is.

## Choose your path

Pick the path that matches what you want to do. Each one lists its pages in the order you should read them, and the sidebar shows the same order.

| I want to… | Start here | You finish with |
|---|---|---|
| Try KeyAnyWhere without installing anything | [Online demo](https://demo.keyanywhere.com.br/) (credentials in the [User Guide](User-Guide)) | A feel for the screens |
| Run it on my computer to evaluate or develop | [Requirements](Requirements) → [Quick Start](Quick-Start) | KAW running at `http://localhost:8765` |
| Install it on a server for real use | [Production Overview](Production-Overview) | KAW running over HTTPS on your domain |
| Keep my installation healthy | [Upgrading](Upgrading), [Backup and Restore](Backup-and-Restore) | Upgrades and backups you can trust |
| Understand how my data is protected | [Security Model](Security-Model) | The list of protections and their limits |
| Contribute code | [Development Environment](Development-Environment) → [Contributing](Contributing) | A pull request that passes CI |
| Customize my installation | [Plugins](Plugins) → [Extension Points](Extension-Points) | A local plugin that adds to the core |

## Conventions used in this wiki

Before you start, it helps to know how the pages are laid out and how commands are written.

- **Before you start** lists what must be ready before the first step.
- **Check that it worked** is the last step of a tutorial: a command or a page that proves the result.
- Commands have no prompt character (`$` or `#`), so the whole block can be pasted.
- When a value is yours to choose (a domain, a password), the page sets it once in a shell variable, such as `KAW_DOMAIN=kaw.example.com`, and later blocks use the variable. Change the value in that first block only.
- Screens are not shown as screenshots, because screenshots go stale. Pages tell you where to find each screen in the [online demo](https://demo.keyanywhere.com.br/) instead. The interface is in Brazilian Portuguese by default, so menu names are written as they appear on screen, followed by a translation: **Categorias** (Categories).

> [!NOTE]
> This documentation covers the open-source **community edition**. Features are the same in the hosted edition, sold at [keyanywhere.com.br](https://keyanywhere.com.br/), where the server, upgrades and backups are taken care of for you.
