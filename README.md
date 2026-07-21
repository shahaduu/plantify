# plantify

A web application for exploring medicinal plants native to Saudi Arabia. Users can browse a plant database, search by name, and view detailed information (classification, region, description, benefits, usage methods, and warnings), while admins manage the plant catalog and user accounts.

## Overview

Plantify is a **PHP** web application (procedural, no framework) backed by a **MySQL** database (`plantify`). It provides a public landing page, user authentication, a searchable plant catalog, and an admin panel for content and user management.

## Users (Roles)

| Role | Description |
|---|---|
| **User** | Signs up, logs in, browses/searches the plant catalog, views plant details, and edits their own profile. |
| **Admin** | Everything a regular user can do, plus managing the plant catalog (add/edit/delete plants) and managing user accounts (edit role, delete users) via a dedicated admin dashboard. |

## Key Features

- **Public Landing Page** (`index.php`): Introduces the platform with a hero section and feature highlights.
- **Authentication**: Signup with hashed passwords (`password_hash`/`password_verify`), duplicate email/username checks, and login that redirects users to the admin or user dashboard based on role.
- **Plant Catalog (User Dashboard)**: Lists all plants, with a search box to filter by plant name (`LIKE` query).
- **Plant Details Page**: Shows full information for a single plant (name, classification, region, description, benefits, usage methods, warnings, image).
- **Plant Management (Admin)**:
  - Add new plants with an image upload (stored in `uploads/plants/`).
  - Edit existing plants, optionally replacing the image.
  - Delete plants from the admin dashboard.
- **Admin Dashboard**: Shows system statistics (total users, total admins vs. regular users, total plants, plant counts grouped by classification) plus the full plant list with edit/delete actions.
- **User Management (Admin)**: Lists all users (name, username, email, role) with the ability to edit user details/role/password or delete accounts.
- **Profile Page**: Any logged-in user can update their own name, username, email, and password.

## Tech Stack

- **Backend**: PHP with `mysqli` (prepared statements used throughout for queries involving user input).
- **Database**: MySQL, database name `plantify`, with at least two core tables:
  - `users` (id, name, username, email, password, role)
  - `plants` (PlantID, PlantName, Classification, Region, Description, Benefits, UsageMethods, Warnings, ImagePath — note: an alternate bilingual schema with `name_en`/`name_ar`/etc. also appears in `save_plant.php`, suggesting the schema evolved during development)
- **Frontend**: Plain HTML/CSS/JS (`css/style.css`, `js/main.js`), no framework.
- **File uploads**: Plant images uploaded via PHP's `move_uploaded_file`, stored under `uploads/` and `uploads/plants/`.

### Main File Structure


## Requirements

- A PHP server (e.g. XAMPP/Laragon) with `mysqli` support.
- MySQL/MariaDB database named `plantify`.
- A modern browser.

## Running Locally

1. Place the project folder inside your local server directory (e.g. `htdocs` in XAMPP).
2. Create a MySQL database named `plantify` with `users` and `plants` tables (see the field lists above — no `.sql` dump was included in this package, so the schema needs to be created manually or exported from a working instance).
3. Verify the connection settings in `db_connect.php` (host, user, password, database name).
4. Ensure the `uploads/` and `uploads/plants/` directories are writable by the web server (for image uploads).
5. Start the server and open the project in your browser via `index.php`.

## Notes & Suggestions

- **No SQL schema file included**: unlike a typical PHP/MySQL project, this package doesn't ship a `.sql` dump, so the database structure has to be inferred from the queries in the code (as documented above under Tech Stack).
- **Inconsistent plant schema**: `add_plant.php`/`edit_plant.php` use one set of columns (`PlantName`, `Classification`, `Region`, etc.) while `save_plant.php` inserts into a different bilingual set of columns (`name_en`, `name_ar`, etc.). This looks like leftover code from an earlier design iteration — worth cleaning up so only one insert path/schema is used.
- **Security**: passwords are hashed correctly, and most queries use prepared statements. However, uploaded file names aren't sanitized/validated by type before being moved into `uploads/`, which is worth hardening before any public deployment.



