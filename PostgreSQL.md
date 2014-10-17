### Installation

Source => [Installation Guide](https://help.ubuntu.com/community/PostgreSQL)

### Define OpenDAS User

    sudo su postgres
    psql
    CREATE USER opendas WITH PASSWORD 'opendas';
    CREATE DATABASE opendas;
    GRANT ALL PRIVILEGES ON DATABASE opendas to opendas;
    ALTER ROLE opendas WITH CREATEDB;
    \q