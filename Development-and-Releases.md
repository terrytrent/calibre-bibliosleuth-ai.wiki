# Development and releases

The source repository is organized into plugin code, tests, documentation, assets, packaging scripts, and CI configuration. Start with the root `README.md`, `AGENTS.md`, and `Makefile`.

Common commands:

```sh
make test
make lint
make security
make build
make install
```

The build downloads the pinned `defusedxml` dependency, verifies its hash, and vendors only the runtime package into the distributable ZIP. Third-party source is not committed to the repository.

Continuous integration runs tests, package validation, Ruff, Qlty, Bandit, dependency auditing, Trivy, and CodeQL. Tagged releases build the plugin and publish the ZIP through GitHub Actions. Main-branch releases are protected and signed according to project policy.

- [Contributing](https://github.com/terrytrent/calibre-bibliosleuth-ai/blob/main/CONTRIBUTING.md)
- [Changelog](https://github.com/terrytrent/calibre-bibliosleuth-ai/blob/main/CHANGELOG.md)
- [Release artifacts](https://github.com/terrytrent/calibre-bibliosleuth-ai/releases)
