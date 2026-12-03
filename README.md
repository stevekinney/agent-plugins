# Lost Gradient plugin marketplace

<img src="./assets/icon.png" width="96" height="96" alt="Lost Gradient marketplace icon">

Install Lost Gradient plugins for Claude Code and Codex from this catalog. The source repositories publish their own versions. This repository contains the catalogs and the corresponding installable packages.

| Plugin | Hosts | Source |
| --- | --- | --- |
| Historian | Claude Code and Codex | [Historian](https://github.com/stevekinney/historian) |
| Peanut Gallery | Claude Code and Codex | [Peanut Gallery](https://github.com/stevekinney/peanut-gallery) |
| Loupe | Claude Code and Codex | [Loupe](https://github.com/stevekinney/loupe) |
| Brain Jar | Claude Code and Codex | [Brain Jar](https://github.com/stevekinney/brain-jar) |

## Install

Register the marketplace once for each host. Run the project-scoped installs from the project that will use the plugins. Run the install lines for the plugins you want.

### Claude Code

```sh
claude plugin marketplace add stevekinney/agent-plugins
claude plugin install historian@lostgradient --scope project
claude plugin install peanut-gallery@lostgradient --scope project
claude plugin install loupe@lostgradient --scope project
claude plugin install brain-jar@lostgradient --scope user
```

Use `--scope user` on an install for availability across projects. To refresh the registered catalog, run `claude plugin marketplace update lostgradient`.

### Codex

```sh
codex plugin marketplace add stevekinney/agent-plugins
codex plugin add historian@lostgradient
codex plugin add peanut-gallery@lostgradient
codex plugin add loupe@lostgradient
codex plugin add brain-jar@lostgradient
```

To refresh the registered catalog, run `codex plugin marketplace upgrade lostgradient`. Open a fresh session after installing. Review Historian's hooks in Codex before capture, and follow the Peanut Gallery README to install its reviewers in a project.

## Upgrade installed plugins

In Claude Code, run `claude plugin marketplace update lostgradient`, then run `claude plugin update historian@lostgradient` with the corresponding plugin name and the original install scope. In Codex, run `codex plugin marketplace upgrade lostgradient` to refresh the catalog and update installed packages. Open a fresh session after the update.

## Move an existing installation

The marketplace is still named `lostgradient`, and plugin identifiers are unchanged. If `plugin marketplace list` shows `stevekinney/historian` or `stevekinney/lostgradient-plugins` as the catalog source, change that registration in place. This preserves installed versions, plugin activation, and Historian archives. Close active host sessions before changing their settings. Catalogs from a local ZIP or managed configuration have their own registration settings.

### Claude Code migration

In the settings file that declares the old marketplace, find `extraKnownMarketplaces.lostgradient.source`. This is usually `~/.claude/settings.json` for a user registration or `.claude/settings.json` for a project registration. Set the source object to the following value and preserve the surrounding settings.

```json
{ "source": "github", "repo": "stevekinney/agent-plugins" }
```

Register the new source at the same scope. For a user registration:

```sh
claude plugin marketplace add stevekinney/agent-plugins --scope user
claude plugin marketplace list
claude plugin list
```

Use `--scope project` or `--scope local` for a registration at that scope. For `--scope project` or `--scope local`, run the command from the original project.

### Codex migration

In `~/.codex/config.toml` or the active `CODEX_HOME` configuration, update the existing marketplace table. Preserve the plugin and project tables.

```toml
[marketplaces.lostgradient]
source_type = "git"
source = "https://github.com/stevekinney/agent-plugins.git"
```

If present, remove the previous `ref = "marketplace"` from this table so the catalog uses the new repository's default branch. Refresh the source and check the installation.

```sh
codex plugin marketplace upgrade lostgradient
codex plugin marketplace list
codex plugin list --marketplace lostgradient
```

### Rollback

Restore the previous source in the same settings entry, including its original ref if one was set. In Claude Code, add that source again at the original scope. In Codex, run `codex plugin marketplace upgrade lostgradient` again. The old catalog remains available as a snapshot.

## Publish a plugin update

Start from the current remote `main`. Copy the tested package from its source repository's release into its catalog path and update that plugin's entries if needed. Compare the committed files and launcher modes with the tested artifact. Preserve the other plugin packages and both catalog names. Recheck the remote head before a fast-forward push so concurrent plugin releases retain each other's changes.
