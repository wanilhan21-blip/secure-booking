# Secure Booking System

A secure microservice-style web application built with **Django**, implementing
security controls aligned with the **OWASP Top 10**, **OWASP ASVS**, and the
**Manual Code Review Checklist** for the Secure Software Development course.

## Project description
A booking management system with user registration/login, Role-Based Access
Control (Admin vs Normal user), a secure booking CRUD module, a user profile
page with avatar upload, and an admin audit log of security events.

## Installation steps
```bash
# 1. Clone and enter the project
git clone <your-repo-url>
cd secure-booking

# 2. Create and activate a virtual environment
python3 -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Create your .env from the template and add a secret key
cp .env.example .env            # then edit SECRET_KEY

# 5. Set up the database
python manage.py migrate

# 6. (Optional) create an admin account
python manage.py createsuperuser

# 7. Run
python manage.py runserver
```
Open http://127.0.0.1:8000

## Demo accounts (development data)
| Role        | Username | Password        |
|-------------|----------|-----------------|
| Admin       | admin    | AdminPass2026!  |
| Normal user | alice    | AlicePass2026!  |

## Security features summary
| # | Control | How it's implemented |
|---|---------|----------------------|
| 1 | Input Validation | Django forms + ModelForms, regex whitelist on username, ORM (parameterised queries) prevents SQLi |
| 2 | Authentication & Session | Django auth, Argon2 hashing, password validators (min 10 chars, not common/numeric), 30-min session timeout, CSRF on all POSTs |
| 3 | Access Control | `@login_required`, `@admin_required` (RBAC), owner-scoped queries prevent IDOR |
| 4 | Error Handling | Custom 400/403/404/500 pages, DEBUG off by default, no stack traces |
| 5 | Sensitive Data | Argon2 password hashing, secrets in `.env`, no credentials in logs |
| 6 | File Upload | MIME + extension whitelist, 2 MB size limit, UUID rename, stored outside web root |
| 7 | Configuration | `.env` for secrets, DEBUG/ALLOWED_HOSTS from env, secure-cookie flag for production |
| 8 | Logging & Monitoring | Security log file + AuditLog table (failed logins, admin actions); no sensitive data logged |
| 9 | Dependency Mgmt | Pinned `requirements.txt`; scan with `pip-audit` / Snyk |
| 10 | Output Encoding | Django template auto-escaping prevents XSS |

## How to run the app
After `runserver`, register a new account or log in with a demo account.
Normal users manage their own bookings; admins additionally see **All bookings**
and the **Audit log**.

## Dependencies
See `requirements.txt` (Django, argon2-cffi, python-dotenv, Pillow).

## Repository structure
```
secure-booking/
├── config/          # settings, urls, custom error views
├── accounts/        # custom user, RBAC, auth, audit log
├── bookings/        # booking CRUD module
├── templates/       # HTML (auto-escaped)
├── logs/            # security.log (gitignored)
├── .env.example     # config template (no real secrets)
├── requirements.txt
└── manage.py
```
