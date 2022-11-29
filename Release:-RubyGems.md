# How to release to RubyGems?

- Make sure you are familiar with the [Release: Automation](https://github.com/marian13/convenient_service/wiki/Release:-Automation) wiki.

- Open a [release PR](https://github.com/marian13/convenient_service/pulls?q=is%3Apr+release).

  <img width="720" alt="Screenshot 2022-11-29 at 20 57 40" src="https://user-images.githubusercontent.com/22632866/204631667-f1bfc65f-4722-4f63-b6f6-89c96801f7ef.png">

- Remove unnecessary commit messages from the release PR description.

- Remove unnecessary commit messages from `CHANGELOG.md` (you can do it even in the [GitHub web editor](https://docs.github.com/en/codespaces/the-githubdev-web-based-editor)). 

  <img width="720" alt="Screenshot 2022-11-29 at 21 00 15" src="https://user-images.githubusercontent.com/22632866/204621753-c1a54228-8fe9-4977-8170-ebd6ca94e1eb.png">

- Merge the release PR.

- Navigate to the project folder locally.
  ```bash
  cd ~/Projects/convenient_service
  ```

- Checkout to the `main` branch.
  ```bash
  git checkout main
  ```

- Pull the latest changes.
  ```
  git pull -u origin main
  ```

- Run `task release` (it uses [gem-release](https://github.com/svenfuchs/gem-release) under the hood).
  ```
  task release
  ```

  <img width="720" alt="Screenshot 2022-11-29 at 20 40 38" src="https://user-images.githubusercontent.com/22632866/204619907-d0e34bd9-0f9a-47be-9ade-dbcf57d20570.png">

  
  <img width="720" alt="Screenshot 2022-11-29 at 20 40 42" src="https://user-images.githubusercontent.com/22632866/204619940-311f24b8-b282-4141-8edb-4c391e86bc8b.png">


- Congratulations! You have just released a new [Convenient Service](https://github.com/marian13/convenient_service) [version](https://github.com/marian13/convenient_service/blob/main/lib/convenient_service/version.rb) to [RubyGems](https://rubygems.org/gems/convenient_service).





