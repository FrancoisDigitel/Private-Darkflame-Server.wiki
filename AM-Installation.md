_NOTE: I recommend running this on a different server if possible so that user sign up and character retrieval is always available regardless of server status._

# Installing Requirements

`sudo apt install bcrypt==3.2.0 cffi==1.14.6 click==8.0.1 colorama==0.4.4 dominate==2.6.0 Flask==2.0.1 Flask-Bootstrap==3.3.7.1 Flask-Login==0.5.0 Flask-SQLAlchemy==2.5.1 greenlet==1.1.0 itsdangerous==2.0.1 Jinja2==3.0.1 MarkupSafe==2.0.1 pycparser==2.20 PyMySQL==1.0.2 six==1.16.0 SQLAlchemy==1.4.22 visitor==0.1.3 Werkzeug==2.0.1`

Downloade the Repository from Github

Create `credentials.py` with the following inside.
```py
# credentials.py

# Make sure this is a long random string
SECRET_KEY = 'long-random-string'

# Replace instances of <> with the database credentials
DB_URL = 'mysql+pymysql://<mysql-user>:<mysql-password>@<mysql-host>/<mysql-database>'
```
* Create `resources.py`
```py
# resources.py

# Path to the logo image to display on the application
LOGO = 'logo/logo.png'

# Path to the privacy policy users have to agree to
PRIVACY_POLICY = 'policy/Privacy Policy.pdf'

# Path to the terms of use users have to agree to
TERMS_OF_USE = 'policy/Terms of Use.pdf'
```
* Run the application
```sh
# Run the python application, with a given port number
flask run --port 80
# or simply
python app.py
```

## Available Endpoints

There are several available endpoints that are useful to users.
- `/login`: Login as an Admin and create CD keys.
- `/activate`: Create a new account as a non-admin user. You will require a CD key (which is provided by the admin).