### Buildah

This repository contains a reusable component that uses [semantic-release](https://github.com/semantic-release/semantic-release) to provide automated version management.

### Usage

``` yaml
include:
  - component: $CI_SERVER_FQDN/components/semantic-release/semantic-release@<VERSION>
```
where <VERSION> is the latest released tag or `main`.
