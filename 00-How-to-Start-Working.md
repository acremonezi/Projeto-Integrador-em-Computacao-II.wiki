# 01 - How to start working

1. Clone git repository.

2. Inside **django_project** run:
    1. `python3 -m venv venv`
    1. `source venv/bin/activate`
    3. `pip install -r requirements.txt`

2. Start Developing:
    1. Startup MySQL: `docker-compose -f docker-compose-mysql.yml up -d`
    1. Run Django Dev Server: `python3 manage.py runserver`
