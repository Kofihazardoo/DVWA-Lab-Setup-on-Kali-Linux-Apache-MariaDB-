DVWA Lab Setup on Kali Linux (Apache + MariaDB)

1\. Update Kali and verify platform

bash

\# Update package index

sudo apt update



\# Confirm this is Kali rolling (for documentation)

cat /etc/os-release

\# Expect: ID=kali, VERSION\_CODENAME=kali-rolling

2\. Install DVWA from Kali repositories

bash

\# Install DVWA and required PHP/Apache packages

sudo apt install dvwa

This pulls the dvwa package plus appropriate PHP 8.x and Apache modules maintained for Kali.youtubekali

3\. Enable and start Apache + MariaDB

bash

\# Enable at boot and start now

sudo systemctl enable --now apache2 mariadb



\# Verify services are running

systemctl status apache2

systemctl status mariadb

4\. Expose DVWA under the web root

Kali’s dvwa package installs the app under /usr/share/dvwa, so create a symlink into Apache’s document root:

bash

\# Confirm DVWA install path

ls /usr/share/dvwa



\# Link into /var/www/html as /dvwa

sudo ln -s /usr/share/dvwa /var/www/html/dvwa



\# Verify link

ls -l /var/www/html



\# Expect: dvwa -> /usr/share/dvwa

5\. Configure PHP for DVWA

DVWA requires some relaxed PHP settings for training use. Update Apache’s PHP configuration:

bash

\# Edit Apache’s PHP 8.4 config

sudo nano /etc/php/8.4/apache2/php.ini

Set or ensure these values:

text

display\_errors = On

display\_startup\_errors = On

allow\_url\_fopen = On

allow\_url\_include = On

Save and restart Apache:

bash

sudo systemctl restart apache2

6\. Create DVWA database and dedicated DB user

DVWA’s README recommends not using MariaDB root on modern setups; instead use a dedicated dvwa user.github+1

bash

\# Enter MariaDB shell as root (via sudo)

sudo mysql

In the MariaDB prompt:

sql

CREATE DATABASE IF NOT EXISTS dvwa;

CREATE USER IF NOT EXISTS 'dvwa'@'localhost' IDENTIFIED BY 'p@ssw0rd';

GRANT ALL PRIVILEGES ON dvwa.\* TO 'dvwa'@'localhost';

FLUSH PRIVILEGES;

EXIT;

7\. Configure DVWA to use the dvwa user

Edit DVWA’s main config file:

bash

cd /usr/share/dvwa/config

sudo nano config.inc.php

Set the database block to match the MariaDB user you just created:

php

$\_DVWA = array();

$\_DVWA\[ 'db\_server' ]   = getenv('DB\_SERVER') ?: '127.0.0.1';

$\_DVWA\[ 'db\_database' ] = 'dvwa';

$\_DVWA\[ 'db\_user' ]     = 'dvwa';

$\_DVWA\[ 'db\_password' ] = 'p@ssw0rd';

$\_DVWA\[ 'db\_port']      = '3306';

Restart Apache to pick up any changes:

bash

sudo systemctl restart apache2

8\. Run DVWA setup in the browser

In the Kali GUI browser:

1\.	Navigate to:

text

http://127.0.0.1/dvwa/setup.php

2\.	On the Database Setup page, click Create / Reset Database.

This initializes the dvwa schema and tables using the credentials configured above.github+1

3\.	When the page reloads with all checks in green, go to the login page and sign in with DVWA’s default app credentials:

o	Username: 

o	Password: 





