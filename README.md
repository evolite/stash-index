# stash-index

[![Build index](https://github.com/evolite/stash-index/actions/workflows/build.yml/badge.svg)](https://github.com/evolite/stash-index/actions/workflows/build.yml) [![CodeQL](https://github.com/evolite/stash-index/actions/workflows/github-code-scanning/codeql/badge.svg)](https://github.com/evolite/stash-index/actions/workflows/github-code-scanning/codeql) [![Dependabot enabled](https://img.shields.io/badge/Dependabot-enabled-brightgreen?logo=dependabot)](https://github.com/evolite/stash-index/security) [![License](https://img.shields.io/github/license/evolite/stash-index)](https://github.com/evolite/stash-index/blob/HEAD/LICENSE)

The plugin index for my Stash plugins. In Stash, add this under **Settings → Plugins → Available Plugins**:

https://evolite.github.io/stash-index/index.yml

It is rebuilt from each plugin's latest **GitHub release**, on a 15-minute schedule (GitHub often runs it later) and on pushes to `plugins.yml`/`build_index.py`. See `build_index.py`.

The plugins' release workflows also still update the older index at https://surging9143.codeberg.page/index.yml.

Names and descriptions are kept in `index.yml`; version, date, download URL and sha256 come from the release.
Plugins that haven't been released from GitHub yet keep their existing entry. To add a plugin, add its entry to `index.yml`
(id, name, description, any version/path) and a line to `plugins.yml`.
