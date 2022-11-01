### Follow the PR title pattern

Make sure your PR title matches the following [pattern](https://rubular.com/r/41EkH64489Nz81):

```
CS-\d+_short_description
```

`CS` means Convenient Service.

`-` dash separator between `CS` and `\d+`, for example, `CS-9`.

`\d+` - issue number if you have one or the first letter of your name 🙂. 

`_` - underscore separator between `CS-\d` and short description.

`short_description` - anything that makes sense in the context of PR, words are split by underscores.

**Examples:**

```
CS-7_use_three_dots
```

```
CS-8_methods_middlewares_callers_specs
````

```
CS-Y_conjunction_procs_evaluation
```

### Follow Conventional Commits for commit messages

- [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/).

- [Rules](https://github.com/conventional-changelog/commitlint/tree/master/%40commitlint/config-conventional#rules).

- [The Angular convention](https://github.com/angular/angular/blob/22b96b9/CONTRIBUTING.md#-commit-message-guidelines).

Commit scope can be any lib component like in `feat(core)`, `refactor(utils)`, `fix(support)`, plugin names - `perf(has_result)`, `test(normalizes_env)`, specific files - `docs(README)`, `chore(gemspec)`, etc.

That is not so important if you create a new tag, make sure the whole commit message makes sense.