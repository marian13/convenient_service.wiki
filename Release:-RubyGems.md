# How to release to RubyGems?

- Make sure you are familiar with the [Release: GitHub Release and CHANGELOG](https://github.com/marian13/convenient_service/wiki/Release:-GitHub-Release-and-CHANGELOG).

- Open a [release PR](https://github.com/marian13/convenient_service/pulls?q=is%3Apr+release).

- Read its description carefully.

- Remove unnecessary commit messages from the release PR description.

- Remove unnecessary commit messages from `CHANGELOG.md` (you can do it even in the GitHub web editor). 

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

- Run `task release`.
  ```
  task release
  ```

- Congratulations! You have just released a new Convenient Service version to RubyGems.





