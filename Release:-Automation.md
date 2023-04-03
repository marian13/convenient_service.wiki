Maintenance of [GitHub Releases](https://docs.github.com/en/repositories/releasing-projects-on-github/managing-releases-in-a-repository), [git tags](https://git-scm.com/docs/git-tag), [version.rb](https://github.com/marian13/convenient_service/blob/main/lib/convenient_service/version.rb) and [CHANGELOG.md](https://github.com/marian13/convenient_service/blob/main/CHANGELOG.md) is automated by [release-please](https://github.com/googleapis/release-please) and [release-please-action](https://github.com/google-github-actions/release-please-action).

- Merges to the `main` branch may create/update a [release PR](https://github.com/googleapis/release-please#whats-a-release-pr).

- Once the release PR is merged - a new [GitHub Releases](https://github.com/marian13/convenient_service/releases) and [git tag](https://github.com/marian13/convenient_service/tags) are created.

  <img width="720" alt="Screenshot 2022-11-29 at 21 10 12" src="https://user-images.githubusercontent.com/22632866/204624471-346172da-6e1f-4643-8dcc-db135107c16e.png">

- Also `CHANGELOG.md` and `version.rb` are updated.

  <img width="720" alt="Screenshot 2022-11-29 at 21 18 09" src="https://user-images.githubusercontent.com/22632866/204625484-d678b326-400f-4113-bc9c-f0a488243285.png">

- `CHANGELOG.md` is based on the [commit messages](https://github.com/googleapis/release-please#how-should-i-write-my-commits) that should follow [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) specification.

- In order to set the release version, [a commit with `Release-As`](https://github.com/googleapis/release-please#how-do-i-change-the-version-number) should be pushed to the release PR.

- See [Release: RubyGems](https://github.com/marian13/convenient_service/wiki/Release:-RubyGems) for further instructions.
