# Prerequisites

- Ruby version manager ([asdf](https://asdf-vm.com/guide/getting-started.html#_1-install-dependencies) with [Ruby plugin](https://github.com/asdf-vm/asdf-ruby) is preferred, but not required)

- [Ruby 2.7, 3.0, 3.1](https://asdf-vm.com/guide/getting-started.html#_5-install-a-version)

- [bundler](https://bundler.io/)

  ```bash
  gem install bundler
  ```

- [Task](https://taskfile.dev/installation/)

# Setup

- Clone [the repo](https://github.com/marian13/convenient_service).

  ```bash
  git clone git@github.com:marian13/convenient_service.git
  ```

- Navigate to it.
  
  ```bash
  cd convenient_service
  ```

- Install dependencies.

  ```bash
  task deps:install
  ```

# Linters

- [Rubocop](https://github.com/rubocop/rubocop)

  ```bash
  task rubocop
  ```

# Tests

- [RSpec](https://rspec.info/)

  ```bash
  task rspec
  ```

# Coverage

- [SimpleCov](https://github.com/simplecov-ruby/simplecov)

  ```bash
  task coverage:open
  ```

# Docs

- Generate docs with [SDoc](https://github.com/zzak/sdoc).
  ```bash
  task docs:generate
  ```

- Open docs.
  ```bash
  task docs:open
  ```

# Docker

Check [Docker Development](https://github.com/marian13/convenient_service/wiki/Development:-Docker-Development) wiki.
