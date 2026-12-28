# stash-index

[![Build index](https://github.com/evolite/stash-index/actions/workflows/build.yml/badge.svg)](https://github.com/evolite/stash-index/actions/workflows/build.yml) [![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/evolite/stash-index/badge)](https://scorecard.dev/viewer/?uri=github.com/evolite/stash-index) [![Quality gate](https://sonar.slashdir.net/api/project_badges/measure?project=stash-index&metric=alert_status&token=sqb_27d44c863dd68cbdef7d682980b6309c40e825bf)](https://sonar.slashdir.net/dashboard?id=stash-index) [![Security rating](https://sonar.slashdir.net/api/project_badges/measure?project=stash-index&metric=security_rating&token=sqb_27d44c863dd68cbdef7d682980b6309c40e825bf)](https://sonar.slashdir.net/dashboard?id=stash-index)

The plugin index for my Stash plugins. In Stash, add this under **Settings → Plugins → Available Plugins**:

https://evolite.github.io/stash-index/index.yml

It is rebuilt from each plugin's latest **GitHub release**: as the last step of every release (the `publish` action, with the repo's `STASH_INDEX_KEY` secret), on pushes to `plugins.yml`/`build_index.py`, and on a schedule as a fallback. See `build_index.py`.

The plugins' release workflows also still update the older Codeberg index, for people who added it earlier.

Names and descriptions are kept in `index.yml`; version, date, download URL and sha256 come from the release.
Plugins that haven't been released from GitHub yet keep their existing entry. To add a plugin, add its entry to `index.yml`
(id, name, description, any version/path) and a line to `plugins.yml`.
