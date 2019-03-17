<a id="contents"></a>

## Contents

- [Working with Erlang](#working-with-erlang)
  - [Working with rebar3](#working-with-rebar3)
  - [Erlang TODOs](#erlang-todos)
- [Definitions](#definitions)
- [Courses](#courses)
- [Working with Elixir](#working-with-elixir)
- [Understanding documentation in Elixir](#understanding-documentation-in-elixir)
- [Working with `mix`](#working-with-mix)
  - [Building a Simple web server in Elixir](#building-a-simple-web-server-in-elixir)
    - [Elixir CowServy](#elixir-cowservy)
- [iex Sessions](#iex-sessions)
- [Useful Links](#useful-links)
  - [Screencasts](#screencasts)
  - [News](#news)
  - [Deployment](#deployment)
- [Working with Phoenix framework](#working-with-phoenix-framework)
  - [Random Notes](#random-notes)
- [Useful Links](#other-useful-links)
  - [Testing Frameworks](#testing-frameworks)
  - [API](#api)
  - [GraphQL](#graphql)
  - [Job Board](#job-boards)

<a id="working-with-erlang"></a>

## Working with Erlang

To make a comment, ie. a _programmers comment_ in a erlang source code file

```erl
% The percent character denotes a programmers in Erlang
```

<a id="working-with-rebar3"></a>

### Working with rebar3

The unofficial package manager for Erlang is widely considered [**rebar3**](http://www.rebar3.org/)

To install **rebar3** on macOS from git source

```shell
git clone git@github.com:erlang/rebar3.git
cd rebar3
./bootstrap
./rebar3 local install
```

> If erlang was installed using **asdf** version manager, then symlink `$HOME/.cache/rebar3/bin/rebar3` to `$HOME/.asdf/shims/rebar3`

```shell
ln -sf $HOME/.cache/rebar3/bin/rebar3 $HOME/.asdf/shims/rebar3
```

For more information on working with **rebar3**, see [rebar3.org](http://rebar3.org)

To create a new _app_ using rebar3

```shell
rebar3 new app [mr-fancy-rebar3-app]
```

To add dependencies to a **rebar3** _app_ edit `rebar.config` and dependencies such as **cowboy** within **deps**.

<a id="erlang-todos"></a>

### Erlang TODOs

- [%] ~~figure out how to make a comment within an erlang source code file.~~

<a id="definitions"></a>

## Definitions

**erts** Erlang Run-Time System

<a id="courses"></a>

## Courses

- [**Pragmatic** Developing with Elixir/OTP](https://online.pragmaticstudio.com/courses/elixir/)

<a id="working-with-elixir"></a>

## Working with Elixir

- In Elixir **ALL** data is immutable.
- `.ex` files need to be compiled into bytecode before they can run.
- Module names in Elixir are camel case, ie. `MyModule`
- Function names in Elixir are snake case, ie. `my_function`

<a id="understanding-documentation-in-elixir"></a>

## Understanding documentation in Elixir

It is to my understanding that when reading something like the below

**call(conn, level)**
  _Callback implementation for_ `Plug.call/2`

...when calling **Plug.call/2** the call is going to require 2 arguments.

<a id="working-with-mix"></a>

## Working with `mix`

To create a new Elixir project using **mix**

```shell
mix new [project-name] --module [PROJECTNAME]
```

<strong>Ex</strong>

```shell
mix new cow_servy --module CowServy
```

<a id="building-a-simple-web-server-in-elixir"></a>

### Building a Simple web server in Elixir

To build a simple _Hello, World!_ web server in elixir

1. Create an elixir project using mix
2. Add **cowboy** and **plug** as dependencies to `mix.exs`
3. Install the included dependencies

```shell
mix deps.get
```

4. Edit `/lib/cow_servy.ex` and add [these](https://github.com/elixir-plug/plug#hello-world) contents to the file.

5. Build the project

```shell
iex -S mix
```

6. 
  1. Compile `/lib/cow_servy.ex` if needed, otherwise start the web server process

```elixir
iex> c "lib/cow_servy.ex"
iex> {:ok, _} = Plug.Adapters.Cowboy2.http CowServy, []
```

  2. An alternative way to run compile and run the web server

```elixir
iex> Plug.Adapters.Cowboy2.http(CowServy, %{})
```

7. Access local server at **http://localhost:4000**

<a id="elixir-cowservy"></a>

#### Elixir CowServy

The **iex** session does not need to be reloaded when expiermenting, ie. making changes to a `.ex` file, as Elixir, iex, and mix support compiling within the same **iex** session.

<strong>Ex</strong>
If a change is made to `lib/cow_servy.ex` the module can be reloaded with the below **iex** command

```elixir
iex> r(CowServy)
```

> The simple **CowServy** module will need to be started before changes can be reflected a browser session.

To start **CowServy**

```elixir
iex> Plug.Adapters.Cowboy2.http(CowServy, %{})
```

To identify the PID process launched with with the above command

```elixir
iex> self()
```

**TODO** 

- [ ] figure out how to kill an elixir process started from iex while in iex.
- [ ] figure out how to display the response time within the iex session.

<a id="iex-sessions"></a>

## iex Sessions

- the <kbd>r</kbd> key can be used in an interactive elixir session _iex_ when a change is made to a `.ex` file to update and recompile the app.

To start a mix app and keep running, ie. it won't exit

```shell
mix run --no-halt
```

An elixir script file, ie. `.exs` can be run with the below command

```shell
mix run /path/to/mr-fany-elixir-script.exs
```

For more information on scaffolding a mix application [see](https://stackoverflow.com/a/30688873)

<a id="useful-links"></a>

## Useful Links

- [GitHub - Great 👌 Reference for Elixir](https://github.com/itsgreggreg/elixir_quick_reference)
- [Wikipedia - erlang](https://en.wikipedia.org/wiki/Erlang_(programming_language))
- [Wikipedia - elixir](https://en.wikipedia.org/wiki/Elixir_(programming_language))
- [elixirnation.io - search for all things elixir](https://elixirnation.io/)
- [elixirschool.com](https://elixirschool.com/en/)
- [GitHub - elixir style guide](https://github.com/christopheradams/elixir_style_guide)
- [medium.com - GraphQL with Elixir/Phoenix and Absinthe](https://itnext.io/graphql-with-elixir-phoenix-and-absinthe-6b0ffd260094)

<a id="screencasts"></a>

### Screencasts

- [DailyDrip](https://www.dailydrip.com/)

<a id="news"></a>

### News

- [elixirstatus.com](http://elixirstatus.com/)

<a id="development"></a>

### Deployment

- [Deploying Phoenix on Ubuntu with Gatling](https://dennisreimann.de/articles/phoenix-deployment-gatling-ubuntu-digital-ocean.html)
- [Configuring NGINX for Phoenix applications](https://dennisreimann.de/articles/phoenix-nginx-config.html)

<a id="working-with-phoenix-framework"></a>

## Working with Phoenix framework

### Update March 17 2019

To generate an Elixir > Phoenixframework, ie. Phoenix 1.4 project

```shell
mix phx.new --app blog \
Blog Article articles title:string \
--no-webpack --no-html
```

<a id="random-notes"></a>

### Random Notes

A **context** can be singular or plural; i.e. ex: blog ex: sales

To generate a basic blog app using Phoenix

```shell
mix phx.gen.json blog Article articles title:string
```

To create a skeleton phx v1.3 API

```shell
mix phx.new my_fancy_pants --no-html --no-brunch
```

the proper way to generate a context & schema

```shell
mix phx.gen.json Blog Article articles title:string
```

- Blog - context
> ⚠️ the context name must be capitalized; i.e. Blog
- Article - schema
- articles - table_name


<a id="other-useful-links"></a>

## Useful Links

- [**GitHub** phoenix](https://github.com/phoenixframework/phoenix)
- [**GitHub** mroth benchmarking various web frameworks](https://github.com/mroth/phoenix-showdown)
- [Official upgrade guide - phoenix 1.2 to 1.3](https://gist.github.com/chrismccord/71ab10d433c98b714b75c886eff17357)
- [**elixircasts.io**** Upgrading to Phoenix 1.3](https://elixircasts.io/upgrading-to-phoenix-1.3)
- [Great 👌 phoenix cheatsheet](https://devhints.io/phoenix.html)
- [dockyard - email verification](https://dockyard.com/blog/2017/09/06/adding-email-verification-flow-with-phoenix)
- [Official Phoenix Documentation](https://hexdocs.pm/phoenix/overview.html)

<a id="testing-frameworks"></a>

### Testing Frameworks

- [GitHub - espec - behavior testing](https://github.com/antonmi/espec)
- [Test driven APIs](https://semaphoreci.com/community/tutorials/test-driven-apis-with-phoenix-and-elixir)

<a id="api"></a>

### API

- [dockyard - Building An Image Upload API With Phoenix](https://dockyard.com/blog/2017/08/22/building-an-image-upload-api-with-phoenix)
- [Build a full-fledged API in five minutes](https://dreamconception.com/tech/phoenix-full-fledged-api-in-five-minutes/)

<a id="graphql"></a>

### GraphQL

- [YouTube - Bruce Williams & Benjamin Wilson | GraphQL in Practice](https://www.youtube.com/watch?v=d2qNlXtpWXM)
- [howtographql.com - elixir](https://www.howtographql.com/graphql-elixir/0-introduction/)

<a id="job-boards"></a>

### Job Boards

- [**plataformatec** Job Board](http://plataformatec.com.br/elixir-radar/jobs)
