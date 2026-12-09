# setup-countermark

GitHub Action that installs [Countermark](https://countermark.sh) and adds it to `PATH` on Linux, macOS and Windows runners.

```yaml
- uses: countermark-dev/setup-countermark@v1
- run: countermark run --gate 75
```

The `comment` action posts the score on the pull request:

```yaml
- uses: countermark-dev/setup-countermark/comment@v1
```

Not released yet. Full docs: [GitHub Actions](https://countermark.sh/docs/github-actions).
