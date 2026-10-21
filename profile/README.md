<p align="center">
  <a href="https://gooze.dev"><img src="https://raw.githubusercontent.com/gooze-dev/gooze/main/logo.png" alt="Gooze" width="420"></a>
</p>

<p align="center">
  <b>Mutation testing for Go.</b> Gooze makes small changes to your code and runs your tests to see which ones they catch.
</p>

<p align="center">
  <a href="https://gooze.dev">Website</a> ·
  <a href="https://gooze.dev/docs/quick-start/">Quick start</a> ·
  <a href="https://gooze.dev/docs/">Docs</a> ·
  <a href="https://gooze.dev/docs/comparison/">Compare Go mutation testing tools</a>
</p>

High coverage shows your tests run the code, not that they check it. Gooze flips a `<` to `<=`, a `+` to `-`, a `true` to `false`, and runs the tests of that package. If they still pass, the mutant survived and you've found a check your tests are missing.

```bash
go install gooze.dev/pkg/gooze@latest
gooze run ./...
gooze report view
```

## Projects

| Project | What it does |
| --- | --- |
| [gooze](https://github.com/gooze-dev/gooze) | The CLI. Per-file cache so re-runs test only what changed, sharding across CI jobs, shared baselines in any OCI registry, an interactive TUI. [Docs](https://gooze.dev/docs/) |
| [goozels](https://github.com/gooze-dev/goozels) | Language server for VS Code, Neovim and GoLand. Shows surviving mutants in your editor and runs one function from a code lens. [Docs](https://gooze.dev/docs/editor-support/) |
| [claude-plugin](https://github.com/gooze-dev/claude-plugin) | Claude Code plugin. Sets up Gooze, kills surviving mutants and adds Gooze to CI. [Docs](https://gooze.dev/docs/claude-code/) |
| [Vanity](https://github.com/gooze-dev/Vanity) | Source of [gooze.dev](https://gooze.dev): the website and docs. |

## Run it in CI

Ready-to-copy setups for [GitHub Actions](https://gooze.dev/docs/ci/github/), [GitLab CI](https://gooze.dev/docs/ci/gitlab/) and [Google Cloud Build](https://gooze.dev/docs/ci/cloud-build/).

## Why "Gooze"?

Go + ooze, after the [mutagen ooze](https://turtlepedia.fandom.com/wiki/Mutagen) in Teenage Mutant Ninja Turtles. It mutates your code to see if your tests notice.
