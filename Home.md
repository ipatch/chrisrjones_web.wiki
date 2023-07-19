👉 [click me](https://github.com/ipatch/crj.com/wiki/chrisrjones.com-Notes) 👈 for _chrisrjones_rails_ related notes.


## Contents

<a id="contents"></a>

- [Ruby Notes](#ruby-notes)
- [Preamble / Text Editor](#preamble)
- [Syntax checking a Ruby file `.rb`](#linting-ruby-file)
- [Working with RubyGems](#working-with-rubygems)
- [Rails Notes](#rails-notes)
- [Working with Postgresql](#working-with-postgresql)



## Ruby Notes

<a id="ruby-notes"></a>

### Preamble / Text Editor

<a id="preamble"></a>

> A big regret I have is not properly setting my text editor to use spaces for the various rails projects I worked on (╯°□°）╯︵ ┻━┻ ...that said, remember to set your text editor to use 2 _two_ spaces instead of tabs, others will appreciate ❤️

### Ruby Style Guidelines

<a id="ruby-style-guidelines"></a>

According to the Rubocop [README](https://github.com/rubocop-hq/ruby-style-guide#strings) single quotes are preferred over double quotes unless string interoplation is required.

### Syntax Checking Ruby and erb files

<a id="linting-ruby-file"></a>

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

### ruby notes / working with js runtimes

<a id="ruby-notes-working-with-js-runtimes"></a>

from what i understand execjs ruby library is provided by the rails gem, and is able to pick and choose a JS runtime to execute javascript code.

<details>

    <summary>
    **first error**
    </summary>

    ```
    >> require 'execjs'
    Traceback (most recent call last):
        12: from /home/capin/.rvm/gems/ruby-2.7.8/bin/ruby_executable_hooks:22:in `<main>'
        11: from /home/capin/.rvm/gems/ruby-2.7.8/bin/ruby_executable_hooks:22:in `eval'
        10: from /home/capin/.rvm/rubies/ruby-2.7.8/bin/irb:23:in `<main>'
        9: from /home/capin/.rvm/rubies/ruby-2.7.8/bin/irb:23:in `load'
        8: from /home/capin/.rvm/rubies/ruby-2.7.8/lib/ruby/gems/2.7.0/gems/irb-1.2.6/exe/irb:11:in `<top (required)>'
        7: from (irb):1
                    6: from /home/capin/.rvm/rubies/ruby-2.7.8/lib/ruby/2.7.0/rubygems/core_ext/kernel_require.rb:147:in `require'
                    5: from /home/capin/.rvm/rubies/ruby-2.7.8/lib/ruby/2.7.0/rubygems/core_ext/kernel_require.rb:158:in `rescue in require'
                    4: from /home/capin/.rvm/rubies/ruby-2.7.8/lib/ruby/2.7.0/rubygems/core_ext/kernel_require.rb:158:in `require'
                    3: from /home/capin/.rvm/gems/ruby-2.7.8/gems/execjs-2.8.1/lib/execjs.rb:4:in `<top (required)>'
                    2: from /home/capin/.rvm/gems/ruby-2.7.8/gems/execjs-2.8.1/lib/execjs.rb:5:in `<module:ExecJS>'
                    1: from /home/capin/.rvm/gems/ruby-2.7.8/gems/execjs-2.8.1/lib/execjs/runtimes.rb:58:in `autodetect'
                    ExecJS::RuntimeUnavailable (Could not find a JavaScript runtime. See https://github.com/rails/execjs for a list of available runtimes.)
                    ```
</details>

the above error is thrown because the ruby interepter can not find a default js runtime to load because by default execjs looks for a predefined set of js runtimes, ie. node, jscore, and whatnot

## Working with [RubyGems](https://rubygems.org)

<a id="working-with-rubygems"></a>

To install a specific gem for a specific bundle, ie. insert a gem into the local Gemfile with the version specified

```shell
bundle add [gem]
```

> open the the `Gemfile` and move to appropriate group if needed

A **gem** is an app for interfacing with ruby gems, ie. packaged ruby apps from [RubyGems](http://rubygems.org)

To show the RubyGems version

```shell
gem -v
```

To update the installed gems on a system

```shell
gem update --system
```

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

💯 **USEFUL** To print a list of all available versions of a ruby gem ie. downloadable version from rubygems.org

```shell
gem list -ra [GEM_NAME]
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

- _troubleshoot_ `lock file "postmaster.pid" already exists` [search](https://duckduckgo.com/?q=lock+file+"postmaster.pid"+already+exists&t=vivaldi&ia=web)
  - **TL;DR** kill the process `postmaster.pid` process listed in the `/usr/local/var/postgres/postmaster.pid` file.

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

- [**meetup** ~~RubyFTW~~ 🪦](https://www.meetup.com/RubyFTW-Fort-Worth-Ruby-User-Group/)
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
