# Parcel Tracking System

Manages parcel deliveries and lets customers follow each parcel's location.

## Features

- Customers register, send parcels, view routes and prices and print invoices
- Supervisors update parcels at their location
- Complaints chat
- Admins manage customers, supervisors, routes, locations and parcels

## Built with

- PHP
- MySQL (MySQLi)
- Bootstrap
- jQuery
- DataTables
- Chart.js

## Getting started

1. Install [XAMPP](https://www.apachefriends.org/) or another PHP and MySQL server.
2. Clone the repository into your web root (`htdocs` in XAMPP):

   ```bash
   git clone https://github.com/code-preacher/parcel_tracking_system.git
   ```
3. Extract each of these archives into the folder that contains it. They hold the CSS, JavaScript, image or other asset files: `extract_here.zip`, `extract_here_2.zip`.
4. Create a MySQL database named `parcel` and import `sql/parcel.sql` (for example in phpMyAdmin).
5. Set your database host, user and password in `classes/db/db.php`, `inc/config.php`.
6. Start Apache and MySQL, then open `http://localhost/parcel_tracking_system/`.

## Database tables

`chat`, `location`, `login`, `parcel`, `route`, `supervisor`, `tracking`, `user`

## Project structure

| Folder | Contents |
| --- | --- |
| `admin/` | Admin pages |
| `api/` | API file |
| `classes/` | Database, CRUD and login classes |
| `config/` | Startup file |
| `inc/` | Shared includes |
| `library/` | Helper functions |
| `sql/` | Database file |
| `supervisor/` | Supervisor pages |
| `user/` | User pages |
