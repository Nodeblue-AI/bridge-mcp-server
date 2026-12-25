# bridge-mcp-server

> An MCP server that matches Ignition tags to the Studio 5000 logic behind them.

[![PyPI](https://img.shields.io/pypi/v/bridge-mcp-server.svg)](https://pypi.org/project/bridge-mcp-server/)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](https://github.com/Nodeblue-AI/bridge-mcp-server/blob/main/LICENSE)
[![Python 3.10+](https://img.shields.io/badge/python-3.10+-blue.svg)](https://www.python.org/downloads/)
[![MCP](https://img.shields.io/badge/protocol-MCP-green.svg)](https://modelcontextprotocol.io/)

> Built by [Nodeblue](https://www.nodeblue.ai), an independent applied research lab. [Nexus](https://www.nodeblue.ai/nexus), our research system for understanding control systems, was first built on these connectors.

### The Nodeblue open-source connectors

| Connector | What it does |
|---|---|
| [studio5000-mcp-server](https://github.com/Nodeblue-AI/studio5000-mcp-server) | Rockwell/Allen-Bradley Studio 5000 — parse L5X exports: tags, UDTs, routines, AOIs, cross-references |
| [ignition-mcp-server](https://github.com/Nodeblue-AI/ignition-mcp-server) | Ignition SCADA — views, scripts, tags, UDTs, alarms, live gateway read/write |
| **bridge-mcp-server** (this repo) | Correlates Ignition SCADA tags with Studio 5000 PLC logic end-to-end |

---

## What This Does

`bridge-mcp-server` connects [ignition-mcp-server](https://github.com/Nodeblue-AI/ignition-mcp-server) and [studio5000-mcp-server](https://github.com/Nodeblue-AI/studio5000-mcp-server) via the [Model Context Protocol](https://modelcontextprotocol.io/). It gives AI agents the ability to:

- **Correlate**: build a full tag-by-tag map between an Ignition SCADA project and a Studio 5000 L5X PLC export
- **Trace**: follow a single tag end-to-end from Ignition config → OPC item path → L5X tag → every rung of PLC logic that references it
- **Find gaps**: identify commissioning mismatches: Ignition OPC tags with no PLC counterpart, and L5X tags with no Ignition reference

It maps Ignition OPC tag paths to L5X tag names using convention-based normalization (with optional explicit mapping file override), then leverages the Studio 5000 cross-reference engine to find every line of PLC logic that references the matched tag.

## Why This Exists

The SCADA project and the PLC program describe the same equipment, but they are separate files with separate tag names. We wanted to find out how much of the link between them can be recovered from the files alone.

For tags that follow common OPC path conventions, the match is straightforward. Aliased or renamed tags need a mapping file. Once a tag is matched, the server returns the rungs and lines that use it.

---

## Installation

```bash
pip install bridge-mcp-server
```

This also installs `ignition-mcp-server` and `studio5000-mcp-server` as dependencies. Requires Python 3.10+.

To install from source instead:

```bash
git clone https://github.com/Nodeblue-AI/bridge-mcp-server.git
cd bridge-mcp-server
pip install -e .
```

---

## Quick Start

### stdio (local)

```bash
bridge-mcp-server
```

### SSE (remote — server on one machine, agent on another)

```bash
bridge-mcp-server --transport sse --port 8082
```

---

## Configuration

Install the package first, then add it to the tool you use.

### Claude Code

```bash
claude mcp add bridge -- bridge-mcp-server
```

### Codex

```bash
codex mcp add bridge -- bridge-mcp-server
```

### Grok Build

```bash
grok mcp add bridge -- bridge-mcp-server
```

### Cursor and Claude Desktop

Add to `~/.cursor/mcp.json` for Cursor, or `claude_desktop_config.json` for Claude Desktop:

```json
{
  "mcpServers": {
    "bridge": {
      "command": "bridge-mcp-server",
      "args": []
    }
  }
}
```

### VS Code (GitHub Copilot)

Add to `.vscode/mcp.json` in your workspace:

```json
{
  "servers": {
    "bridge": {
      "type": "stdio",
      "command": "bridge-mcp-server",
      "args": []
    }
  }
}
```

Any other client that supports MCP over stdio can run the `bridge-mcp-server` command directly.

### SSE (remote)

Start the server on your engineering workstation. It has no login of its own, so keep it on a network you trust:

```bash
bridge-mcp-server --transport sse --host 0.0.0.0 --port 8082
```

Connect from any MCP client using the SSE URL: `http://<host>:8082/sse`

---

## Available Tools

### `ping`
Health check. Returns `"pong"`.

### `correlate_projects(ignition_path, l5x_path, mapping_file?, tags_file?)`
Build a full correlation map between an Ignition project and an L5X PLC project.

```
correlate_projects("/path/to/ignition-project", "/path/to/plc.l5x")
```

Returns:
```json
{
  "matched": [
    {
      "ignitionPath": "Pumps/P101/Running",
      "opcItemPath": "ns=1;s=[PLC]Motor_1.Running",
      "l5xTag": "Motor_1",
      "l5xMember": "Motor_1.Running",
      "l5xDataType": "Motor_UDT",
      "l5xScope": "controller"
    }
  ],
  "ignitionOnly": [],
  "l5xOnly": [
    {"name": "EmergencyStop", "dataType": "BOOL", "scope": "controller"}
  ],
  "stats": {"matched": 3, "ignitionOnly": 0, "l5xOnly": 5, "totalIgnitionOpc": 3, "totalL5x": 8}
}
```

### `trace_tag(ignition_path, l5x_path, tag_name, mapping_file?, tags_file?)`
Deep end-to-end trace of a single tag from SCADA to PLC logic.

```
trace_tag("/path/to/ignition-project", "/path/to/plc.l5x", "Running")
```

Returns the complete signal chain: Ignition tag config → OPC item path → L5X tag details → every rung/line of PLC logic that references it.

### `find_unmapped_tags(ignition_path, l5x_path, mapping_file?, tags_file?)`
Identify commissioning gaps — tags that exist on one side but not the other.

```
find_unmapped_tags("/path/to/ignition-project", "/path/to/plc.l5x")
```

---

## Exporting Tags

Ignition keeps tags on the gateway, so a project export doesn't include them. The bridge needs a separate tag export to have anything to match.

In the Designer's Tag Browser, open **More Options** and choose **Export Tags** to get a JSON file ([Ignition docs](https://www.docs.inductiveautomation.com/docs/8.1/platform/tags/exporting-and-importing-tags)). Then either pass it as `tags_file`, or save it next to the project as `tags.json` or `<project>-tags.json` and it will be found automatically.

Tags inside a UDT instance are matched only if the export contains a full OPC path for them. Paths that depend on a UDT parameter are counted in `stats.unresolvedUdtPaths` but not matched yet.

---

## OPC Path Mapping

The bridge uses convention-based mapping by default:

| Ignition OPC Item Path | L5X Tag Name |
|---|---|
| `ns=1;s=[PLC]Motor_1.Running` | `Motor_1.Running` |
| `[PLC]Motor_1.Running` | `Motor_1.Running` |
| `[PLC]Program:MainProgram.StartPB` | `Program:MainProgram.StartPB` |
| `Motor_1.Running` | `Motor_1.Running` (passthrough) |

Matching works on OPC tags and stops at the base tag, so it will tell you if `Motor_1` is missing but not if `Motor_1.Speed` is.

For complex setups (aliased tags, scaled values), provide a JSON mapping file:

```json
{
  "ns=1;s=[PLC]Custom_Alias": "Motor_1.Running",
  "ns=1;s=[PLC]Scaled_Speed": "LineSpeed"
}
```

Pass it via `mapping_file` parameter on any tool.

---

## Use Cases

### Pre-commissioning validation
> "Show me every Ignition OPC tag and its matching PLC tag — I need to verify the full correlation before we go live."

```
Agent calls: correlate_projects("/projects/MyPlant", "/plc/MainPLC.l5x")
```

### Alarm root-cause analysis
> "Pumps/P101/Faulted just went into alarm in Ignition. What does it do in the PLC?"

```
Agent calls: trace_tag("/projects/MyPlant", "/plc/MainPLC.l5x", "Pumps/P101/Faulted")

Agent: That tag is Motor_1.Faulted in the PLC, via OPC path
ns=1;s=[SampleController]Motor_1.Faulted. It's used in three places:
- MainProgram/MainRoutine rung 1: passed into the Motor_Control AOI
- MainProgram/MainRoutine rung 2: turns on FaultActive
- MainProgram/FaultHandler line 1: IF Motor_1.Faulted THEN...

Start with rung 2. A fault on Motor_1 or Motor_2 sets FaultActive there.
```

### Commissioning gap analysis
> "Which PLC tags exist in the L5X but aren't wired up in Ignition yet? We need to close gaps before FAT."

```
Agent calls: find_unmapped_tags("/projects/MyPlant", "/plc/MainPLC.l5x")
```

---

## Roadmap

### v0.4 — Cross-Platform Correlation ✅
- [x] `correlate_projects` — full tag-by-tag map between Ignition and L5X
- [x] `trace_tag` — end-to-end signal chain from SCADA to PLC logic
- [x] `find_unmapped_tags` — commissioning gap detection
- [x] Convention-based OPC path → L5X tag name normalization
- [x] Optional JSON mapping file for explicit overrides
- [x] stdio and SSE transport support

### v0.5: Separate Tag Exports ✅
- [x] `tags_file` on all three tools

### Maintenance
- [ ] Mapping file auto-generation from correlation results (contributions welcome)
- [x] PyPI publication (`pip install bridge-mcp-server`)
- [ ] Bug fixes and OPC path-convention edge cases from real projects — [issues welcome](https://github.com/Nodeblue-AI/bridge-mcp-server/issues)

OPC paths vary between sites. If yours don't match, please open an issue with an example.

---

## Where This Fits

This connector compares one Ignition project with one L5X export. It doesn't handle several PLCs at once, and it doesn't read live values.

The larger question we're working on is whether a machine can understand a control system as a whole, across vendors, and cite where each answer came from. That work is [Nexus](https://www.nodeblue.ai/nexus), and it's ongoing. You can read more about [the research](https://www.nodeblue.ai/research), and we're glad to [compare notes](https://www.nodeblue.ai/contact).

---

## Development

```bash
git clone https://github.com/Nodeblue-AI/bridge-mcp-server.git
cd bridge-mcp-server
pip install -e .
pip install pytest
pytest tests/ -v
```

### Project Structure

```
src/bridge_mcp_server/
├── __init__.py
├── __main__.py       # CLI entry point (stdio/SSE)
├── server.py         # FastMCP with 4 tools (ping + 3 correlation tools)
└── correlator.py     # OPC path normalizer + correlation engine

tests/
└── test_correlator.py
```

---

## License

MIT, see [LICENSE](https://github.com/Nodeblue-AI/bridge-mcp-server/blob/main/LICENSE).

---

<p align="center">
  <i>Built by <a href="https://www.nodeblue.ai">Nodeblue</a>, the lab behind <a href="https://www.nodeblue.ai/nexus">Nexus</a>.</i>
</p>
