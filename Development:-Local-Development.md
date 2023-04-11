# Prerequisites

- Ruby version manager ([asdf](https://asdf-vm.com/guide/getting-started.html#_1-install-dependencies) with [Ruby plugin](https://github.com/asdf-vm/asdf-ruby) is preferred, but not required)

- [Ruby 2.7, 3.0, 3.1](https://www.ruby-lang.org/en/)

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

# Playground

- [irb](https://github.com/ruby/irb) with without any external dependencies.

  ```bash
  task playground
  ```

  or

  ```bash
  task playground:standard
  ```

- irb with all external dependencies.

  ```bash
  task playground:all
  ```

- irb with Rails 5.2.

  ```bash
  task playground:rails_5.2
  ```

- irb with Rails 6.0.

  ```bash
  task playground:rails_6.0
  ```

- irb with Rails 6.1.

  ```bash
  task playground:rails_6.1
  ```

- irb with Rails 7.0.

  ```bash
  task playground:rails_7.0
  ```

- irb with Dry.

  ```bash
  task playground:dry
  ```

**NOTE:** Do not use `cmd + c` (`ctrl + c`) to exit from irb. Prefer `exit`, `quit` or `cmd + d` (`ctrl + d`). Check the following picture:

<img width="960" alt="Screenshot 2022-09-25 at 10 26 44" src="https://user-images.githubusercontent.com/22632866/192133217-101fd3de-bfbc-43d2-82a2-044e013adf46.png">

# Linters

- Lint all files by [Rubocop](https://github.com/rubocop/rubocop).

  ```bash
  task rubocop
  ```

  ```bash
  alias tl="task lint"
  ```

  ```bash
  tl
  ```

- Lint a single file by [Rubocop](https://github.com/rubocop/rubocop).
  ```bash
  task rubocop -- lib/convenient_service/configs/standard.rb
  ```

# Tests

- Run all tests and specs.
  ```bash
  task test
  ```

- Run all specs ([RSpec](https://rspec.info/)).

  ```bash
  task rspec
  ```

  ```bash
  alias tr="task rspec"
  ```
  
  ```bash
  tr
  ```

- Run Standard specs.

  ```bash
  task rspec:standard
  ```

- Run Rails 5.2 specs.

  ```bash
  task rspec:rails_5.2
  ```

- Run Rails 6.0 specs.

  ```bash
  task rspec:rails_6.0
  ```

- Run Rails 6.1 specs.

  ```bash
  task rspec:rails_6.1
  ```

- Run Rails 7.0 specs.

  ```bash
  task rspec:rails_7.0
  ```

- Run Dry specs.

  ```bash
  task rspec:dry
  ```

- Run a single spec file.
  ```bash
  task rspec -- spec/lib/convenient_service/configs/standard_spec.rb
  ```

  ```bash
  task rspec:rails_5.2 -- spec/lib/convenient_service/configs/standard_spec.rb
  ```

- Run a single spec.
  ```bash
  task rspec -- spec/lib/convenient_service/configs/standard_spec.rb:91
  ```

- Run a single spec with logs.
  ```bash
  CONVENIENT_SERVICE_LOGGER_LEVEL=debug CONVENIENT_SERVICE_LOGGER_ENABLE_COLORS=true task rspec -- spec/lib/convenient_service/examples/standard/request_params/services/prepare_spec.rb:130
  ```

- Run minitests.
  ```bash
  task minitest
  ```

- Run a single minitest file.
  ```bash
  task minitest -- test/lib/convenient_service/support/gems/rspec_test.rb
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

# Release

- Bump a new gem version, create a corresponding [git tag](https://git-scm.com/book/en/v2/Git-Basics-Tagging), and deploy to the [RubyGems](https://rubygems.org/) (using [gem-release](https://github.com/svenfuchs/gem-release))
  
  Check 

  ```bash
  task release:major
  ```

  ```bash
  task release:minor
  ```

  ```bash
  task release:patch
  ```
  
  Check [Release: New Version](https://github.com/marian13/convenient_service/wiki/Release:-New-Version) wiki for detailed info.


# Docker

Check [Docker Development](https://github.com/marian13/convenient_service/wiki/Development:-Docker-Development) wiki.

# More tasks

Check [Taskfile.yml](https://github.com/marian13/convenient_service/blob/main/Taskfile.yml) for the full list of possible tasks.
