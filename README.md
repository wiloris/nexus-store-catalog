# Nexus Store catalog

The Nexus OS Store reads [`catalog.json`](catalog.json) from `main` on startup and on Refresh. Commit edits to `main` to make them available to existing installations.

## Adding an app

1. Choose an existing category or add a unique category `id` and `title` with `en`, `ru`, and `es` translations.
2. Add a unique app `id`, a display `name`, a `category` referencing that ID, and a `description` with all three translations. Use an icon theme name for `icon` and a single executable name for `bin`.
3. Use `installer` and `package` to select an APT package, an npm registry package, a pipx project, or a Go command path with an explicit version such as `@latest`. Set `terminal` to `true` for CLI tools that open in GNOME Console.
4. Check Debian app packages with `apt-cache policy` in the Debian 13 ARM64 guest. Set `optional` to `true` for entries intended for guests with additional or newer package sources. The Store checks availability against the active guest package indexes.

Keep `version` at `1` for additions and metadata edits. IDs are lowercase letters, digits, and hyphens. Package identifiers must match `^[@a-zA-Z0-9][a-zA-Z0-9/@._+-]*$` and the selected installer’s package format. Catalog entries supply package identifiers and executable names. The Store builds installer arguments locally.
