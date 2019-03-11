[Manuel de Clear](https://clear.gitbook.io)


### Rappel
[Postgresl Setip](https://wiki.archlinux.org/index.php/PostgreSQL)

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



