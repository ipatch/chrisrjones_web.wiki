# Table of Contetns

# A collection of notes recorded while building chrisrjones.com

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

## Working with migrations
To print the status of migrations, ie _UP_ or _DOWN_
```fish
bundle exec rake db:migrate:status
```
To roll back one migration
```fish
bundle exec rake db:rollback STEP=1
```

## Working with `rake`
To display a list of all `rake` tasks for a given project
```fish
bundle exec rake -T
```
To clear the log files
```fish
bundle exec rake log:clear
```

## Randoms
To allow / parse HTML tags in the body of a blog post
> use the `sanitize` method

> ⚠️ Cookies can only store 4K of data

## Useful links
* [treehouse - A good post 👍 for creating slugs](http://blog.teamtreehouse.com/creating-vanity-urls-in-rails)

## TODO
- [ ] create a TOC for this document