# Steve Kinney’s plugin marketplace

<img src="./assets/icon.png" width="96" height="96" alt="Steve Kinney marketplace icon">

Install these plugins for Claude Code and Codex from the `stevekinney` catalog. The source repositories publish their own versions. This repository contains the catalogs and the corresponding installable packages.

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
claude plugin marketplace add 'stevekinney/agent-plugins#main'
claude plugin install historian@stevekinney --scope project
claude plugin install peanut-gallery@stevekinney --scope project
claude plugin install loupe@stevekinney --scope project
claude plugin install brain-jar@stevekinney --scope user
```

Use `--scope user` on an install for availability across projects. To refresh the registered catalog, run `claude plugin marketplace update stevekinney`.

### Codex

```sh
codex plugin marketplace add stevekinney/agent-plugins --ref main
codex plugin add historian@stevekinney
codex plugin add peanut-gallery@stevekinney
codex plugin add loupe@stevekinney
codex plugin add brain-jar@stevekinney
```

To refresh the registered catalog, run `codex plugin marketplace upgrade stevekinney`. Open a fresh session after installing. Review Historian's hooks in Codex before capture, and follow the Peanut Gallery README to install its reviewers in a project.

## Upgrade installed plugins

In Claude Code, run `claude plugin marketplace update stevekinney`, then run `claude plugin update historian@stevekinney` with the corresponding plugin name and the original install scope. In Codex, run `codex plugin marketplace upgrade stevekinney` to refresh the catalog and update installed packages. Open a fresh session after the update.

## Move an existing installation

The catalog name changed from `lostgradient` to `stevekinney`. Each host treats the new suffix as a separate installed plugin ID. Record the versions and activation scopes before moving them. Close sessions using these plugins until the move is complete so both IDs cannot run the same hooks. For Historian, keep the existing data directory and project checkout. Its archive identity is independent of the marketplace.

### Claude Code migration

Use `claude plugin list --json` to record each existing install's scope and enabled state. Register the current catalog with the explicit `#main` ref so the CLI can distinguish it from a previous registration without a ref. Use the original registration scope. The example shows a project registration and install.

```sh
claude plugin marketplace add 'stevekinney/agent-plugins#main' --scope project
claude plugin marketplace list
claude plugin install historian@stevekinney --scope project
claude plugin list
claude plugin uninstall historian@lostgradient --scope project --keep-data
```

Confirm the added catalog is named `stevekinney` before installing. Repeat the install and uninstall for each plugin you use, substituting its original `user`, `project`, or `local` scope. If the original was disabled, disable the new ID at the same scope before reopening a session. If the earlier declaration already used exactly the same source and ref and Claude reuses `lostgradient`, save the inventory and remove that marketplace declaration before adding the new one. Retire the old `lostgradient` declaration only after its installs have been migrated in every scope that uses it.

### Codex migration

Record the installed entries with `codex plugin list --marketplace lostgradient --json` and save their activation settings from the active Codex user configuration and any trusted projects' `.codex/config.toml` files. Register from the explicit `main` ref, then install the plugins you use.

```sh
codex plugin marketplace add stevekinney/agent-plugins --ref main
codex plugin marketplace list
codex plugin add historian@stevekinney
```

`codex plugin add` enables the new ID at user scope. Move the original activation to the new ID in each applicable configuration layer before reopening Codex. For example, a project-only Historian install has `[plugins."historian@stevekinney"]` with `enabled = false` in the user configuration and `enabled = true` under the same key in the trusted project's configuration. Verify the new inventory from the trusted checkout and from outside it. Then remove the old install and retire its project keys. Repeat for each installed plugin and remove the old marketplace registration when no projects use it.

```sh
codex plugin list --marketplace stevekinney
codex plugin remove historian@lostgradient
```

If Codex reuses the old registration because it already points at the same source and explicit ref, save the inventory, remove that marketplace registration, and add the current catalog. Review Historian's hooks under the new plugin ID. Open fresh sessions after the move and check that Historian opens the same project history.

### Recovery

Keep a copy of the original settings until fresh sessions work. The last catalog under the old name is available in Git. Use that revision to recover an older package when needed. [Last lostgradient catalog](https://github.com/stevekinney/agent-plugins/tree/0168f1bdfa08f1f06520b2e46923f9aac8df20f7)

## Publish a plugin update

Start from the current remote `main`. Copy the tested package from its source repository's release into its catalog path and update that plugin's entries if needed. Compare the committed files and launcher modes with the tested artifact. Preserve the other plugin packages and both catalog names. Recheck the remote head before a fast-forward push so concurrent plugin releases retain each other's changes.
