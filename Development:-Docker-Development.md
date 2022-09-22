# Prerequisites

- [Docker](https://www.docker.com/)

- Ruby version manager ([asdf](https://asdf-vm.com/) with [Ruby plugin](https://github.com/asdf-vm/asdf-ruby) is preferred, but not required)

- Latest [Ruby](https://www.ruby-lang.org/en/)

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

# Setup

- Clone the repo.

  ```bash
  git clone git@github.com:marian13/convenient_service.git
  ```

- Navigate to it.
  
  ```bash
  cd convenient_service
  ```

- Build Docker images.

  ```bash
  bundle exec rake docker:build
  ```

# Build containers

- Ruby 2.7
  ```bash
  bundle exec rake docker:ruby_2.7:build
  ```

- Ruby 3.0
  ```bash
  bundle exec rake docker:ruby_3.0:build
  ```

- Ruby 3.1
  ```bash
  bundle exec rake docker:ruby_3.1:build
  ```

# Interactive bash in containers

- Ruby 2.7
  ```bash
  bundle exec rake docker:ruby_2.7:bash
  ```

- Ruby 3.0
  ```bash
  bundle exec rake docker:ruby_3.0:bash
  ```

- Ruby 3.1
  ```bash
  bundle exec rake docker:ruby_3.1:bash
  ```

**NOTE:** All bash commands listed above automatically create [volumes](https://docs.docker.com/storage/volumes/) under the hood. As a result, any changes in the source files from the host are immediately visible in the containers and vice versa. 

# Linters, tests, coverage, docs, etc

Open an interactive bash and use the same commands as in the [Local Development](https://github.com/marian13/convenient_service/wiki/Development:-Local-Development) wiki.