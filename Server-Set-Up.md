## Instructions

### 1. Clone the repository and setup website
```
git clone git@github.com:bcvandendool/Cosmos.git
cd Cosmos
```
Create virtual environment
```
python3 -m venv .venv
source .venv/bin/activate
```
Update pip and install python requirements
```
pip3 install --upgrade pip
pip3 install -r requirements.txt
```

### 2. Setup MariaDB database
Install the necessary packages
```
sudo apt-get install mariadb-server libmariadbclient-dev
sudo mysql_secure_installation
```
This will install and start the database

Create database and user
Make sure to change name/username/password for production
Remember to end all commands at an SQL prompt with a semicolon.
```
sudo mysql -u root -p
CREATE DATABASE cosmos_website_test CHARACTER SET UTF8;
CREATE USER cosmos_website_tester@localhost IDENTIFIED BY '2020123';
GRANT ALL PRIVILEGES ON cosmos_website_test.* TO myprojectuser@localhost;
FLUSH PRIVILEGES;
exit
```
Change your credentials in the `secret_settings.py` file accordingly

Create and apply migrations to the database, this sets up the initial database structure.
```
python manage.py makemigrations
python manage.py migrate
```
Create an admin user
```
python manage.py createsuperuser
```
Check if setting up the database worked
```
python manage.py runserver 0.0.0.0:8000
```
