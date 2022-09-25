# Prerequisites

- [Docker](https://www.docker.com/)

- [Task](https://taskfile.dev/installation/)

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
  task docker:build
  ```

# Build containers

- Ruby 2.7
  ```bash
  task docker:build:ruby_2.7
  ```

- Ruby 3.0
  ```bash
  task docker:build:ruby_3.0
  ```

- Ruby 3.1
  ```bash
  task docker:build:ruby_3.1
  ```

# Interactive bash in containers

- Ruby 2.7
  ```bash
  task docker:bash:ruby_2.7
  ```

- Ruby 3.0
  ```bash
  task docker:bash:ruby_3.0
  ```

- Ruby 3.1
  ```bash
  task docker:bash:ruby_3.1
  ```

**NOTE:** All bash commands listed above automatically create [volumes](https://docs.docker.com/storage/volumes/) under the hood. As a result, any changes in the source files from the host are immediately visible in the containers and vice versa. 

# Playground, linters, tests, coverage, docs, etc

Open an interactive bash and use the same commands as in the [Local Development](https://github.com/marian13/convenient_service/wiki/Development:-Local-Development) wiki.