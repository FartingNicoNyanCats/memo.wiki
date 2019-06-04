[Manuel de Clear](https://clear.gitbook.io)


### Rappel
[Postgresl Setup](https://wiki.archlinux.org/index.php/PostgreSQL)

#### Installation  

sudo -iu postgres

#### Initialisation  

initdb --locale fr_FR.UTF-8 -E UTF8 -D '/var/lib/postgres/data'

#### lancement de Postgresql

systemctl start postgresql.service

sudo -iu postgres

createuser --interactive
> test_pg_user

createdb test_database




# PostGis memo
Install :  
https://wiki.archlinux.org/index.php/PostGIS  
https://stackoverflow.com/questions/24981784/how-do-i-add-postgis-to-postgresql-pgadmin  

Usage simple demo :
https://www.vertabelo.com/blog/technical-articles/getting-started-with-postgis-your-first-steps-with-the-geography-data-type

détail techniques
https://blog.developpez.com/sqlpro/p9414/langage-sql-norme/sql_et_systeme_d_information_geographiqu

>pacamn -S  postgis

in psql
>CREATE EXTENSION postgis;
CREATE EXTENSION postgis_topology;

GEOMETRY type pour géometrie plane

GEOGRAPHY type pour géométire spaciale.


[https://www.data.gouv.fr/fr/reference](Data)





