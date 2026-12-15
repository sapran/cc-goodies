## 1. Remove the plugins

- [x] 1.1 Delete `plugins/project-scope/` and `plugins/gpt-search/`.
- [x] 1.2 Remove both entries from `.claude-plugin/marketplace.json`, update its lineup description, and bump the marketplace version to `0.17.0`.
- [x] 1.3 Update the current plugin lineup and usage in `README.md` and `CLAUDE.md`.
- [x] 1.4 Add the removals to the `0.17.0` entry in `CHANGELOG.md` without editing earlier entries.
- [x] 1.5 Uninstall the Skillshare-managed `project-scope` skill from this Mac and verify it is no longer served by Skillshare-managed targets. Leave project settings and search caches alone.

## 2. Verify and archive

- [x] 2.1 Verify the marketplace manifest parses and registers exactly the six remaining plugins, and the active docs no longer advertise either retired plugin.
- [x] 2.2 Validate the OpenSpec change with `openspec validate discontinue-project-scope-and-gpt-search --strict`.
- [x] 2.3 Archive the change with `openspec archive discontinue-project-scope-and-gpt-search --yes`. Verify the updated requirements and that the three retired published spec files are gone. Use `rmdir` if archive leaves any of their empty capability directories behind.

## 3. Deliver

- [x] 3.1 Commit the change and its archive on `develop`, excluding unrelated local files.
- [x] 3.2 Push `develop` and verify the remote branch points to the delivered commit.
