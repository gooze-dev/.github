<p align="center">
  <a href="https://gooze.dev">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/gooze-mark.svg">
      <img src="assets/gooze-mark-light.svg" alt="Gooze" width="96" height="96">
    </picture>
  </a>
</p>

<h1 align="center">Gooze</h1>

<p align="center">
  <b>Test your tests.</b> Mutation testing for Go.
</p>

<p align="center">
  <a href="https://gooze.dev">gooze.dev</a> ·
  <a href="https://gooze.dev/docs/quick-start/">Quick start</a> ·
  <a href="https://gooze.dev/docs/">Docs</a> ·
  <a href="https://gooze.dev/docs/roadmap/">Roadmap</a>
</p>

Coverage shows which lines ran. Gooze injects small, deliberate bugs into your
code, one at a time, and shows every one your tests miss, with the file, line
and diff.

```bash
go install gooze.dev/pkg/gooze@latest
```

## Projects

- [gooze](https://github.com/gooze-dev/gooze): the CLI. Incremental cache, CI sharding, shared baselines in any OCI registry.
- [goozels](https://github.com/gooze-dev/goozels): language server. Surviving mutants in VS Code, Neovim and GoLand.
- [claude-plugin](https://github.com/gooze-dev/claude-plugin): Claude Code plugin. Sets up Gooze, kills surviving mutants, adds it to CI.
- [Vanity](https://github.com/gooze-dev/Vanity): source of [gooze.dev](https://gooze.dev), the website and docs.

Everything else, from CI setups to configuration, lives on [gooze.dev](https://gooze.dev/docs/).
