# Table of Contetns

## Deploying with Capistrano
> ⚠️When deploying multiple rails apps using cap in conjunction with [this](https://github.com/platanus/capistrano3-nginx) & [this](https://github.com/seuros/capistrano-puma) make certain that the proper **hostnames** / **domain names** are set in the `nginx_conf.erb` to save sanity 👩‍⚕️

- When deploying using public key auth with ssh make and the following setting is true `forward_agent: true` be certain to make sure `ssh-agent` is running locally and your current pub key has been added to the agent.
- Some useful commands to remember.
```fish
ssh-agent
ssh-add ~/.ssh/id_rsa
```

## Working in the rails console
To find an article using the rails console
```ruby
Article.find_by_slug(‘please-delete’)
```

To start the rails console in a production environment
```fish
rails console production
```

To find out what ENV vars are set
```fish
puts ENV.keys
```

To print the details of a User model
```rails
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
To print the status of migrations, ie _UP_ or _DOWN_
```fish
bundle exec rake db:migrate:status
```
To roll back one migration
```fish
bundle exec rake db:rollback STEP=1
```

## Deploying with Capistrano
### Useful Links
* [Gist - Deploying with Capistrano](https://gist.github.com/eaconde/ecbc63d4ab4699fdd7fd)

## Working with `rake`
To display a list of all `rake` tasks for a given project
```fish
bundle exec rake -T
```
To clear the log files
```fish
bundle exec rake log:clear
```
To print a list enviroment settings such as the JS runtime be used
```fish
rake about
```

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
* [treehouse - A good post 👍 for creating slugs](http://blog.teamtreehouse.com/creating-vanity-urls-in-rails)

## TODO
- [ ] create a TOC for this document
