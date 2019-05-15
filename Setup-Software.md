# Use these instructions to setup a Library Line of your own.

## Software Setup

1. Make sure your Raspberry pi is up to date.
```
$ sudo apt-get update
$ sudo apt-get upgrade
```
2. Install the following programs on your raspberry pi using apt-get:<br>
   a. python3<br>
   b. python3-pip<br>
   c. git<br>
   d. postgresql server<br> 
   e. Vim

```
$ sudo apt-get install python3 python3-pip git-core postgresql postgresql-contrib postgresql-server-dev-9.6 vim
```

3. Install the following programs using pip:<br>
   a. Django<br>
   b. Raspberry Pi GPIO<br>
   c. Pad4Pi (Used for button matrix)<br>
   d. Postgresql connector

```
$ sudo pip3 install django RPi.GPIO psycopg2-binary pad4pi
```

4. Run the following commands:
```
$ sudo update-rc.d postgresql enable
$ sudo service postgresql start
```

5. Create a directory in root to save all library line files. Give permission to everyone.

```
$ sudo mkdir /LibraryLine
$ cd /LibraryLine
$ sudo chmod 777 /LibraryLine
```

6. Clone the git repo into the folder.
```
$ git clone https://github.com/kentonlibrary/libraryLine.git
$ cd libraryLine
$ mv dial_settings_template.py settings.py
```

7. Create a Postresql database user.
```
sudo su postgres
```

8. Create the new database.
```
$ createdb -O postgres phone
```
Import the initial database then return to pi user.
```
$ psql phone < initialPhone.pgsql
$ psql -d phone
# \password postgres
```
set postgres password

```
# \q
$ exit
```

9. Set the username and password in the settings file.
```
vim settings.py
```
Set the dbusername = postgres and dbpassword variables.
Set the jasperURL variable to your reporting server URL.
Set location to the name of the location you want reported to the reports server.

10. In Django settings, set a SECRET_KEY variable.  Located at library_line/settings.py
[SECRET KEY GENERATOR](https://www.miniwebtool.com/django-secret-key-generator/)
Set User to postgres and password.

11.  Run database migrations.
```
$ python3 manage.py migrate
```

12. Add dial.py and Django to startup.
```
$ crontab -e
```
Add the following to the bottom of the file then save.
```
@reboot sudo /LibraryLine/libraryLine/startupPhone.sh
@reboot sudo /LibraryLine/libraryLine/startupDjango.sh
```

13. Have the Raspberry Pi auto login<br>
    a. Type sudo raspi-config
    b. Select "3 Boot Options"
    c. Select "B1 Desktop / CLI"
    d. Select "B2 Console Autologin"
    e. Select "Finished"
    f. Do not reboot.

14. Set permissions.
```
chmod +x startupDjango.sh 
chmod +x startupPhone.sh 
```

15. Set the default audio card in alsa.<br>
Find your desired card using
```
$ cat /proc/asound/cards
```
then create /etc/asound.conf with the following contents:
```
defaults.pcm.card 1
defaults.ctl.card 1
```