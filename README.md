# Lode Community Plugins

This is the catalog for third-party [Lode](https://github.com/lode-notes/lode) plugins. Each author publishes their plugin from their own repository.

The [community catalog](catalog.json) is empty. There are no listings in **Settings → Community plugins → Browse community** yet. Lode-maintained plugins have a [separate catalog](https://github.com/lode-notes/official-plugins).

## Build and test a plugin

1. Copy the [TypeScript starter](https://github.com/lode-notes/lode/tree/main/templates/github-plugin) to its own repository. Use Node.js 22.13 or later and run `npm ci`.
2. Give the plugin a stable `publisher.plugin-name` ID and set `"apiVersion": 15` in `manifest.json`. Declare its commands, panels, or other contributions and request the permissions they use.
3. Match those hooks in the default export from `src/index.ts` using `CommunityPluginModuleV15`. For trusted WebView hooks, declare `app:trusted` and export `activate` from `src/webview.ts` using `TrustedPluginContextV15`. See the [development guide](https://github.com/lode-notes/lode/blob/main/templates/github-plugin/DEVELOPMENT.md).
4. Run `npm run check` and `npm test`. In a disposable project, open **Settings → Community plugins → Install from file**, choose the `.lode-plugin` in `dist/`, and grant the permissions for that project. Try the feature with grants enabled and denied. Test every platform you advertise.

Current Lode releases use Plugin API v15. If you maintain an older plugin, publish a v15 package under the same plugin ID and publisher repository so existing installs can update. Users approve project access for the upgraded package.

### Support multiple languages

Wrap plugin-authored UI text in `t(...)`, including labels, errors, notices, tooltips and accessibility text. In the starter, use `const t = translator(settings?.language)` and then `await notice(t('Reading list'))`. Leave user input and IDs unchanged.

Keep one JSON dictionary per language **in your plugin repository**, for example `src/locales/es.json` with `{ "Reading list": "Lista de lectura" }`. Import it in `src/i18n.ts` and add its code to the **Plugin language** options in `manifest.json`. Use [Google Translate](https://translate.google.com/) for a first draft and review the result in context. The [starter’s localization guide](https://github.com/lode-notes/lode/tree/main/templates/github-plugin#localize-your-plugin-interface) shows how to bundle translations and test English fallback. The catalog uses the title and description you publish in the manifest.

## Publish a release

Set the first release version in `manifest.json`. For updates, increment that version and keep the plugin ID and publishing repository stable.

The [current starter workflow](https://github.com/lode-notes/lode/tree/main/templates/github-plugin#publish-a-plugin) can release automatically from your plugin repository. Set the repository Actions variable `LODE_AUTO_RELEASE` to `true` and merge the ready version to `main`. GitHub Actions runs the tests, creates the `v<version>` tag, and publishes the tested `.lode-plugin` and `catalog-entry.json` assets. You can also push a matching `v<version>` tag. With an older starter, keep using tags or copy the current workflow and enable the variable.

## Submit a plugin

1. Document what the plugin does, which platforms it supports, and which grants it needs. Link the public GitHub Release in the repository you control and keep the package asset immutable. You can submit a listing even if the package's source isn't public.
2. Open a pull request to this repository for each new listing or update. Copy the release’s `catalog-entry.json` object into the `plugins` array in `catalog.json`. For an update, replace your existing entry with the same plugin ID and repository. Include the release link and summarize the changes.
3. Maintainers check the ID, publisher, release, and checksum before merging. Users can refresh the catalog in Lode after the merge.

The listing's `id`, `version`, and `apiVersion` must match the package manifest. The `repository`, `tag`, `asset`, and `sha256` pin its exact download. An optional `image` must be named `gallery.png`, `gallery.jpg`, `gallery.jpeg`, or `gallery.webp` and be present at the root of the release tag.

Declare tested phone support with `"mobile"` in the manifest’s `platforms` array. See the [Plugin API compatibility matrix](https://docs.lodenotes.com/settings/plugin-compatibility/) for host and platform requirements. Porting an existing plugin? See the [Obsidian migration guide](https://docs.lodenotes.com/settings/migrate-obsidian-plugin/).

## Deliver in-place updates

Lode checks the catalog that supplied the installed plugin. You don't need updater code, an `.exe`, a ZIP, or a separate update feed. Ask users to install through **Settings → Community plugins** so Lode knows which catalog and publisher to check.

For example, to ship `1.2.4` after `1.2.3`:

1. Keep the manifest `id` and GitHub `owner/repo` unchanged. Set `"version": "1.2.4"` in `manifest.json`, test, and merge to `main` with `LODE_AUTO_RELEASE=true` as described above.
2. Open the generated `v1.2.4` release. Use its `catalog-entry.json` unchanged to replace the existing listing in a [catalog pull request](#submit-a-plugin). The workflow already calculated the SHA-256 for the `.lode-plugin`. Never replace a published asset; bump the version again for a fix.
3. After the PR merges, test from a catalog install of `1.2.3`. Choose **Check for plugin updates** and verify the version change before choosing **Update**. Check your settings and any project access prompts. Users can also enable automatic checks; installation still requires a click.

Publishing a GitHub release alone doesn’t change the reviewed catalog. Users who installed from a file can install the newer `.lode-plugin` with **Install from file**.

## Report a listing

Open a GitHub issue here for broken or misleading listings. Maintainers can unlist a plugin or add an affected package checksum to `blocked`. The app applies catalog changes when it next refreshes.
