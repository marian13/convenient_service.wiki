# Prerequisites

- Ruby version manager ([asdf](https://asdf-vm.com/) with [Ruby plugin](https://github.com/asdf-vm/asdf-ruby) is preferred, but not required)

- [Ruby 2.7, 3.0, 3.1](https://www.ruby-lang.org/en/)

- [bundler](https://bundler.io/)

- [rake](https://github.com/ruby/rake)

- rake alias (optional)
  ```bash
  alias rk='bundle exec rake'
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
