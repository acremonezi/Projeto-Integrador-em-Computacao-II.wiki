# 01 - Django Project Start up

0. Clone github repository, create the following directories to organize the project:
    1. **django_project** - For Django project folder.
    2. **devops** - For docker deployment.
    3. **...**

1. Create **Virtual Environment**
    1. `python3 -m venv venv`

2. Activate **Virtual Environment**:
    1. `source venv/bin/activate`

3.  Install **Django Library**:
    1.  `pip install django pillow django-allauth gunicorn`
    2.  `pip freeze > requirements.txt`

4. Create **Django Base Project**: Name = **config**
    1. `django-admin startproject config .`

5. Edit **./config/Settings.py**
    1. `LANGUAGE_CODE = 'pt-BR'`
    2. `TIME_ZONE = 'America/Sao_Paulo'`
    4. `import os`
    5. Add on TEMPLATES = `'DIRS': [os.path.join(BASE_DIR, 'templates')],`
    6. Create directory: `./templates`
    7. `ALLOWED_HOSTS = ['*']`


------------------------


# 02 - Django Authentication with django-allauth

1. Edit **./config/Settings.py**
    1. Follow Steps here: https://django-allauth.readthedocs.io/en/latest/installation.html
    2. If you did not want to setup SMTP server add the following line:
        1. `EMAIL_BACKEND = 'django.core.mail.backends.console.EmailBackend'`
    3. Copy Templates
        1. Copy the directories `account`, `openid` and `socialaccount` from `./venv/lib64/python3.9/site-packages/allauth/templates/` to `./templates/`

# 02.1 - SendGrid Setup with django-sendgrid-v5

1. Edit **./config/Settings.py**
    1. Follow Steps here: https://pypi.org/project/django-sendgrid-v5/
    2. `pip install django-sendgrid-v5`
    3. `pip install django-dotenv`
    4. Create a `./.env` file with `SENDGRID_API_KEY=XXXXXXXXXXXXXXXXXXXX`
    5. ```
       # SendGrid SMTP Setup
       EMAIL_BACKEND = "sendgrid_backend.SendgridBackend"
       SENDGRID_API_KEY = os.environ.get("SENDGRID_API_KEY")
       SENDGRID_SANDBOX_MODE_IN_DEBUG = False
       SENDGRID_ECHO_TO_STDOUT = True
       DEFAULT_FROM_EMAIL = 'noreply@vulcanet.com.br'
       MAIL_FROM_NAME = 'VulcaNet'
       ```



------------------------------


# 03 - Create **DB**:
1. During development we will use **SQLite3** and after finish it, we will migrate it to **MySQL**.
    1. `python3 manage.py makemigrations`
    2. `python3 manage.py migrate`


------------------------------


# 04 - Crate SuperUser:
1. Run the following command (do not forget to remain inside the venv)
    1. `python3 manage.py createsuperuser`


------------------------------


# 05 - Run Development Server:
1. Run the following command (do not forget to remain inside the venv)
    1. `python3 manage.py runserver`

