<a id="contents"></a>

## Contents

- [General Notes](#general-notes)
- [Benchmarking](#benchmarking)
- [Useful Commands](#useful-commands)
- [Working with Databases](#working-with-databases)
- [Naming Conventions](#naming-conventions)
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

<a id="benchmarking"></a>

## Benchmarking

<details>
<summary>Benchmarking RVM Ruby 2.3.1, rails 4.2.x, execjs & rubyracer</summary>
<img src="https://raw.githubusercontent.com/wiki/ipatch/crj.com/lib/shockleykustoms-benchmarking-ruby-2.3.1.png?sanitize=true">
</details>

<details>
<summary>Benchmarking RVM Ruby 2.5.3, rails 4.2.10, Node.js</summary>
<img src="https://raw.githubusercontent.com/wiki/ipatch/crj.com/lib/shockleykustoms-benchmarking-ruby-2.5.3.png?sanitize=true">
</details>

<a id="useful-commands"></a>

## Useful commands

To show the RubyGems version

```shell
gem -v
```

To update the installed gems on a system

```shell
gem update --system
```

To install rails with no documentation

```shell
gem install rails --no-ri --no-rdoc
```

<a id="working-with-databases"></a>

## Working with Databases

Three types of database relationship asociations

1. one-to-one
2. one-to-many
3. many-to-many

To test the database connection

```shell
bundle exec rake db:schema:dump
```

<a id="naming-conventions"></a>

### Naming Conventions

- model name is singular, ie. `mr_fancy_pant.rb`
- database table name is plural, ie. `mr_fancy_pants`
- migration files should follow the plural naming convention, ie. `20140528053443_create_mr_fancy_pants.rb`

To undo all migrations applied to a database

> ⚠️ All data in the database will be dropped, ie. deleted

```shell
bundle exec rake db:migrate VERSION=0
```

To get a list of all the migrations and their status

```shell
bundle exec rake db:migrate:status
```

To roll back the database one migration

```shell
bundle exec rake db:rollback
```

To reset the database to its starting point

```shell
bundle exec rake db:migrate:reset
```

To remove a migration file

```shell
rails destroy migration 20140528053443_create_mr_fancy_pants.rb
```

<a id="bootstrap"></a>

## bootstrap

To remove border radius from a navbar, [see](https://stackoverflow.com/questions/20941607)

<a id="file-attachments"></a>

## file attachments

🚬[blog post - rolling your own file attachment](http://ryan.endacott.me/2014/06/10/rails-file-upload.html)

<a id="device-and-omniauth"></a>

## devise & omniauth

- [Rails 4 OmniAuth using Devise with Twitter & Facebook](https://sourcey.com/rails-4-omniauth-using-devise-with-twitter-facebook-and-linkedin/)
- [GitHub - OmniAuth Overview](https://github.com/plataformatec/devise/wiki/OmniAuth:-Overview)

<a id="authentication"></a>

## Authentication

- [railscasts - Authentication from Scratch](http://railscasts.com/episodes/250-authentication-from-scratch-revised)
- [railscasts - Remember Me & Reset Password](http://railscasts.com/episodes/274-remember-me-reset-password)

<a id="api"></a>

## API

- [codeschool - Token Based Authentication in Rails](https://www.codeschool.com/blog/2014/02/03/token-based-authentication-rails/)
- [building awesome rails API](https://collectiveidea.com/blog/archives/2013/06/13/building-awesome-rails-apis-part-1)
- [Building a RESTful API in a Rails Application](https://www.airpair.com/ruby-on-rails/posts/building-a-restful-api-in-a-rails-application)
- [Book - APIs on Rails](http://apionrails.icalialabs.com/book)
- [railscasts - Securing an API](http://railscasts.com/episodes/352-securing-an-api)

<a id="turbolinks"></a>

## turbolinks

- [blog - removing turbolinks from rails 4 app](http://blog.steveklabnik.com/posts/2013-06-25-removing-turbolinks-from-rails-4)

<a id="google-analytics"></a>

## google analytics

- [richonrails - adding google analytics](https://richonrails.com/articles/adding-google-analytics-to-your-rails-app-the-right-way)

<a id="irc"></a>

## IRC

To show a an IRC users activity in the #rubyonrails channel on freenode

```url
http://logs.ryanbigg.com/p/$USER/activity
```
