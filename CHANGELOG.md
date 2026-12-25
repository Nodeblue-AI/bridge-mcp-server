# Changelog

## [0.5.0] - 2026-12-25

### Added
- **`tags_file` on all three tools**: Ignition project exports don't include tags, so nothing matched for a normal export. Pass a Tag Browser JSON export, or save it next to the project as `tags.json`, `<project>-tags.json`, or `<project>_tags.json`.
- `stats.unresolvedUdtPaths` counts UDT members whose OPC path depends on a parameter. They can't be matched yet and were previously not reported.

### Changed
- The tools explain how to export tags when there are none to read.
- Requires `ignition-mcp-server` 0.6.0 and `studio5000-mcp-server` 0.4.2 or later.
- README rewritten, with setup for Claude Code, Codex, Grok Build, Cursor, Claude Desktop, and VS Code.

### Fixed
- Results no longer go stale when either project or the tag export changes.
- UDT definitions are no longer treated as live tags.

## [0.4.0] - 2026-04-12

### Added
- Initial release of bridge-mcp-server
- **`correlate_projects`** — build full correlation map between Ignition SCADA and Studio 5000 L5X projects, matching OPC tags to PLC tags
- **`trace_tag`** — deep end-to-end trace of a single tag from Ignition config through OPC path to every line of PLC logic
- **`find_unmapped_tags`** — identify commissioning gaps (Ignition OPC tags with no PLC match, L5X tags with no Ignition reference)
- Convention-based OPC path → L5X tag name normalization (strips `ns=N;s=` prefix and `[ServerName]` brackets)
- Optional JSON mapping file for explicit overrides on complex setups
- Correlation index caching per project pair
- stdio and SSE transport support
- MIT license
