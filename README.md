# Moved to `sbetdev2/actions`

This action now lives at
[`sbetdev2/actions/deploy/environment-matrix`](https://github.com/sbetdev2/actions/tree/master/deploy/environment-matrix).
The code is the same, and the new location has real tests and a CI check that
`dist/` stays in sync with `src/`. This repository is archived.

Replace

```yaml
uses: sbetdev2/action-environment@master
```

with

```yaml
uses: sbetdev2/actions/deploy/environment-matrix@environment-matrix/v1
```

The existing `@master` reference keeps working while the repo is archived, but
nothing here will be updated again.
