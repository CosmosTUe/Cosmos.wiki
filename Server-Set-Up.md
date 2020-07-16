## Instructions to prepare website


### 1. Setup MariaDB database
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
GRANT ALL PRIVILEGES ON cosmos_website_test.* TO cosmos_website_tester@localhost;
FLUSH PRIVILEGES;
exit
```

### 2. Clone the repository and setup website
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
pip install --upgrade pip
pip install -r requirements.txt
```

### 3. Finalize website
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

## Instructions to make website accessible
### 4. Copy all the server specific files to their respective directories
Copy the systemd service and socket
```
sudo cp server/cosmos-website.* /etc/systemd/system/
sudo systemctl daemon-reload
```
Copy sudoers file to give user permission to run service
```
sudo cp server/deployerperm /etc/sudoers.d/
```
Copy Nginx config file and enable it
```
sudo cp server/nginx-cosmosweb /etc/nginx/sites-available/
sudo ln -s /etc/nginx/sites-available/nginx-cosmosweb /etc/nginx/sites-enabled
sudo systemctl enable nginx
sudo systemctl start nginx
```

Copy the shell script that is used for automated git deployment
```
cp server/update.sh ..
```

Finally start the server 
```
sudo systemctl enable cosmos-website.socket
sudo systemctl start cosmos-website.socket
```
