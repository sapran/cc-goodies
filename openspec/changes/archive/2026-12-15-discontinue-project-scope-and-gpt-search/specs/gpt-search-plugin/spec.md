## REMOVED Requirements

### Requirement: Plugin packaging

**Reason**: The marketplace no longer ships the plugin, skill, or slash-command alias.
**Migration**: Uninstall any existing copy with `/plugin uninstall gpt-search@cc-goodies`.

### Requirement: Codex MCP prerequisite and graceful degradation

**Reason**: No marketplace plugin uses Codex MCP for this search workflow after removal.
**Migration**: Keep any separately configured Codex MCP server if other tools still use it.

### Requirement: Research, cache reuse, and caching behavior

**Reason**: The retired skill no longer runs searches or manages a project-local cache.
**Migration**: Existing `.claude/cache/search/` files remain available to read or remove manually.

### Requirement: Marketplace registration and documentation mirroring

**Reason**: Current marketplace metadata and documentation no longer advertise the plugin.
**Migration**: Refresh the marketplace catalog to see the current lineup.

### Requirement: Install and uninstall symmetry

**Reason**: There is no current installation path for the retired plugin.
**Migration**: Uninstall any existing copy with `/plugin uninstall gpt-search@cc-goodies`. Cache cleanup remains optional and separate.
