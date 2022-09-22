# Prerequisites

- Ruby version manager ([asdf](https://asdf-vm.com/) with [Ruby plugin](https://github.com/asdf-vm/asdf-ruby) is preferred, but not required)

- [Ruby 2.7, 3.0, 3.1](https://www.ruby-lang.org/en/)

- [bundler](https://bundler.io/)

  ```bash
  gem install bundler
  ```

- [rake](https://github.com/ruby/rake)

  ```bash
  gem install rake
  ```

- `bundle exec rake` alias (optional)
  ```bash
  alias rk='bundle exec rake'
  ```

# Initial setup

- Clone the repo.

  ```bash
  git clone git@github.com:marian13/convenient_service.git
  ```

- Navigate to it.
  
  ```bash
  cd convenient_service
  ```

- Install dependencies.

  ```bash
  bundle exec rake deps:install
  ```

# Linters

- Rubocop

  ```bash
  bundle exec rake rubocop
  ```

# Tests

- RSpec

  ```bash
  bundle exec rake rspec
  ```

# Coverage

- SimpleCov

  ```bash
  bundle exec rake coverage:open
  ```

# Docker

Check [Docker Development](https://github.com/marian13/convenient_service/wiki/Development:-Docker-Development) wiki.
