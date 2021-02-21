## Contents

<a id="contents"></a>

- [Experimenting with creating an API](#exp-with-creating-an-api)
- [Testing](#testing)
- [Restoring a Postgres database from a SQL file](#restore-postgres-db-from-sql-file)
- [General Notes](#general-notes)
- [File Uploads](#file-uploads)
- [Deploying With Capistrano](#deploying-with-capistrano)
- [Working in the rails console](#working-in-the-rails-console)
- [working with PostgreSQL](#working-with-postgresql)
- [Working with `rake`](#working-with-rake)
- [Randoms](#randoms)
- [Useful Links](#useful-links)
- [TODOs](#todos)

## Experimenting with creating an API

<a id="exp-with-creating-an-api"></a>

Some scaffold API endpoints derived from the current app

|Endpoint          |                          Functionality|
|------------------|--------------------------------------:|
|POST /signup      |Signup                                 |
|POST /auth/login  |Login                                  |
|GET /auth/logout  |Logout                                 |
|GET /articles     |List all articles                      |
|POST /articles    |Create a new article                   |
|GET /articles:id  |Get an article                         |
|PUT /articles/:id |Update an article                      |
|DELETE /articles/:id | Delete an article and its children |

### Useful tidbits for building APIs using rails

- CSRF must be disabled when using rails as an API
- HTTP based APIs are stateless, thus cookies, and sessions must be disabled.

rails version 5 disables _autoloading_ in production because of thread safety, so creating domain netural code / logic can be put within a **app/lib** directory to house _domain netural_ logic.

All code contained within **app** is _auto-loaded_ in development and _eager-loaded_ in production.

_Serializers_ in the scope of working with APIs allow for custom representations of JSON responses. 👍

<a id="testing"></a>

## Testing

### Working with RSpec

When reading a spec file and the file contains a `#validations'` whatever, the spec file is calling a instance of an object.

```ruby
describe '#validations' do
  it...
    expect(...
  end
end
```

### Testing a rails API

Prefer to use _request specs_ over _controller specs_ because _request specs_ test API endpoints.

<a id="restore-postgres-db-from-sql-file"></a>

## Restoring a Postgres database from a SQL file

### ⚠️ Update March 22 2019

To avoid running into issues where migrations can not be ran because a _SQL file_ contains the schema of a database, and when importing the data from a _SQL file_ into a database that will eventually be used with a rails app, the migrations can not be run against the database because the _SQL file_ already kindof sortof performed migrations on the database when using **cat** with **psql** to bring the data in from the _SQL file_.  In my perfect world, I'd much prefer to create an empty database, perform the migrations for the database using a **rake** task, and then import the backed up data for the database using **psql**, which can be achieved, with the below steps.

#### Useful Links

- [**postgresql.org** > working with **pg_dump**](https://www.postgresql.org/docs/10/app-pgdump.html)
- [**stackexchange** > getting help with postgres](https://dba.stackexchange.com/a/57114/63173)

```shell
echo "dump JUST data from a pg database"
pg_dump --verbose --dbname=[DB_NAME] --data-only --blobs --file=/path/to/file-without-schema-def.sql

echo "destroy then create fresh db for rails app"
rake db:drop --all; rake db:create:all --trace

echo "run migrations on rails DB then check status of migrations"
rake db:migrate; rake db:migrate:status

echo "import data from sql file NOT containing schema defs"
cat /path/to/file.sql | psql [DB_NAME]
```

> I used **echo** for commenting rather than using **#** because `#` trips up my code folding in (n)vim

⚠️ From my experience do not run migrations on the database before importing data from a SQL file, as dumping the database to a SQL can contain the steps to perform the migrations, thus creating uneeded drama. 🎭

To restore a Postgres database from a SQL file for use with a rails app the following steps need to happen,

```shell
rake db:drop --all
rake db:create:all --trace
cat /path/to/file.sql | psql [DB_NAME]
```

> 🚨 make certain migrations have not been applied after creating the DB in question.

To check the status of migrations

```shell
rake db:migrate:status
```

⚠️ If whatever reason the `./db/schema.rb` file does properly reflect the structure of the database that had SQL data imported into it, then the `./db/schema.rb` file can be updated to reflect the structure of the database.

```shell
rake db:schema:dump
```

## Deleting erronous migrations

At some point or another, an erroneous ie. an unneeded migration will be created, but for whatever reason will not be required by an app. It can be useful to know how to delete an unecessary migration for a rails app.

### In short

1. Rollback all migrations for the app

```shell
rake db:migrate VERSION=0
```

2. Delete / destroy the unecessary migration using the `rails destroy` command.

```shell
rails destroy migration [MIGRATION_NAME]
```

> **[MIGRATION_NAME]** refers to the name of the migration file to destroy without the preprended timestap attached to the beginning of the migration file.

⚠️ When running the below command references empty / no file migrations then run the below command to remove orphan migrations.

```shell
rake db:migrate:status
env RAILS_ENV=production rake db:migrate:status
```

```shell
rake db:migrate:reset
```

To **stop** a single rails application that is running on a remote server with a local command

```shell
cap production puma:stop
```

The above command will stop a single rails app via the puma reverse proxy web server while still allowing the other rails based applications to run on the server.

<a id="performance-profiling"></a>

## Performance & Profiling

In short, Ruby manages objects more efficiently using **jemalloc** than standard **malloc(3)** provided by most systems.

On a Debian Linux box install **jemalloc** with the below command

```shell
sudo apt update;
sudo apt install libjemalloc-dev
```

After **jemalloc** Ruby will require to be compiled with **jemalloc** support.

```shell
rvm reinstall 2.6.3 -C --with-jemalloc
```

Then verify the install Ruby has **jemalloc** support compiled into it.

```shell
ruby -r rbconfig -e "puts RbConfig::CONFIG['MAINLIBS']"
```

Some useful benchmarking commands for profiling a rails app

> Make sure the below two lines are in the apps **Gemfile**

```ruby
gem 'memory_profiler'
gem 'derailed_benchmarks'
```

```shell
echo "Determine the total amount of memory used by a bundled ruby app"
bundle exec derailed bundle:mem
echo "print a list of total objects allocated by various gems"
bundle exec derailed bundle:objects
echo "test memory performance over time, and memory leaks"
env TEST_COUNT=20_000 bundle exec derailed exec perf:mem_over_time
echo "check apps performance & speed"
bundle exec derailed exec perf:ips
```

None of the above profiling and performance notes would be here if not for the following [medium article](https://medium.com/rubyinside/how-we-halved-our-memory-consumption-in-rails-with-jemalloc-86afa4e54aa3) 🙏

<a name="general-notes"></a>

## General Notes

To upgrade a **Ruby** version for the app, ie. to upgrade Ruby 2.6.2 to version 2.6.3, edit the following files

```shell
README.md
./cap/deploy.rb
./Gemfile
./Capfile
```

- Setup the environment

```shell
rvm install ruby 2.6.3
rvm use 2.6.3
cd /path/to/chrisrjones_rails
bundle
```

To conditional load logic if the Rails environment is either _development_ or _production_ in a view **erb** template file

```ruby
<% if Rails.env.production? %>
<!-- hold on to your production butts -->
<% elsif Rails.env.development? %>
<!-- hold on to your develpoment butts -->
<% end %>
```

> The same logic can be applied to a standard **.rb** file, just drop the opening `<%` and closing `%>` **erb** tags.

To migrate a rails app to use a **Node.js** runtime

1. Edit the `boot.rb` file accordingly
2. Edit the deployment files / scripts accordingly
3. Make sure the **Node.js** bin, ie. `node` is the `$USER` `$PATH`.

To verify **Node.js** has been setup properly, run the below command from the project root

```shell
rake about
```

<a id="file-uploads"></a>

## File Uploads

- [Uploading files directly to a database using rails 4](http://ryan.endacott.me/2014/06/10/rails-file-upload.html)
- [**GitHub** Rails-File-Upload-Example](https://github.com/ryan-endacott/Rails-File-Upload-Example)

<a id="working-with-rvm"></a>

## Working with [`rvm`](https://rvm.io)

To set the default Ruby version using rvm

```shell
rvm --default use [MAJOR.MINOR.PATCH]
```

To upgrade rvm from rvm 1.29.4, GPG keys may require importing along with addtional commands

```shell
rvm version # print current version of rvm
curl -sSL https://get.rvm.io | bash -s stable
command curl -sSL https://rvm.io/mpapis.asc | gpg --import - # key may require manual import due GPG version issues
command curl -sSL https://rvm.io/pkuczynski.asc | gpg --import -
```

<a id="deploy-with-capistrano"></a>

## Deploying with Capistrano

> ⚠️When deploying multiple rails apps using cap in conjunction with [this](https://github.com/platanus/capistrano3-nginx) & [this](https://github.com/seuros/capistrano-puma) make certain that the proper **hostnames** / **domain names** are set in the `nginx_conf.erb` to save sanity 👩‍⚕️

### To upgrade a minor version of Ruby that is being used with RVM

When deploying an app using **RVM** in conjunction with Capistrano and using a version of **asdf** to also manage Rubies.

1. Make certain that both **RVM** and **asdf** are using the same version of Ruby to ease deployment.

To status the environmet on a remote system using `rake about`

1. Make certain `rvm` dirs are in the `PATH` and to preface commands with `bundle exec`
2. Login with the appropiate user that is managing the deployed app, and intialize rvm if it hasn't been done already.

```shell
rvm use [MAJOR.MINOR.PATCH]
cd /path/to/app/
bundle exec rake about
```

To update the gemset for a particular version of Ruby

```shell
rvm --create --ruby-version ruby-2.4.4@CrjCom
```

To troubleshoot a troubled **Gemfile** or a **Gemfile.lock** ie. with the below error messages

```conf
You are trying to install in deployment mode after changing
your Gemfile. Run `bundle install` elsewhere and add the
updated Gemfile.lock to version control.
```

```conf
Unable to find a spec satisfying rails (~> 4.2.10) in the set. Perhaps the lockfile is corrupted?
```

🚨 Do not delete a `Gemfile.lock`, it will cause more trouble that it's worth.

### To make Capistrano work with SSH and public key forwarding

- When deploying using public key auth with ssh make and the following setting is true `forward_agent: true` be certain to make sure `ssh-agent` is running locally and your current pub key has been added to the agent.
- Some useful commands to remember.

```shell
ssh-agent
ssh-add ~/.ssh/id_rsa
```

### Troubleshooting a `cap` deployment

🚨  For simplisty and peace of mind,

1. make sure both `asdf` and `rvm` are **both** using the same version of ruby
2. make sure [bundler](http://bundler.io) has been install for both rubies, ie. for asdf and rvm 

```shell
gem install bundler
```

3. Make rvm is the same version on both development, ie. local and on prod.

```shell
rvm get head
```

<a id="useful-links"></a>

### Useful Links

- [Gist - Deploying with Capistrano](https://gist.github.com/eaconde/ecbc63d4ab4699fdd7fd)

<a id="working-with-the-rails-console"></a>

## Working with the rails console

To find an article using the rails console

```ruby
Article.find_by_slug(‘please-delete’)
```

To start the rails console in a production environment

```shell
rails console production
```

To find out what ENV vars are set

```ruby
puts ENV.keys
```

To print the details of a User model

```ruby
User.find(1)
```

To change the value of a user via the rails console

```ruby
User.find(1)
u = User.find(1)
u.update :confirmed => "false"
u.save
```

## working with PostgreSQL

<a name="working-with-postgresql"></a>

### feb 2021 updates

<a name="feb-2021-updates"></a>

When updating a rails app from ruby 2.6.x to 2.7.x using ruby provided by asdf, issues arrose when installing the `pg` gem

to work around such issues i specified a path to a postgres config file

```shell
gem install pg -v 1.1.4 -- --with-pg-config=/usr/local/opt/postgresql@10/bin/pg_config
```




---

To test if local database connections can be made

```shell
psql -d postgres -U [mr_fancy_pants_user] -h localhost
```

To print the type of connection being made once inside the `psql` monitor

```sql
\conninfo
```

## Working with `rake`

<a id="working-with-rake"></a>

To display a list of all `rake` tasks for a given project

```shell
bundle exec rake -T
```

To clear the log files

```shell
bundle exec rake log:clear
```

To print a list enviroment settings such as the JS runtime be used

```shell
rake about
```

## Randoms

<a id="randoms"></a>

To allow / parse HTML tags in the body of a blog post use the `sanitize` method

> ⚠️ Cookies can only store 4K of data

To kill a local rails server

```shell
lsof -wni tcp:3000
kill -9 PID
```

<a id="useful-links"></a>

## Useful links

- [treehouse > A good post 👍 for creating slugs](http://blog.teamtreehouse.com/creating-vanity-urls-in-rails)

<a id="todos"></a>

## TODO

- [x] ~~create a TOC for this document~~
