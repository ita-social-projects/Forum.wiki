# Setting Up a Local Server  on Port 8000
**### ps Global Variables in the Project, Example Filling, Resolve Conflicts by Adjusting Settings**
**# For Production, Use Complex Names**

1. Install the required dependencies:
    ```bash
    pip install -r requirements.txt
    ```
### Create the Database

1. Open your PostgreSQL database management tool or use the command line.

2. Create a new database with the following details:
   - **Database Name (PG_DB):** `forum`
   - **Database User (PG_USER):** `postgres`
   - **Database Password (PG_PASSWORD):** `postgres`

   Example SQL command using `psql`:
   ```sql
   CREATE DATABASE forum;
   CREATE USER postgres WITH PASSWORD 'postgres';
   ALTER ROLE postgres SET client_encoding TO 'utf8';
   ALTER ROLE postgres SET default_transaction_isolation TO 'read committed';
   ALTER ROLE postgres SET timezone TO 'UTC';
   ALTER USER postgres CREATEDB;
   GRANT ALL PRIVILEGES ON DATABASE forum TO postgres;


3. Rename `sample.env` to `.env`.

### Setup .env

```dotenv
# Database Details
SECRET_KEY=1111
PG_DB=forum
PG_USER=postgres
PG_PASSWORD=postgres
DB_HOST=localhost
DB_PORT=5432

# SMTP
EMAIL_BACKEND=django.core.mail.backends.smtp.EmailBackend
EMAIL_HOST=someuser@gmail.com
EMAIL_PORT=587
EMAIL_USE_TLS=1
EMAIL_HOST_USER=test@test.com
EMAIL_HOST_PASSWORD=test-password

# Origin hostnames allowed to make cross-site HTTP requests
CORS_ORIGIN_WHITELIST=

PGADMIN_DEFAULT_PASSWORD=1
PGADMIN_DEFAULT_EMAIL=admin@admin.com

DEBUG=True
ENGINE= # docker-compose.dev.yml

POSTGRES_DB=forumv2

# Additional Configuration
ALLOWED_ENV_HOST=localhost
EMAIL_USE_TLS=1

```

4.
```bash
python manage.py makemigrations
```
5.
```bash
python manage.py migrate```
6.
```bash
python manage.py runserver
```




