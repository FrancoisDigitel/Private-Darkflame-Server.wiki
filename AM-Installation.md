_NOTE: I recommend running this on a different server if possible so that user sign-up and character retrieval is always available regardless of server status. (Server, database and acount manager are all separate intances)_

## AM Installation

Move to `cd /home/ubuntu`

## Downloade the Repository from Github

`git cone https://github.com/FrancoisDigitel/Private-Darkflame-Account-Manager`

## Installing Requirements

Change File permissions 

`chmod +x requirements.txt`

Run requirements.txt

`./requirements.txt`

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