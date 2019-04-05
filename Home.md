👉 [click me](https://github.com/ipatch/crj.com/wiki/chrisrjones.com-Notes) 👈 for a good time _chrisrjones_rails_ related notes.

<a id="contents"></a>

## Contents

- [Ruby Notes](#ruby-notes)
- [Preamble > Text Editor](#preamble)
- [Syntax checking a Ruby file `.rb`](#linting-ruby-file)
- [Working with RubyGems](#working-with-rubygems)
- [Rails Notes](#rails-notes)
- [Working with Postgresql](#working-with-postgresql)

<a id="ruby-notes"></a>

## Ruby Notes

<a id="preamble"></a>

### Preamble > Text Editor

> A big regret I have is not properly setting my text editor to use spaces for the various rails projects I worked on (╯°□°）╯︵ ┻━┻ ...that said, remember to set your text editor to use 2 _two_ spaces instead of tabs, others will appreciate ❤️

<a id="ruby-style-guidelines"></a>

### Ruby Style Guidelines

According to the Rubocop [README](https://github.com/rubocop-hq/ruby-style-guide#strings) single quotes are preferred over double quotes unless string interoplation is required.

<a id="linting-ruby-file"></a>

### Syntax Checking Ruby and erb files

To lint a ruby file for syntax errors, ie. kind of known as linting a ruby file

```shell
ruby -c /path/to/mr-fancy-42-file.rb
```

To syntax check an embedded Ruby file, ie. an **erb** file, commonly used with the rails templating engine

1. Install **rails-erb-check**

```shell
gem install rails-erb-check
```

To syntax check an **erb** `mr-fancy-42-template-file.html.erb`

```shell
rails-erb-check mr-fancy-42-template-file.html.erb
```

<a id="working-with-rubygems"></a>

## Working with [RubyGems](https://rubygems.org)

A **gem** is an app for interfacing with ruby gems, ie. packaged ruby apps from [RubyGems](http://rubygems.org)

To list locally installed gems on the system

```shell
gem list
```

Yet another way to show a list of locally installed gems

```shell
gem query --local
```

To install a gem

```shell
gem install rails
```

To update gems

```shell
gem update --system
```

To check a `Gemfile` for syntax errors as stated above

```shell
ruby -c Gemfile
```

To read documenation for a particular gem, ie. **rails** or **sinatra**

```shell
ri rails
```

To view documentation for a particular version of an installed gem on the sytem in a web browser

```shell
gem server
```

To print a list of all available versions of a ruby gem ie. downloadable version from rubygems.org

```shell
gem list [GEM_NAME] -ra
```

<a id="rails-notes"></a>

## Rails Notes

- rails defaults to the system encoding which is _UTF-8_ the majority of the time.
- Generally it's a good idea to check and make sure databases have been created before trying to deploy a rails app.

```shell
rake db:create:all
```

To create a rails project without a test suite

```shell
rails new [project_name] -T
```

To delete a model

```shell
rails destroy model [model_name]
```

To run all the migrations for the DB

```shell
rake db:migrate
```

To show the status of the migrations, ie. whether they have been applied or not

```shell
rake db:migrate:status
```

To rollback one migration

```shell
rake db:rollback
```

To clear the contents of the DB

```shell
rake db:reset
```

<a id="working-with-postgresql"></a>

## Working with PostgreSQL

<a id="postgresql-installation"></a>

### Installation

To install postgres suite of tools on Debian

```shell
apt-get install postgresql-client postgresql postgresql-contrib
sudo -u postgres psql
ALTER USER postgres PASSWORD 'mrFancyPantsPassword';
```

Then proceed to create a user role who can create, edit, and drop databases in psql.

```sql
CREATE USER [mrFancyPantsUser] WITH PASSWORD 'mrFancyPantsPassword';
ALTER USER [mr_fancy_pants_user] CREATEDB;
```

<a id="postgres-definitions"></a>

### Definitions

- **foreign key** a table column whose values reference rows in another table
- **index** a data structure on a table to increase lookup speed
- **schema** the structure definition of a database, i.e. tables columns and indexes of DB

<a id="working-with-psql"></a>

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

```shell
createdb <database_name>
```

To create a Postgres database using the **psql** monitor

```sql
create database mr_fancy_pants;
```

To create a new DB user for postgres

```shell
sudo -u postgres createuser <user_name>
createuser --interactive
```

To set a database password for a user in Postgres database

```shell
su - postgres
psql
alter user <user_name> with password ‘my_secret_password’;
```

🚨 The preferred way to change a password for a database user

```sql
\password
```

To create a database w/ a user having all privileges on the DB.

```shell
su - postgres
psql
grant all privileges on database <database_name> to <userName>;
\q
```

To dump a postgres database to a `.sql` file

```shell
pg_dump <dbname> > <fileName.sql>
```

> Need to be logged in as `postgres` user to make this happen.

To import a `.sql` file into a postgres database, [see 🙈](https://stackoverflow.com/a/3395721/708807)

To create a postgres DB user

```shell
sudo -u postgres createuser <userName>
```

<a id="postgres-tshooting"></a>

### Postgres troubleshooting

If **psql** complains about **libreadline** on macOS, more than likely postgres was built against a different version of readline that is currently installed.  A typical error message looks like

```shell
dyld: Library not loaded: /usr/local/opt/readline/lib/libreadline.6.dylib
Referenced from: /usr/local/bin/psql
Reason: image not found
Abort trap
```

To get around the above mentioned error message symlink the newer version of **libreadline** to the previous version of **libreadline**

```shell
ln -sf ./libreadline.8.0.dylib ./libreadline.7.dylib
```

_psql: FATAL:  Peer authentication failed for user_  [see 🙈](https://stackoverflow.com/a/21889759/708807)

<a id="mysql-notes"></a>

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

```conf
/var/run/mysqld/mysqld.sock
```

<a id="mysql-useful-links"></a>

## Useful Links

- [**meetup** RubyFTW](https://www.meetup.com/RubyFTW-Fort-Worth-Ruby-User-Group/)
- [**YouTube** rails to phoenix](https://www.youtube.com/watch?v=OxhTQdcieQE)
- [**reddit** rails](https://www.reddit.com/r/rails/)
- [**rubytapas** sreencasts 📹](https://www.rubytapas.com/)
- [**haml2erb** convert haml to erb](https://haml2erb.org)
- [**treehouse** creating SEO friendly URLs](http://blog.teamtreehouse.com/creating-vanity-urls-in-rails)
- [running CLI commands from within Ruby](https://blog.bigbinary.com/2012/10/18/backtick-system-exec-in-ruby.html)
- [**rubular** Ruby Regular Expression Editor](http://www.rubular.com/)

### Documentation

- [Official Ruby Documentation](http://ruby-doc.org/)

### marketplace platforms

- [**baserails.com** marketplace tutorial](https://www.baserails.com/marketplace)

### Deploy

- [**DigitalOcean** deploying a rails app](https://www.digitalocean.com/community/tutorials/deploying-a-rails-app-on-ubuntu-14-04-with-capistrano-nginx-and-puma)
- [**StackOverflow** capistrano - prevent echoing of passwords](https://stackoverflow.com/questions/33665180/how-to-prevent-capistrano-from-displaying-password-when-deploying)
