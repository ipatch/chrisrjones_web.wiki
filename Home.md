<!-- boo -->

👉 [click me](https://github.com/ipatch/crj.com/wiki/chrisrjones.com-Notes) 👈

## Ruby Notes

### Preamble - Text Editor

> ⚠️ Try and remember to set your text editor to use 2 spaces instead of tabs, others will appreciate ❤️

> Something I regret is not properly setting my text editor to use spaces for the various rails projects I worked on (╯°□°）╯︵ ┻━┻

### Syntax Checking Ruby and erb files

To syntax a ruby file for syntax errors, ie. kind of known as linting a ruby file

```
ruby -c mr-fancy-42-file.rb
```

To syntax an embedded Ruby file, ie. an **erb** file commonly used with the rails templating engine

1. Install **rails-erb-check**

```
gem install rails-erb-check
```

To syntax a `mr-fancy-42-template-file.html.erb`

```
rails-erb-check mr-fancy-42-template-file.html.erb
```

## Working with [RubyGems](https://rubygems.org)

**gem** is the app for interacting with bundled ruby apps on a system.

To list locally installed gems on the system

```fish
gem list
```

Yet another way to show a list of locally installed gems

```fish
gem query --local
```

To install a gem

```fish
gem install rails
```

To update gems

```fish
gem update --system
```

To check a `Gemfile` for syntax errors

```
ruby -c Gemfile
```

To read documenation for a particular gem, ie. **rails** or **sinatra**

```
ri rails
```

To view documentation for installed RubyGems installed for paritcular version of Ruby installed on the sytem in a web browser

```
gem server
```

## Rails Notes
> rails defaults to the system encoding which is _UTF-8_ the majority of the time.

> Make sure all databases have been created before trying to deploy a rails app.

```fish
rake db:create:all
```

To create a project without a test suite

```
rails new _project_name_ -T
```

To delete a model

```
rails destroy model _model_name_
```

To run all the migrations for the DB

```fish
rake db:migrate
```

To show the status of the migrations, ie. whether they have been applied or not
```fish
rake db:migrate:status
```

To rollback one migration

```fish
rake db:rollback
```

To clear the contents of the DB

```fish
rake db:reset
```

## Working with PostgreSQL

### Installation

To install postgres suite of tools on Debian

```fish
apt-get install postgresql-client postgresql postgresql-contrib
sudo -u postgres psql
ALTER USER postgres PASSWORD 'mrFancyPantsPassword';
```

Then proceed to create a user role who can create, edit, and drop databases in psql.

```fish
CREATE USER [mrFancyPantsUser] WITH PASSWORD 'mrFancyPantsPassword';
ALTER USER [mr_fancy_pants_user] CREATEDB; 
```

### Definitions

* foreign key - a table column whose values reference rows in another table
* index - a data structure on a table to increase lookup speed
* schema - the structure definition of a database, i.e. tables columns and indexes of DB

### psql

To create a role within the database

```sql
CREATE USER [mrFancyPantsUser] WITH PASSWORD 'mrFancyPantsPassword';
```

To list all the postgres roles on the system

```sql
\du
```

To create a database

```sql
create database [mr_fancy_pants_database];
```

To allow an existing postgres user be able to create databases

```sql
ALTER USER [mr_fancy_pants_user] CREATEDB;
```

To allow an existing postgres user be able to drop databases

```sql
ALTER USER [mr_fancy_pants_user] SUPERUSER;
```

To create a Postgres database

```fish
createdb <database_name>
```

To create a Postgres database using the **psql** monitor

```sql
create database mr_fancy_pants;
```

To create a new DB user for postgres

```fish
sudo -u postgres createuser <user_name>
createuser --interactive
```

To set a database password for a user in Postgres database

```
su - postgres
psql
alter user <user_name> with password ‘my_secret_password’;
```

🚨 The preferred way to change a password for a database user

```sql
\password
```

To create a database w/ a user having all privileges on the DB.

```fish
su - postgres
psql
grant all privileges on database <database_name> to <userName>;
\q
```

To dump a postgres database to a `.sql` file

```fish
pg_dump <dbname> > <fileName.sql>
```

> Need to be logged in as `postgres` user to make this happen.

To import a `.sql` file into a postgres database, [see 🙈](https://stackoverflow.com/a/3395721/708807)

To create a postgres DB user

```fish
sudo -u postgres createuser <userName>
```

### Postgres troubleshooting

_psql: FATAL:  Peer authentication failed for user_  [see 🙈](https://stackoverflow.com/a/21889759/708807)

## MySQL Notes

To show databases

```sql
mysql> show databases;
```

To create a database

```sql
mysql> create database <db_name>;
```

To delete a database

```sql
mysql> drop database <db_name>;
```

To create a username for the newly created DB

```sql
mysql> grant all privileges on <db_name>.* to ‘username’@ ‘localhost’ identified by ‘password’;
```

To show permissions for a MySQL user

```sql
mysql> show grants for ‘username’@ ‘localhost’;
```

To show the structure of a table

```sql
mysql> show fields from users;
```

MySQL socket location on a Debian system

```fish
/var/run/mysqld/mysqld.sock
```

## Useful Links
- [meetup - RubyFTW](https://www.meetup.com/RubyFTW-Fort-Worth-Ruby-User-Group/)
- [YouTube - rails to phoenix](https://www.youtube.com/watch?v=OxhTQdcieQE)
- [reddit - rails](https://www.reddit.com/r/rails/)
- [rubytapas - sreencasts 📹](https://www.rubytapas.com/)
- [haml2erb - convert haml to erb](https://haml2erb.org)
- [treehouse - creating SEO friendly URLs](http://blog.teamtreehouse.com/creating-vanity-urls-in-rails)
- [running CLI commands from within Ruby](https://blog.bigbinary.com/2012/10/18/backtick-system-exec-in-ruby.html)
- [rubular - Ruby Regular Expression Editor](http://www.rubular.com/)
### Documentation
- [Official Ruby Documentation](http://ruby-doc.org/)
### marketplace platforms
- [baserails.com - marketplace tutorial](https://www.baserails.com/marketplace)
### Deploy
- [DigitalOcean - deploying a rails app](https://www.digitalocean.com/community/tutorials/deploying-a-rails-app-on-ubuntu-14-04-with-capistrano-nginx-and-puma)
- [StackOverflow - capistrano - prevent echoing of passwords](https://stackoverflow.com/questions/33665180/how-to-prevent-capistrano-from-displaying-password-when-deploying)

