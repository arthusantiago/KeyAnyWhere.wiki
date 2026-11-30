# User Guide

This page explains the screens every KeyAnyWhere user works with: logging in, the home page, categories, entries, search and your own account. There are no screenshots, because they go stale: open the online demo next to this page and follow along. Screens for the administrator are in [Administration](Administration).

> [!TIP]
> **Online demo:** [demo.keyanywhere.com.br](https://demo.keyanywhere.com.br/)
> E-mail `demo@avds.eti.br` · password `d3m0$tr@c*o$` · second factor `111222`
>
> The demo is shared by everyone who opens it: don't type real passwords there.

The interface is in Brazilian Portuguese by default (Spanish is also available, see [Administration](Administration)). Screen and button names are written below as they appear on screen, followed by a translation.

## How KeyAnyWhere organizes data

Everything in KeyAnyWhere is either a **category** or an **entry**, and both are shared by every user of the installation. That is the point of the tool: a family or a small team keeps its credentials in one place. If some credentials must stay private to one person, that person needs a separate installation.

- An **entry** (*entrada*) is one credential: title, username, password, link and notes.
- A **category** (*categoria*) groups entries, such as "Banks" or "E-mail". Every entry belongs to exactly one category.

Every field of an entry and every category name is encrypted in the database (see [Security Model](Security-Model)).

## Logging in

The login asks for three things, and all three are always required: your e-mail in **Usuário** (User), your password in **Senha** (Password), and the current 6-digit code of your authenticator app in **Segundo fator de autenticação** (Second authentication factor). When anything is wrong, the message is always the same, "Credenciais de acesso incorretas" (Incorrect credentials), without saying which part failed. That is on purpose: it doesn't tell an attacker that the password was right.

A session lasts 4 hours of inactivity; after that you log in again. The menu item **Sair** (Log out) ends the session at once.

## Home page: Minha Segurança

The home page, **Minha Segurança** (My Security), summarizes the last 7 days: the latest changes made by anyone (**Últimas alterações**), the latest security events (**Eventos de segurança**) and the active users (**Usuários ativos**). Each block links to its full list. Check it now and then: an unexpected change or a run of failed logins is the first sign of a problem.

In the demo: log in, and it is the first screen.

## Categories

Categories are listed in the side menu; clicking one shows its entries. To create, rename or delete categories, open the menu and choose **Categorias** (Categories), then **Nova categoria** (New category) or the edit and delete buttons of each row.

## Entries

Inside a category, **Nova entrada** (New entry) opens the form. The fields are **Título** (Title), **Usuário** (Username), **Senha** (Password), **Link** and **Anotações** (Notes), plus **Categoria** (Category).

- **Gerador de senha** (Password generator) creates a random password of the length you choose, mixing upper and lower case letters, digits and symbols.
- **Insecure password warning:** when the password typed is in the [catalog of leaked passwords](Insecure-Password-Catalog), the form shows "Essa senha não é segura" (This password is not secure). You can still save, but you shouldn't.
- **Copiar usuário** / **Copiar senha** (Copy username / Copy password), on the edit screen, copy the value to the clipboard without showing it on screen.

Deleting an entry asks for confirmation, "Você tem certeza que deseja excluir?" (Are you sure you want to delete?), and cannot be undone. The audit trail keeps the record that it was deleted, and by whom.

## Search

**Busca** (Search), in the menu, looks for entries by title across every category, as you type.

## Your account: Minha Conta

**Minha Conta** (My account), in the menu, is where you manage your own account:

- **Nome** and **E-mail** (Name and e-mail), and your password.
- **Segundo fator de autenticação** (Second authentication factor): generate a new QR code, for example when you change phones. The new code replaces the old one as soon as you confirm it.
- **Sessões** (Sessions): every device logged in with your account, with browser, creation date and last activity. "Este dispositivo" (This device) marks the current one. End any session you don't recognize, and change your password if that happens.
