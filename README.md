# COSEG Mobilidade (COSEG Mobility)

English | [Português](README.pt-BR.md)

Academic system for managing mobility and vehicle bookings, built with Python and Django. It centralises the registration and administration of vehicles, drivers and bookings, and applies business rules for availability, capacity, dates and schedule conflicts.

> First technical delivery of PBL 2 (project-based learning) for the Web Programming course, Software Engineering, UNDB.

## Overview

Vehicle booking can lead to schedule conflicts, vehicles assigned beyond their capacity, inconsistent records and lost history when nothing is managed centrally.

**COSEG Mobilidade** is a web application that organises this process. This version focuses on a custom vehicle CRUD and on the domain foundation needed for the next steps with bookings and drivers.

## Main deliverables

- Vehicle CRUD outside Django Admin: create, list, search, filter, paginate, view details, edit, deactivate, reactivate and protected delete
- Data models for `Veiculo` (vehicle), `Motorista` (driver) and `Reserva` (booking)
- Business rules implemented in the application domain
- Login and permissions for each operation
- Forms with CSRF protection, field validation and success messages
- Responsive interface with semantic HTML, Tailwind CSS and JavaScript
- Administration of the three models in Django Admin
- 51 automated tests for models, forms, views, permissions and integration
- Optional command that creates a teaching fleet of 8 light vehicles and 2 minibuses

## How the project evolved

### Version 1.0: working base in Django Admin

The first delivery structured vehicles, drivers and bookings, using Django Admin to manage data and validate the initial flow.

| Booking form | Vehicle editing |
|---|---|
| ![Booking form in version 1.0](docs/v1-admin-reservas.png) | ![Vehicle editing in version 1.0](docs/v1-admin-veiculo.png) |

### Version 2.0: custom fleet management interface

The second version added an interface designed for daily operation, with its own visual identity, integrated login and better vehicle management.

| Login | Vehicle management |
|---|---|
| ![Login screen in version 2.0](docs/v2-login.png) | ![Vehicle list in version 2.0](docs/v2-lista-veiculos.png) |

| Vehicle details |
|---|
| ![Vehicle details in version 2.0](docs/v2-detalhe-veiculo.png) |

The application interface is in Portuguese.

## Technologies

- Python 3.12+
- Django 6.1.1 and Django ORM
- SQLite
- HTML5, Tailwind CSS 4 and JavaScript
- Django Test Framework
- Git and GitHub

## Structure

```text
setup/
├── setup/                         # Django settings and main routes
├── reservas/
│   ├── models.py                  # Entities and business rules
│   ├── forms.py                   # Vehicle ModelForm and login form
│   ├── views.py                   # Vehicle CRUD
│   ├── tests.py                   # Automated tests
│   ├── templates/                 # Application pages
│   └── static/reservas/           # CSS, JavaScript and icons
├── manage.py
├── package.json                   # Commands and Tailwind CSS version
└── requirements.txt

docs/
├── README_PBL1_ORIGINAL.md        # Original README, preserved (Portuguese)
└── *.png                          # Screenshots
```

## Authentication and permissions

The system uses Django's built-in authentication: login and logout, permission-based access, route protection on the server, hidden actions for users without permission, CSRF protection and explicit confirmation before deactivating or deleting.

The custom interface does not require `is_staff`. Django Admin requires a staff user with the matching permissions for each model.

| Permission | Allowed action |
|---|---|
| `view_veiculo` | View vehicles |
| `view_veiculo` + `add_veiculo` | Create vehicles |
| `view_veiculo` + `change_veiculo` | Edit, deactivate and reactivate vehicles |
| `view_veiculo` + `delete_veiculo` | Delete vehicles that have no bookings |

A superuser has full access. For other users, set permissions in Django Admin under **Users** or **Groups**.

## Business rules

The backend applies the rules below. JavaScript improves the interface but does not replace server validation.

### Vehicles

- Light vehicles carry 4 passengers and minibuses carry 18.
- The model calculates capacity; it is never accepted from the browser.
- The vehicle code must be unique, and is saved in capitals without surrounding spaces.
- Vehicles can be deactivated without deleting their history.
- Vehicles with linked bookings cannot be deleted, and their category cannot be changed.
- Vehicles with current or future bookings cannot be deactivated until those bookings are reassigned.

