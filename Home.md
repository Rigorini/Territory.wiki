<p align="left">
  <img src="https://github.com/Rigorini/Territory/blob/main/client/public/favicon.svg" width="120" alt="Territory logo">
</p>

# Territory Register – User Manual

This manual explains how to use the Territory Register: first sign-in, user roles, and every feature of the application.

## Contents

1. [First access](#1-first-access)
2. [Signing in and your account](#2-signing-in-and-your-account)
3. [Roles and permissions](#3-roles-and-permissions)
4. [Features](#4-features)
5. [The publisher's smartphone page](#5-the-publishers-smartphone-page)
6. [Common elements and tips](#6-common-elements-and-tips)
7. [Troubleshooting](#7-troubleshooting)

---

## 1. First access

The very first time the application is opened with an empty database, the **Initial setup** page (`/setup`) is shown.

1. Enter the details of the first user: full name, username and password (see [password requirements](#password-requirements)).
2. Click **Create user**.
3. The user is created as an **Administrator** and you are signed in right away.

The setup page is available only while no user exists. Afterwards, new users are created by an administrator (see [Users](#users)).

**Suggested first steps** after the setup:

1. Create the **municipalities** and the **territories** (with their Google My Maps link).
2. Create the **publishers**.
3. Create the other **users** (managers and assigners).
4. Start assigning territories.

---

## 2. Signing in and your account

### Sign in

Open the site, enter **Username** and **Password** and click **Sign in**. After several failed attempts the account is temporarily locked and further attempts are slowed down: wait a few minutes before retrying.

### First sign-in of a user created by an administrator

When an administrator creates your account, you must **choose your own password** at first sign-in. The page *Choose your password* is shown and you cannot use the application until you set a new password.

### Password requirements

- 12 to 128 characters.
- At least one uppercase letter, one lowercase letter, one digit and one symbol.

### Changing your password

Any user can change their password at any time from the account menu → **Change password**: enter the current password, then the new one twice.

### Preferences

From the menu you can choose:

- **Theme**: System, Light or Dark.
- **Language**: English or Italiano. The choice is saved in your profile.

Use **Sign out** to close the session.

---

## 3. Roles and permissions

There are three roles.

| Role | Description |
|------|-------------|
| **Administrator** | Full access. |
| **Manager** | Assigns territories, manages publishers, exports the register and creates backups (cannot import a backup). |
| **Assigner** | Assigns territories only. |

| Feature | Administrator | Manager | Assigner |
|---------|:-------------:|:-------:|:--------:|
| Assignments (assign, return, share link, history, edit dates) | ✔ | ✔ | ✔ |
| Publishers | ✔ | ✔ | – |
| Export register (Excel, Word, S-13) | ✔ | ✔ | – |
| Backup – export | ✔ | ✔ | – |
| Backup – import | ✔ | – | – |
| Territories and municipalities | ✔ | – | – |
| Users | ✔ | – | – |
| Change own password, theme, language | ✔ | ✔ | ✔ |

The menu shows only the sections available to your role.

---

## 4. Features

### Assignments

Available to all roles. This is the main page: it lists all territories with their current status.

**Columns**

- **Status**: *Assigned* or *Available*.
- **Publisher**: who holds the territory.
- **Assigned on** / **Last returned**: the relevant dates.
- **Every (avg.)**: average interval between assignments of the territory over the last year (mo = 30-day months, d = days).

**Filtering**: use the column filters (**Filters**, **Filter by …**) to narrow the list, and **Clear** to remove them.

**Actions for a territory**

- **Assign** (available territories): choose the publisher and the assignment date. The date cannot be in the future nor before the last return of the territory. At least one active publisher must exist.
- **Register return** (assigned territories): record the return date. The return is registered as done by an administrator.
- **Share link**: creates a secret link for the assigned publisher (see [section 5](#5-the-publishers-smartphone-page)). The link is valid until the territory is returned and **is shown only once**: copy it or use **Share…** to send it (for example through a messaging app). Creating a new link **invalidates the previous one**, so use it when a link was lost or sent to the wrong person.
- **Edit dates**: correct the assignment and return dates of an assignment. Dates must stay consistent: not in the future, not before the last return, not before the assignment and not after the next assignment.
- **Assignment history**: shows all assignments of the territory, including who returned it (the publisher through the link or an administrator).

### Publishers

Available to Administrators and Managers.

- **New publisher**: enter first and last name. If a publisher with the same name was deleted before, it is **reactivated** instead of duplicated.
- **Edit** and **Delete**: a deleted publisher can no longer be selected for new assignments, but the **assignment history is kept** in the register.
- A publisher who currently holds a territory cannot be deleted: register the return first.
- Names are stored **encrypted** in the database.

### Territories and municipalities

Available to Administrators only. The page has two tabs.

**Municipalities**

- **New municipality** / **Edit** / **Delete**. The table shows the number of territories in each municipality.
- A municipality that contains territories cannot be deleted: delete or move its territories first.

**Territories**

- **New territory**: choose the municipality (create one first if none exists), the **number** (1–9999, unique within the municipality), the **name** and the **Google My Maps link**.
- The map must be created with [Google My Maps](https://www.google.com/maps/d/) and shared so it can be viewed; paste its link (for example `https://www.google.com/maps/d/edit?mid=…`). Other kinds of links are rejected.
- **Open the map in a new tab** opens the map from the list.
- **Edit** and **Delete**: deleting a territory that has recorded assignments asks for a second confirmation, because **its history is permanently removed** from the register.

### Users

Available to Administrators only.

- **New user**: full name (shown in the history), username (3–50 characters: letters, digits, `.`, `_`, `-`), role and an initial password. The user will have to change it at first sign-in.
- **Edit**: change name, role or username. Leave the password empty to keep the current one, or enter a new one to reset it.
- **Delete**: removes the account and closes its sessions.
- The list shows the creation date and the status (*Active* or *Locked*). Your own row is marked **you**.
- You cannot delete your own account nor change your own role.

### Export register

Available to Administrators and Managers. Downloads the territory register (current status and assignment history).

- **Municipality**: one municipality or all.
- **From / To**: optional period. Without dates the whole history is exported; with a period, the assignments active on at least one day of the period are included. The end date cannot precede the start date.
- **Excel** or **Word**: the output format.

**S-13 register**

Downloads the official **S-13** registers of a **service year** in a single Word file: one page per municipality (more pages when more rows or columns are needed), with the assignments started in the service year.

- **Service year**: four digits between 2001 and 2100. The service year runs from September of the previous year to August (for example, 2026 = September 2025 – August 2026).
- Click **Export S-13**. The template used depends on your interface language (English is used if the language has no template).

### Backup

- **Export backup** (Administrators and Managers): downloads a `.ter` file (a zip archive) with publishers, territories and assignments. **Users are not included.** Names are stored in **clear text** in the file: keep it in a safe place.
- **Import backup** (Administrators only): **Choose file and import** loads a `.ter` file. **Warning: it overwrites all existing data** (municipalities, territories, publishers and assignments) and cannot be undone; a confirmation is requested. Invalid, corrupted or inconsistent files are rejected with an explanatory message.

> Names in the database are encrypted with the key configured on the server (`PersonalData:Key`). A backup file is independent from that key, so it can be restored on a new installation with a different key.

---

## 5. The publisher's smartphone page

Each assigned territory can be shared with the publisher through a **secret link** (see *Share link* in [Assignments](#assignments)). The publisher does not need an account or a password: the link opens a page designed for smartphones.

The page shows:

- the territory number and name, and who it is assigned to and since when;
- the **territory map** (from Google My Maps);
- **My location**: shows the publisher's position on the map using the phone's GPS. The browser asks for permission; if it was denied, allow location access in the browser settings. Devices without geolocation support show a message;
- **Show the whole territory**: resets the map view to the full territory;
- **Return territory**: after confirmation, the territory is registered as returned (by the publisher) and the page shows how long it was kept. **The link stops working** after the return.

If the link is not valid (already returned or replaced by a new link), the page explains it and the publisher should ask for a new link.

> Keep the link private: anyone who has it can see the territory and return it until it expires.

---

## 6. Common elements and tips

- **Tables**: columns can be filtered; **Clear** removes all filters; **No results** is shown when nothing matches.
- **Dates** use the `dd/mm/yyyy` format.
- **Confirmations**: saving or deleting asks for confirmation. Read the message before confirming, especially for deletions and for importing a backup.
- **Menu**: on small screens the navigation is available from the **Menu** button.
- **Good practice**: export a backup regularly and store it in a safe place.

---

## 7. Troubleshooting

| Message / problem | What to do |
|-------------------|------------|
| *Invalid credentials or account temporarily locked* | Check username and password; if the account is locked, wait a few minutes. An administrator can reset the password. |
| *Too many attempts* | Wait a few minutes and retry. |
| *Session expired: please reload the page* | Reload the page and sign in again if needed. |
| *You must change your password first* | Choose a new password when requested. |
| *The territory is already assigned* | Someone else assigned it in the meantime: reload the list. |
| *The publisher has a territory assigned* | Register the territory return before deleting the publisher. |
| *The municipality contains territories* | Delete or move its territories first. |
| *This link is not valid* (publisher page) | The territory was returned or the link replaced: ask for a new link. |
| *Location unavailable* | Allow location access in the browser settings. |
| *The map is not available right now* | Check that the Google My Maps link is correct and shared for viewing. |
| *Unable to reach the server* | Check the internet connection and retry. |
