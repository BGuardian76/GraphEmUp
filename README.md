<img src="./assets/icon.png" width="128" height="128" alt="GraphEmUp">

# GraphEmUp

A desktop workbench for Neo4j: explore database schemas, write and run Cypher in notebooks, and inspect query results and plans.

This repository hosts **installers and release notes only**. It is the public download point for GraphEmUp. Source code is developed elsewhere; builds are published here as [GitHub Releases](../../releases).

## Features

- **Connections:** several named connection profiles, open side by side, with environment tags (e.g. Dev, Prod), favourites and recent ones at hand, directly or through a `kubectl port-forward` tunnel. Passwords are encrypted, with the key in the OS keychain (on macOS, in a key file only your user can read).
- **Schema viewer:** each database's labels, relationship types and properties as a graph, read completely so that no rare property is missed ([or from a sample](#complete-or-sample-schemas)). See the routes between two labels, check it for oddities such as names written in two ways, or query it with Cypher, starting from ready-made examples. Save snapshots, and compare versions or two connections (Dev against Prod). Property statistics from a sample: how many nodes have each property, its types and its most common values.
- **Cypher notebooks:** queries in cells, with text and formulas between them, organised in folders and tabs, with results as a graph, table, chart or JSON. Parameters with inputs above each query, cells that take values from earlier cells' results, auto-refresh to watch a result change, and Format to tidy a query. Python cells work on the queries' results, with your own Python, and show their tables, charts and matplotlib images.
- **Graph exploration:** expand and hide nodes, find paths, search, many layouts, and analyse results (PageRank, betweenness, communities, and facts such as diameter, cycles or density) without any server plugin.
- **Graph modeller:** design a graph model by drawing or typing it, start it from a database's schema or an arrows.app file, arrange it by groups or around a label, compare it with a live database or a snapshot and go through the differences, leave notes, decisions and questions on it, keep versions, and export it as PNG, SVG, Markdown or Arrows JSON. Works with models of hundreds of labels and thousands of relationships.
- **Shared folders:** keep notebooks and models in a folder such as a git repository, so the whole team sees the same ones; changes from a `git pull` show up on their own, and saving a model doesn't write over someone else's version without asking.
- **Team servers (optional):** share notebooks and models in a team without git, with accounts, roles, history and a trash, and keep working without connection. See [Team servers](#team-servers).
- **Voyage:** a 3D window to leave running while you present a database: a sailboat or a spaceship travels through its real data, with nodes as lights in their label's colour, optional ambient sound and fullscreen. It only reads.
- **Query performance:** execution plans, query history, what the server is running now, a browser for the server's `query.log`, and index health (unused, duplicated and missing indexes).
- **AI assistant (optional, uses Claude Code):** ask about a database's schema and get suggested queries, which you review and run yourself.
- **Read-only friendly:** notebooks run read-only unless you allow writes, and nothing in GraphEmUp changes a database on its own.
- **Themes:** light and dark, Dracula, Nord, Solarized and Catppuccin.
- **Windows, macOS and Linux.** GraphEmUp tells you when a new version is out (you can turn that off).

## Complete or sample schemas

Neo4j keeps no list of which properties each label has, so the only way to know them all is to look at every node and relationship. GraphEmUp can do that, or look at just a few:

| | ✓ Complete (default) | ~ Sample |
|---|---|---|
| Looks at | every node and relationship | a few of each label and type |
| Rare properties | all found | may be missing |
| Load on the server | one heavy read, which can take minutes on a large database | light |
| When | once, then saved on your computer | each time it's needed |

**Which to choose:** keep Complete unless the database is very large, or so busy that a long read would be a problem. Change it for each connection in **Connection Settings → Schema**.

- You can keep working while a complete schema is read, and stop it at any time.
- With Complete chosen, it's read again when you ask, or when labels or relationship types are added or removed. New properties on labels you already have can't be noticed that way, so after 7 days GraphEmUp reminds you that the schema is getting old.
- The icon of each connection's schema shows which one you have: ✓ or ~.
- Only the names of labels, relationship types and properties, and the properties' types, are read into the schema and saved: never your data.

## Team servers

GraphEmUp needs no server: everything stays on your computer. A team that wants to share its notebooks and models can use a shared folder or, from GraphEmUp 0.2.0, connect to **GraphEmUp Server**, a separate program that each team runs itself, with Docker or in Kubernetes.

| | Shared folder | GraphEmUp Server |
|---|---|---|
| Needs | a folder everyone has, such as a git repository | a server your team runs |
| Changes reach the others | with git or the synced folder | by themselves, in a moment |
| Who can view or edit | whoever can use the folder | roles in each team |
| Earlier versions | those git keeps | all, with who saved them |

- **What the server has:** your team's accounts, notebooks (their text, queries, parameters and Python code) and models.
- **What it never gets:** your connections, their passwords or your results. Queries go straight from your computer to Neo4j.

GraphEmUp Server isn't available to download yet.

## Download

Grab the newest installer for your platform from the [Releases page](../../releases):

| Platform | File |
|---|---|
| Windows | `GraphEmUp_<version>_x64-setup.exe` |
| macOS (Apple Silicon, macOS 13.3 or later) | `GraphEmUp_<version>_aarch64.dmg` |
| Linux | `GraphEmUp_<version>_amd64.deb`, `.rpm`, or `.AppImage` |

## First launch on macOS

The Mac app runs on Apple Silicon Macs (M1 and later) with macOS 13.3 Ventura or later. Intel Macs aren't supported.

GraphEmUp isn't signed by Apple yet, so macOS blocks it the first time you open it. To install it and allow it once:

1. Open the `.dmg` and drag **GraphEmUp** to **Applications**.
2. Open GraphEmUp from Applications. macOS says it can't verify the app; click **Done** (or **OK**).
3. Open **System Settings → Privacy & Security**, scroll down to the message about GraphEmUp and click **Open Anyway**, then confirm with your password or Touch ID.

After that it opens normally. On macOS 14 Sonoma and earlier, right-clicking the app and choosing **Open** also works.

If macOS says the app **is damaged and can't be opened**, that's the same block. Remove the download mark in Terminal, then open it again:

```sh
xattr -dr com.apple.quarantine /Applications/GraphEmUp.app
```

Each new version needs this once, until the app is signed.

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for release history.

## License

[MIT](LICENSE)
