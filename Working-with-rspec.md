## Notes

- RSpec is not included in a default rails application.

To setup RSpec and friends 👫 to work with a bundled ruby application add the below gems to the project's `Gemfile`

```ruby
group :development, :test do
  gem “rspec-rails”, “~> 3.1.0”
  gem “factory_bot_rails”, “~> 4.4.1”
end

group :test do
  gem “faker”, “~> 1.4.3”
  gem “capybara”, “~> 2.4.3”
  gem “database_cleaner”, “~> 1.3.0”
  gem “launchy”, “~> 2.4.2”
  gem “selenium-webdriver”, “~> 2.43.0”
end
```

To install RSpec within the bundled project

```shell
rails generate rspec:install
```

To test connectivity with the databases set-up in the `config/database.yml` run the below rake task.

```shell
bin/rake db:create:all
```

<a id="rspec-configuration"></a>

## RSpec Configuration

The below command will setup RSpec within a rails project

```shell
rails g rspec:install
```

To run the current tests in the test suite

```shell
bundle exec rspec
```

To install the _binstubs_ for Rspec

```shell
bundle binstubs rspec-core
```