### Bookings

- The number of passengers must be between 1 and 18.
- A new booking cannot use a past date.
- The return time must be later than the departure time on the same day.
- Bookings for the same vehicle or the same driver cannot overlap. Back-to-back bookings are allowed.
- Inactive vehicles and drivers cannot receive new bookings.
- The requested category is a preference; the capacity of the assigned vehicle decides whether it fits.
- Past bookings can have descriptive data corrected, but not the date, times, number of passengers or assignment.

## Routes

| Route | Purpose |
|---|---|
| `/` | Redirects to the vehicle list |
| `/veiculos/` | List, search, filters and pagination |
| `/veiculos/novo/` | Create a vehicle |
| `/veiculos/<id>/` | Vehicle details |
| `/veiculos/<id>/editar/` | Edit and reactivate |
| `/veiculos/<id>/desativar/` | Confirm and deactivate by `POST` |
| `/veiculos/<id>/excluir/` | Confirm and delete, with protection, by `POST` |
| `/contas/entrar/` | Login |
| `/contas/sair/` | Logout by `POST` |
| `/admin/` | Model administration |

Vehicle routes use the `reservas` namespace, for example `reservas:veiculo_lista`.

## Running locally

You need Python 3.12 or newer and Git. Node.js is only needed to change or rebuild the Tailwind CSS styles.

### 1. Clone and enter the Django folder

```bash
git clone https://github.com/diegovitor90/conseg-mobilidade.git
cd conseg-mobilidade/setup
```

### 2. Create and activate the virtual environment

Windows PowerShell:

```powershell
py -m venv venv
.\venv\Scripts\Activate.ps1
```

Linux or macOS:

```bash
python3 -m venv venv
source venv/bin/activate
```

If PowerShell blocks activation, call `.\venv\Scripts\python.exe` directly in the next commands.

### 3. Install the dependencies

```bash
python -m pip install -r requirements.txt django-admin-interface
```

### 4. Prepare the database

```bash
python manage.py migrate
python manage.py createsuperuser
```

Choose your own username and password. The repository contains no ready-made accounts, personal data or real credentials.

### 5. Create the teaching fleet (optional)

```bash
python manage.py popular_frota
```

This command can be run again without changing existing vehicles.

### 6. Start the application

```bash
python manage.py runserver
```

- Application: `http://127.0.0.1:8000/veiculos/`
- Login: `http://127.0.0.1:8000/contas/entrar/`
- Admin: `http://127.0.0.1:8000/admin/`

## Tailwind CSS

The compiled CSS is already in `app.css`. To change the styles:

```bash
npm install
npm run build:css
```

Use `npm run watch:css` while adjusting the design.

## Testing

Inside `setup/`, with the virtual environment active:

```bash
python manage.py check
python manage.py makemigrations --check --dry-run
python manage.py test reservas
```

## Current limitations and next steps

This is an academic application for local use. Still to be completed:

- Custom CRUD for bookings and for drivers
- JSON API
- Final project board and presentation
- Production deployment

Before production use, the project would need a managed database such as PostgreSQL, environment variables and its own secret key, `DEBUG = False`, HTTPS, backups, protection against repeated login attempts, logging, and load and concurrency tests.

Conflict checks are safe in the current sequential flow. This version does not promise to prevent conflicts when several processes create bookings at the same time, which would need suitable transactions and locking.

Avoid creating or changing bookings with `QuerySet.update()`, `bulk_create()` or direct SQL. They do not run `save()` or `full_clean()` and can bypass the domain rules.

## Academic context

- **Author:** Diego Vitor Lopes Gonçalves Souza
- **Programme:** Software Engineering, 5th semester
- **Institution:** UNDB
- **Course:** Web Programming
- **Professor:** Danilo Costa
- **Term:** 2026.2

## What I learned

Backend development with Python and Django, data modelling, CRUD, frontend and backend validation, business rules, authentication and permissions, CSRF protection, automated tests, responsive interfaces with Tailwind CSS and technical documentation.
