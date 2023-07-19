
## Contents

<a id="contents"></a>

- [General Notes](#general-notes)
  - [rails / Naming Conventions](#rails-naming-conventions)
- [Benchmarking](#benchmarking)
- [Rails Notes](#rails-notes)
- [Useful Commands](#useful-commands)
- [rails / Working with Databases](#rails-working-with-databases)
  - [rails / working with DB migrations](rails-working-with-db-migrations)
- [rails 5 / General Notes](#rails-5-general-notes)
- [General Useful Links](#general-useful-links)
  - [Bootstrap](#bootstrap)
  - [file attachments](#file-attachments)
  - [device & omniauth](#device-and-omniauth)
  - [authentication](#authentication)
  - [API](#api)
  - [turbolinks](#turbolinks)
  - [Google Analytics](#google-analytics)
  - [IRC](#irc)

<a id="general-notes"></a>

## General Notes

- rails follows the _convention over configuration_ software design paradigm.
- rails v4.0 requires ruby >= 1.9.2

<details>
<summary>A pictorial 📸 diagram explaining rails</summary>
<img src="https://raw.githubusercontent.com/wiki/ipatch/crj.com/lib/ruby-on-rails-design-pattern.svg?sanitize=true">
</details>

<a id="naming-conventions"></a>

### rails > Naming Conventions

- model name is singular, ie. `mr_fancy_pant.rb`
- database table name is plural, ie. `mr_fancy_pants`
- migration files should follow the plural naming convention, ie. `20140528053443_create_mr_fancy_pants.rb`

<a id="benchmarking"></a>

## Benchmarking

<details>
<summary>Benchmarking RVM Ruby 2.3.1, rails 4.2.x, execjs & rubyracer</summary>
</details>

<details>
<summary>Benchmarking RVM Ruby 2.5.3, rails 4.2.10, Node.js</summary>
</details>

<a id="rails-notes"></a>

## Rails Notes

- rails defaults to the system encoding which is _UTF-8_ the majority of the time.
- Generally it's a good idea to check and make sure databases have been created before trying to deploy a rails app.

### rails > working with _erb_

to put a multiline comment in a `.html.erb` file

```ruby
<% if false %>
  multiline
  comment
  in an erb template file
<% end %>
```

```ruby
<%-# single line erb comment -%>
```

### rails version 5 Notes

> Rails version 5 has migrated from using `rake` to `rails`

<a id="useful-commands"></a>

## Useful commands

To install rails with no documentation

```shell
gem install rails --no-ri --no-rdoc
```

<a id="rails-working-with-databases"></a>

## rails > Working with Databases

Three types of database relationship asociations

1. one-to-one
2. one-to-many
3. many-to-many

To test the database connection

```shell
bundle exec rake db:schema:dump
```

To undo all migrations applied to a database

> ⚠️ All data in the database will be dropped, ie. deleted

```shell
bundle exec rake db:migrate VERSION=0
```

To get a list of all the migrations and their status

```shell
bundle exec rake db:migrate:status
```

To reset the database to its starting point

```shell
bundle exec rake db:migrate:reset
```

<a id="rails-working-with-db-migrations"></a>

### rails > working with database migrations

To create / setup databases for a rails version 4 app

```shell
rake db:create:all
```

To run all the migrations for the DB

```shell
rake db:migrate
```

To show the status of the migrations, ie. whether they have been applied or not

```shell
rake db:migrate:status
```

To remove a migration file

```shell
rails destroy migration 20140528053443_create_mr_fancy_pants.rb
```

To rollback one migration

```shell
rake db:rollback
```

To clear the contents of the DB

```shell
rake db:reset
```

To create a rails project without a test suite

```shell
rails new [project_name] -T
```

To delete a model

```shell
rails destroy model [model_name]
```

<a id="rails-5-general-notes"></a>

## General rails 5 Notes

> rails 5 requires Ruby >= 2.2.2
> the `rails` command replaces `rake` in rails 5

- The development server switched from WEBrick to Puma

### Definitions

- **ActionCable** is a framework for working with WebSockets

### ActionCable

- [**GitHub** ActionCable examples](https://github.com/rails/actioncable-examples)

### JSON API

To create a new rails app that acts as a JSON API

```shell
rails new mr_fancy_pants_api --api
```

### Useful Links

- [rails 5 > release Notes](http://weblog.rubyonrails.org/2016/6/30/Rails-5-0-final/)

## General Useful Links

<a id="bootstrap"></a>

### bootstrap

To remove border radius from a navbar, [see](https://stackoverflow.com/questions/20941607)

<a id="file-attachments"></a>

### file attachments

🚬[blog post > rolling your own file attachment](http://ryan.endacott.me/2014/06/10/rails-file-upload.html)

<a id="device-and-omniauth"></a>

### devise & omniauth

- [Rails 4 OmniAuth using Devise with Twitter & Facebook](https://sourcey.com/rails-4-omniauth-using-devise-with-twitter-facebook-and-linkedin/)
- [GitHub > OmniAuth Overview](https://github.com/plataformatec/devise/wiki/OmniAuth:-Overview)

<a id="authentication"></a>

### Authentication

- [railscasts > Authentication from Scratch](http://railscasts.com/episodes/250-authentication-from-scratch-revised)
- [railscasts > Remember Me & Reset Password](http://railscasts.com/episodes/274-remember-me-reset-password)

<a id="api"></a>

### API

- [codeschool > Token Based Authentication in Rails](https://www.codeschool.com/blog/2014/02/03/token-based-authentication-rails/)
- [building awesome rails API](https://collectiveidea.com/blog/archives/2013/06/13/building-awesome-rails-apis-part-1)
- [Building a RESTful API in a Rails Application](https://www.airpair.com/ruby-on-rails/posts/building-a-restful-api-in-a-rails-application)
- [railscasts > Securing an API](http://railscasts.com/episodes/352-securing-an-api)

<a id="turbolinks"></a>

### turbolinks

- [blog > removing turbolinks from rails 4 app](http://blog.steveklabnik.com/posts/2013-06-25-removing-turbolinks-from-rails-4)

<a id="google-analytics"></a>

### google analytics

- [richonrails > adding google analytics](https://richonrails.com/articles/adding-google-analytics-to-your-rails-app-the-right-way)

<a id="irc"></a>

### IRC

To show a an IRC users activity in the #rubyonrails channel on freenode

```url
http://logs.ryanbigg.com/p/$USER/activity
```
