# action apt cache

Github / Forgejo action which caches packages installed by apt.

## Quick Start

This will cache the packages listed below.

```yaml
- uses: https://github.com/tronikelis/action-apt-cache@master
  with:
    packages: clang nvidia-cuda-dev libavcodec-dev
```

## Inputs

- `packages (required)`: The packages to cache and install
- `key (optional)`: An extra cache key to invalidate packages earlier, default cache is the packages ran through sha256

## Outputs

- `cache-hit`: Same as `actions/cache`
