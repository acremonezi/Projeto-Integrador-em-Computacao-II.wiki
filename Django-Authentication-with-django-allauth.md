# 01 - Django Authentication with django-allauth

1. Edit **./config/Settings.py**
    1. Follow Steps here: https://django-allauth.readthedocs.io/en/latest/installation.html
    2. If you did not want to setup SMTP server add the following line:
        1. `EMAIL_BACKEND = 'django.core.mail.backends.console.EmailBackend'`
    3. Copy Templates
        1. Copy the directories `account`, `openid` and `socialaccount` from `./venv/lib64/python3.9/site-packages/allauth/templates/` to `./templates/`

# 01.1 - SendGrid Setup with django-sendgrid-v5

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