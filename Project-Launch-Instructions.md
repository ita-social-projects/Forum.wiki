# Setting Up a Local Server  on Port 8000

_**PS. Global Variables in the Project, Example Filling, Resolve Conflicts by Adjusting Settings.**_
_**For Production, Use Complex Names.**_

## 1. Install the required dependencies:

```bash
pip install -r requirements.txt
```
ps. If error psycopg2==2.9.6 used psycopg2-binary==2.9.6

## 2. Create the Database

* Open your PostgreSQL database management tool or use the command line.

* Create a new database with the following details:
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


## 3. Copy and rename `sample.env` to `.env`.

``` Setup .env
# Database Details
SECRET_KEY=key ...# During the project implementation, replace it with a sophisticated data hashing mechanism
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
EMAIL_HOST_PASSWORD=test-password # During the project implementation, replace it with a sophisticated data hashing mechanism

# Origin hostnames allowed to make cross-site HTTP requests
CORS_ORIGIN_WHITELIST=sample filling =>"http://localhost:8080"

PGADMIN_DEFAULT_PASSWORD=key ... # During the project implementation, replace it with a sophisticated data hashing mechanism
PGADMIN_DEFAULT_EMAIL=admin@admin.com

DEBUG=True or False
ENGINE= # docker-compose.dev.yml

POSTGRES_DB=forum

# Additional Configuration
ALLOWED_ENV_HOST=sample filling =>"http://localhost:8080"

REDIS_URL= sample filling =>  redis://localhost:6379/0 #local

#ReCAPTCHA
RECAPTCHA_V2_PRIVATE_KEY=key ... # During the project implementation, replace it with actual key from Google
RECAPTCHA_URL="https://www.google.com/recaptcha/api/siteverify"
```

## 4. Run Local Server 
 ```bash
python manage.py makemigrations
python manage.py migrate
python manage.py runserver
```
# Setting Up a FrontEnd Local Server  on Port 8080

## 1. Install the required dependencies to start in the FrontEnd folder:

```bash
$ sudo apt update
$ sudo apt install nodejs
$ npm install -g react-scripts
$ sudo apt install npm
```

For MacOS
```bash
$ brew update
$ brew install node
$ npm install -g react-scripts
```

## 2. Copy and rename `FrontEnd/sample.env` to `.env`.:
```.env
REACT_APP_BASE_API_URL=http://localhost:8000
REACT_APP_PUBLIC_URL=http://localhost:8080

REACT_APP_RECAPTCHA_V2_SITE_KEY=key ... # During the project implementation, replace it with actual key from Google
```
## 3. Run FrontEnd Server in port 8080:

```bash 
PORT=8080 npm start
or
PORT=8080 npm restart
```

**PS. If port 8080 is busy, you must select another port and change the line in the file forum/settings.py at:**

``` settings.py
82 CORS_ALLOWED_ORIGINS = [
83    "http://localhost:8080",
84    "http://127.0.0.1",
85    "http://0.0.0.0",
]
```
**Also, add the settings.py file to the gitignore list.**

## 4. Version REACT control in the package.json file. To rebuild the project, run npm install

``` bash
 npm install
```





