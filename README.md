# .github

[Copied from home-operations/.github](https://github.com/home-operations/.github)

## Mise Tasks

mise caches the [image build tasks](mise/image.toml) from `main`. Run `mise cache clear remote-git-tasks-cache` to fetch changes on the next run.

## Renovate

Repositories extend `local>imagegenius/.github:renovate-config`, the preset in [`renovate-config.json`](renovate-config.json). Rules for a single repository belong in its own `.renovaterc.json5`.
