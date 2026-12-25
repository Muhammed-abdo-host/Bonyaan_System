# Bonyaan | Construction Management Platform

Bonyaan is a full-stack construction and contracting management platform that connects visitors, clients, and administrators through a complete project workflow.

The platform covers cost estimation, quote requests, CRM management, client project tracking, site progress updates, content management, and administration.

![PHP](https://img.shields.io/badge/PHP-8.3-777BB4?logo=php&logoColor=white)
![Laravel](https://img.shields.io/badge/Laravel-13-FF2D20?logo=laravel&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5-7952B3?logo=bootstrap&logoColor=white)
![Tests](https://img.shields.io/badge/tests-14%20passing-brightgreen)

## Features

### Visitors and Clients

- Server-side construction cost estimator based on area, build type, and finish level.
- Quote requests with site plan and drawing attachments.
- Contact form with confirmation and administrator notification emails.
- Careers section with job listings and CV uploads.
- Blog and news pages.
- Client portal with access limited to the client's own projects.
- New project requests submitted to an administrator review queue.
- Live construction site tracker with dated photo updates and phase progress.

### Administrators

- Dashboard with key metrics for leads, sites, applicants, and messages.
- CRM for estimator and quote submissions.
- Attachment downloads and lead status management.
- Project portfolio and client project request management.
- Site tracker updates organized by construction phase.
- Applicant and CV management.
- Blog and news CRUD operations.
- Contact message tracking and resolution.

## Tech Stack

- **Backend:** PHP 8.3, Laravel 13
- **Database:** SQLite for testing, MySQL for production
- **Frontend:** Blade, Bootstrap 5, vanilla JavaScript
- **Authentication:** Laravel session authentication with role-based Laravel Gates
- **Email:** Brevo transactional email integration
- **Spam protection:** Google reCAPTCHA v3
- **File storage:** Laravel filesystem
- **Testing:** PHPUnit with `php artisan test`

## Application Workflow

```text
Visitor request → Validation → Admin review → Client or project workflow → Progress tracking
```

The application connects public forms to internal administration workflows instead of treating each feature as an isolated page.

## Requirements

- PHP 8.3+
- Composer
- Node.js and npm
- MySQL for the production-style local setup

## Installation

```bash
git clone https://github.com/Muhammed-abdo-host/Bonyaan_System.git
cd Bonyaan_System

composer install
cp .env.example .env
php artisan key:generate

npm install
```

Configure the database and required service credentials in `.env`, then run:

```bash
php artisan migrate
php artisan storage:link
php artisan serve
```

Build the frontend assets in a second terminal:

```bash
npm run dev
```

Open `http://127.0.0.1:8000` in your browser.

## Testing

Run the test suite with:

```bash
php artisan test
```

The project includes feature and unit tests covering the main application workflows.

## Demo Accounts

| Role | Email | Password |
| --- | --- | --- |
| Admin | `admin@bonyaan.test` | `password` |
| Client | `client@bonyaan.test` | `password` |

Demo data may be reset periodically. These accounts are intended for local demonstration only and must never be used in a deployed environment.

## Project Structure

```text
app/                 # Application logic, models, controllers, and policies
database/            # Migrations, seeders, and factories
resources/views/     # Blade templates
routes/              # Web and application routes
public/              # Public assets and uploaded file entry points
tests/               # Feature and unit tests
docs/screenshots/    # Application screenshots
```

## Security Notes

- Keep `.env` local and never commit secrets.
- Validate uploaded files and configure storage permissions carefully.
- Demo credentials are for local testing only.
- Production email, reCAPTCHA, and database credentials must be configured through environment variables.

## License

This project is available for educational and portfolio purposes.
