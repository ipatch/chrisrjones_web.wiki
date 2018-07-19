<a href="contents"></a>

## Contetns
- [General Notes](#general-notes)
- [File Uploads](#file-uploads)
- [Deploying With Capistrano](#deploying-with-capistrano)
- [Working in the rails console](#working-in-the-rails-console)
- [Troubleshooting PostgreSQL](#troubleshooting-postgresql)
  - [PostgreSQL **Restoring a DB**](#postgresql-restoring-a-db)
- [Working with Migrations](#working-with-migrations)
- [Working with `rake`](#working-with-rake)
- [Randoms](#randoms)
- [Useful Links](#useful-links)
- [TODOs](#todos)

<a href="general-notes"></a>

## General Notes

To migrate a rails app to use a **Node.js** runtime

1. Edit the `boot.rb` file accordingly
2. Edit the deployment files / scripts accordingly
3. Make sure the **Node.js** bin, ie. `node` is the `$USER` `$PATH`.

To verify **Node.js** has been setup properly, run the below command from the project root

```
rake about
```

<a href="file-uploads"></a>

## File Uploads
- [Uploading files directly to a database using rails 4](http://ryan.endacott.me/2014/06/10/rails-file-upload.html)
- [**GitHub** Rails-File-Upload-Example](https://github.com/ryan-endacott/Rails-File-Upload-Example)

## Working with [`rvm`](https://rvm.io)

To set the default Ruby version using rvm

```
rvm --default use [MAJOR.MINOR.PATCH]
```

## Deploying with Capistrano

> ⚠️When deploying multiple rails apps using cap in conjunction with [this](https://github.com/platanus/capistrano3-nginx) & [this](https://github.com/seuros/capistrano-puma) make certain that the proper **hostnames** / **domain names** are set in the `nginx_conf.erb` to save sanity 👩‍⚕️

### To upgrade a minor version of Ruby that is being used with RVM

When deploying an app using **RVM** in conjunction with Capistrano and using a version of **asdf** to also manage Rubies.

1. Make certain that both **RVM** and **asdf** are using the same version of Ruby to ease deployment.

To status the environmet on a remote system using `rake about`

1. Make certain `rvm` dirs are in the `PATH` and to preface commands with `bundle exec`
2. Login with the appropiate user that is managing the deployed app, and intialize rvm if it hasn't been done already.

```
rvm use [MAJOR.MINOR.PATCH]
cd /path/to/app/
bundle exec rake about
```

To update the gemset for a particular version of Ruby

```
rvm --create --ruby-version ruby-2.4.4@CrjCom
```

To troubleshoot a troubled **Gemfile** or a **Gemfile.lock** ie. with the below error messages

```
You are trying to install in deployment mode after changing
your Gemfile. Run `bundle install` elsewhere and add the
updated Gemfile.lock to version control.
```

```
Unable to find a spec satisfying rails (~> 4.2.10) in the set. Perhaps the lockfile is corrupted?
```

🚨  Do not delete a `Gemfile.lock`, it will cause more trouble that it's worth. 

### To make Capistrano work with SSH and public key forwarding

- When deploying using public key auth with ssh make and the following setting is true `forward_agent: true` be certain to make sure `ssh-agent` is running locally and your current pub key has been added to the agent.
- Some useful commands to remember.

```fish
ssh-agent
ssh-add ~/.ssh/id_rsa
```

### Troubleshooting a `cap` deployment

🚨  For simplisty and peace of mind,
1. make sure both `asdf` and `rvm` are **both** using the same version of ruby
2. make sure [bundler](http://bundler.io) has been install for both rubies, ie. for asdf and rvm 
```
gem install bundler
```
3. Make rvm is the same version on both development, ie. local and on prod.
```
rvm get head
```

### Useful Links
- [Gist - Deploying with Capistrano](https://gist.github.com/eaconde/ecbc63d4ab4699fdd7fd)


## Working in the rails console

To find an article using the rails console

```ruby
Article.find_by_slug(‘please-delete’)
```

To start the rails console in a production environment

```
rails console production
```

To find out what ENV vars are set

```
puts ENV.keys
```

To print the details of a User model

```
User.find(1)
```

To change the value of a user via the rails console

```ruby
User.find(1)
u = User.find(1)
u.update :confirmed => "false"
u.save
```

## Troubleshooting PostgreSQL

To test if local database connections can be made

```fish
psql -d postgres -U [mr_fancy_pants_user] -h localhost
```

To print the type of connection being made once inside the `psql` monitor

```sql
\conninfo
```

### Postgresql - _restoring a DB from a `.sql` file_

To restore a Postgresql database from a `.sql` file

> Make sure the below command is run as the `postgres` user on the sytem

```fish
psql [mr_fancy_database_name] < [mr_fancy_database_sql_file.sql]
```

## Working with migrations

To print the status of migrations, ie **UP** or **DOWN**

```fish
bundle exec rake db:migrate:status
```

To roll back one migration

```fish
bundle exec rake db:rollback STEP=1
```

<a href="working-with-rake"></a>

## Working with `rake`

To display a list of all `rake` tasks for a given project

```
bundle exec rake -T
```

To clear the log files

```
bundle exec rake log:clear
```

To print a list enviroment settings such as the JS runtime be used

```
rake about
```

<a href="randoms"></a>

## Randoms

To allow / parse HTML tags in the body of a blog post
> use the `sanitize` method

> ⚠️ Cookies can only store 4K of data

To kill a local rails server

```fish
lsof -wni tcp:3000
kill -9 PID
```

## Useful links
- [treehouse - A good post 👍 for creating slugs](http://blog.teamtreehouse.com/creating-vanity-urls-in-rails)

## TODO
- [x] ~~~create a TOC for this document~~~
