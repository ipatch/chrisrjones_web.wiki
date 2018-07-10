## General Notes
* rails follows convention over configuration software design paradigm.
* rails v4.0 requires ruby >= 1.9.2

---

<details>
<summary>A pictorial 📸 diagram explaining rails</summary>
<img src="https://raw.githubusercontent.com/wiki/ipatch/ruby_bookmarks/lib/ruby-on-rails-design-pattern.svg?sanitize=true">
</details>

## Useful commands
To show the RubyGems version
```fish
gem -v
```
To update the installed gems on a system
```fish
gem update --system
```

To install rails with no documentation
```fish
gem install rails --no-ri --no-rdoc
```

## Working with Databases

Three types of database relationship asociations
1. one-to-one
2. one-to-many
3. many-to-many


To test the database connection
```fish
bundle exec rake db:schema:dump
```
### Naming Conventions
* model name is singular, ie. `mr_fancy_pant.rb`
* database table name is plural, ie. `mr_fancy_pants`
* migration files should follow the plural naming convention, ie. `20140528053443_create_mr_fancy_pants.rb`

To undo all migrations applied to a database
> ⚠️ All data in the database will be dropped, ie. deleted
```fish
bundle exec rake db:migrate VERSION=0
```
To get a list of all the migrations and their status
```fish
bundle exec rake db:migrate:status
```
To roll back the database one migration
```fish
bundle exec rake db:rollback
```
To reset the database to its starting point
```
bundle exec rake db:migrate:reset
```
To remove a migration file
```fish
rails destroy migration 20140528053443_create_mr_fancy_pants.rb
```

## bootstrap
To remove border radius from a navbar, [see](https://stackoverflow.com/questions/20941607)

## file attachments
🚬[blog post - rolling your own file attachment](http://ryan.endacott.me/2014/06/10/rails-file-upload.html)

## devise & omniauth
* [Rails 4 OmniAuth using Devise with Twitter & Facebook](https://sourcey.com/rails-4-omniauth-using-devise-with-twitter-facebook-and-linkedin/)
* [GitHub - OmniAuth Overview](https://github.com/plataformatec/devise/wiki/OmniAuth:-Overview)

## Authentication
* [railscasts - Authentication from Scratch](http://railscasts.com/episodes/250-authentication-from-scratch-revised)
* [railscasts - Remember Me & Reset Password](http://railscasts.com/episodes/274-remember-me-reset-password)

## API
* [codeschool - Token Based Authentication in Rails](https://www.codeschool.com/blog/2014/02/03/token-based-authentication-rails/)
* [building awesome rails API](https://collectiveidea.com/blog/archives/2013/06/13/building-awesome-rails-apis-part-1)
* [Building a RESTful API in a Rails Application](https://www.airpair.com/ruby-on-rails/posts/building-a-restful-api-in-a-rails-application)
* [Book - APIs on Rails](http://apionrails.icalialabs.com/book)
* [railscasts - Securing an API](http://railscasts.com/episodes/352-securing-an-api)

## turbolinks
* [blog - removing turbolinks from rails 4 app](http://blog.steveklabnik.com/posts/2013-06-25-removing-turbolinks-from-rails-4)

## google analytics
* [richonrails - adding google analytics](https://richonrails.com/articles/adding-google-analytics-to-your-rails-app-the-right-way)

## IRC
To show a an IRC users activity in the #rubyonrails channel
```
http://logs.ryanbigg.com/p/$USER/activity
```
