Maintenance of [GitHub Releases](https://github.com/marian13/convenient_service/releases) and [CHANGELOG.md](https://github.com/marian13/convenient_service/blob/main/CHANGELOG.md) is automated by [release-please](https://github.com/googleapis/release-please) and [release-please-action](https://github.com/google-github-actions/release-please-action).

- Merges to the `main` branch may create/update a [release PR](https://github.com/googleapis/release-please#whats-a-release-pr).

- Once the release PR is merged - a new GitHub Release and git tag are created and `CHANGELOG.md` and `version.rb` are updated.

- `CHANGELOG.md` is based on the [commit messages](https://github.com/googleapis/release-please#how-should-i-write-my-commits) that should follow [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) specification.

- In order to set the release version, [a commit with `Release-As`](https://github.com/googleapis/release-please#how-do-i-change-the-version-number) should be pushed to the release PR.
