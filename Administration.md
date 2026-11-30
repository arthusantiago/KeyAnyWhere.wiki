# Administration

This page covers the screens of the administrator (the *root* user, created in the [first-run setup](First-Run-Setup)) and the screens that let everyone see what happened in the installation: users, general settings, the audit trail and security events. As in the [User Guide](User-Guide), there are no screenshots: follow along in the [online demo](https://demo.keyanywhere.com.br/) (the demo account is not an administrator, so the administrator-only screens are described here but not shown there).

## Administrators and regular users

An installation has at least one administrator. Administrators see an extra section in the menu, **Configurações** (Settings), with the screens below. Hiding the menu is not the only protection: each of these screens checks on the server that the user is an administrator. A regular user who opens one by its address is sent back to the home page, and the attempt is recorded as an `acesso_somente_root` security event.

## Users

**Usuários** (Users), in the **Configurações** section, lists every account. From there an administrator can:

- create a user with **Novo usuário** (New user): name, e-mail and password. After saving, the edit screen of the new user opens, and its **Segundo fator de autenticação** button shows the user's 2FA QR code. The new user must scan it before the first login, since the login always asks for the code: do it together, or send the user the key shown under the QR code through a safe channel;
- edit a user (**Editando o usuário**, Editing user): name, e-mail, password and a new 2FA QR code;
- end any session of that user (**Sessões**), for example from a lost phone;
- delete a user. Their entries and categories stay, since they are shared; the audit trail shows the deleted user as "Usuário excluído (#id)" (Deleted user).

## General settings

**Configurações gerais** (General settings) sets the installation's time zone (**Fuso horário**) and language (**Idioma**): Brazilian Portuguese or Latin American Spanish. They apply to every user from the next page they open. Until they are set, the defaults come from `APP_DEFAULT_TIMEZONE` and `APP_DEFAULT_LOCALE` ([Environment Variables](Environment-Variables)).

## Audit trail

**Auditoria** (Audit), in the menu, is open to every logged-in user. It lists who created (*criação*), edited (*edição*) or deleted (*exclusão*) each entry, category and user, and when. **Detalhes** (Details) shows the names of the changed fields (**Campos alterados**), never their old or new values, because those are secrets. The administrator also sees the origin IP (**IP de origem**); other users don't, because an IP is personal data.

The trail is insert-only: nobody, not even the administrator, can edit or delete a record from the application.

In the demo: open the menu and choose **Auditoria**.

## Security events

**Eventos de segurança** (Security events), in the menu, is also open to every logged-in user. It lists failed logins, attempts to open administrator screens and blocked malicious content, for every user, with the date and the affected account. As in the audit trail, only the administrator sees the origin IP. The events are described in [Logs and Security Events](Logs-and-Security-Events).

In the demo: open the menu and choose **Eventos de segurança**.
