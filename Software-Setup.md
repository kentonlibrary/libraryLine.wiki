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
   d. psycopg2<br>

```
$ sudo apt-get install python3
$ sudo apt-get install python3-pip
$ sudo apt-get install git-core
$ sudo apt-get install postgresql postgresql-contrib
$ sudo apt-get install python-distribute python-dev
$ sudo apt-get install postgresql-server-dev-9.6 
```

3. Install the following programs using pip:<br>
   a. Django<br>
   b. Raspberry Pi GPIO
   c. Upgrade setup tools
```
$ sudo pip3 install django
$ sudo pip3 install RPi.GPIO
$ sudo pip3 install psycopg2-binary
$ sudo pip3 install pad4pi
```

4. Run the following commands:
```
$ sudo update-rc.d postgresql enable
$ sudo service postgresql start
$ mv dial_settings_template.py settings.py
```

5. Create a directory in root to save all library line files. Give permission to everyone.

```
$ sudo mkdir /LibraryLine
$ cd /LibraryLine
$ chmod 777 /LibraryLine
```

6. Clone the git repo into the folder
```
$ git clone https://github.com/kentonlibrary/libraryLine.git
$ cd libraryLine
```