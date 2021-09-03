## Virtual environment

Before getting started, you need python virtual environment for project development.

In case that you don't have your own virtual environment

1. Install `virtualenv`
  ```
  $ python3 -m pip install virtualenv
  ```
2. Create your virtual environment
  ```
  $ virtualenv venv
  ```
3. Activate your virtual environment
  ```
  $ source venv/bin/activate
  ```
4. If you want to deactivate your virtual environment
  ```
  (venv) $ deactivate
  ```

## Initialize the project

After you get virtual environment for this project, do this following procedure.

1. Install required module in your virtual environment
  ```
  (venv) $ pip install -r requirements.txt
  ```
2. Initialize database
  ```
  (venv) $ python manage.py migrate
  ```
3. Load initial data
  ```
  (venv) $ python manage.py loaddata questions
  ```


