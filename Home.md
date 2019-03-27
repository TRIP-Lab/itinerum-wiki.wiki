Welcome to the Itinerum wiki!

## Getting Started with Itinerum
It is recommended to create a single shared virtualenv for the Itinerum APIs with [virtualenv-wrapper](http://virtualenvwrapper.readthedocs.io), which makes virtualenvs friendlier to user. In the examples that follow, a virtualenv name of `itapi` will be used.

### Itinerum Stack
#### APIs
1. https://github.com/TRIP-Lab/itinerum-admin
2. https://github.com/TRIP-Lab/itinerum-dashboard-api (to be added)
3. https://github.com/TRIP-Lab/itinerum-mobile-api
#### Front-end
1. https://github.com/TRIP-Lab/itinerum-dashboard

### Setup
1. Python dependencies for all API repos can be installed with the following one-liner:
   ```bash
   (itapi) $ pip install -r requirements.txt
   ```
2. Create the development PostgreSQL database named `itinerum_dev` with:
   ```bash
   $ createdb itinerum_dev
   ```
   The database schemas are handled by Alembic via flask-migrate with its configuration found in the `migrations`      directory. After creating the database needed for development (`itinerum_dev`), testing (`itinerum_test`) , or    production (`itinerum`), apply the current migration version:
   ```bash
   $ (itapi) python manage.py db upgrade
   ```
3. With a database created and environment variables configured, a new migration version must be generated and applied with:
   ```bash
   (itapi) $ python manage.py db migrate
   (itapi) $ python manage.py db upgrade
   ```
   This repository can then be pulled to the database managing servers for updating remote databases.