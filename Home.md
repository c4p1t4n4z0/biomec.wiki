# Welcome to the biomec wiki para insalar en Linux!

# 1. Instalar postgresql, en modo terminal e interfaz 
La documentaciòn se encuentra en la pagina oficial de Postgres
    https://www.postgresql.org/download/
### Modo en la termial

### Create the file repository configuration:
    sudo sh -c 'echo "deb http://apt.postgresql.org/pub/repos/apt $(lsb_release -cs)-pgdg main" > /etc/apt/sources.list.d/pgdg.list'

### Import the repository signing key:
    wget --quiet -O - https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo apt-key add -

### Update the package lists:
    sudo apt-get update

### Install the latest version of PostgreSQL.
If you want a specific version, use 'postgresql-12' or similar instead of 'postgresql', la version que voy a instalar es la 13:

    sudo apt-get -y install postgresql-13

### Iniciar servidor de postgres:
    sudo service postgresql start
 
### El usuario: -u postgres , el nombre de la base de datos: psql. Por defecto no tiene contraseña 
    sudo -u postgres psql

### Asignar contraseña al usuario:
    postgres-# alter user postgres whit password 'contraseña'

# 2. How to install virtualenv:

### Install **pip** first

    sudo apt-get install python3-pip

### Then install **virtualenv** using pip3

    sudo pip3 install virtualenv 

### Now create a virtual environment 

    virtualenv venv 

>you can use any name insted of **venv**

### You can also use a Python interpreter of your choice

    virtualenv -p /usr/bin/python2.7 venv
  
### Active your virtual environment:    
    
    source venv/bin/activate
    
### Using fish shell:    
    
    source venv/bin/activate.fish

### To deactivate:

    deactivate

### Create virtualenv using Python3
    virtualenv -p python3 myenv

### Instead of using virtualenv you can use this command in Python3
    python3 -m venv myenv

# 3. Python3 Connect PostgreSQL With Psycopg2 
## Install Psycopg2

To install Psycopg2 on Ubuntu, make sure you have installed libpq-dev package:
### `sudo apt-get install libpq-dev`

### Install Psycopg2 by Python pip
This will install the Python3 version of pip command: pip3. Then you can install Psycopg2 using pip3:
### `sudo pip3 install Psycopg2`