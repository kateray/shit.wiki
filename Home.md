Download heroku database 

$ heroku pg:backups:capture
$ heroku pg:backups:download
$ pg_restore --verbose --clean --no-acl --no-owner -h localhost -U myuser -d mydb latest.dump

Create pg db
$ psql
$ CREATE DATABASE mydb;
$ \q