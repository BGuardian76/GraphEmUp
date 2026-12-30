# Changelog

All notable changes to GraphEmUp will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

**Work as a team, without git.** GraphEmUp can now connect to a team server, where people share notebooks and models with their own accounts, roles, history and trash. It's optional: without one, GraphEmUp works as always, with everything on your computer. The server, GraphEmUp Server, is a separate program that each team runs itself. It isn't available to download yet.

**Your schema is now complete.** GraphEmUp used to look at only some of your nodes, so rare properties could be missing, and differently each time. Now it reads every node and relationship once, in the background, and saves the result. On a very large or busy database you can choose a sample instead: see [Complete or sample schemas](https://github.com/BGuardian76/GraphEmUp#complete-or-sample-schemas).

**Models are ready for teams.** Leave notes, decisions and questions on a model, reply to them, and share the model's file without writing over each other's work. Comparing a model with a database now helps you go through the differences and fix them.

### Added

**Team servers**
- Connect to a server, in a notebook's + menu or beside Servers in the Models tab, with an invitation link or your account, directly over HTTPS or through Kubernetes with `kubectl`. Its teams and folders show in your usual lists, and Copy to server… and Move to server… take your notebooks and models there.
- Changes are saved by themselves, and everyone sees them in a moment, with who made them. If two people change the same one, GraphEmUp asks whose to use, or keeps yours as a copy.
- Works without connection: the server's notebooks and models are kept on your computer too, and what you change is sent when it's back.
- History: who saved each version, when and what changed. Open one as a copy, or go back to it for everyone.
- Trash: each team keeps what's deleted for 30 days.
- People: managers invite with a link, and choose who can view, edit or manage each team, and which of its folders other teams see. My account has your name, email, password and the computers where you're signed in.
- Administration, for whoever runs the server: its teams and everyone's accounts.
- Your queries go straight from your computer to Neo4j, never through the server. It never gets your connections, their passwords or your results: notebooks are shared without them.

**Schemas**
- Complete schemas: the first time a connection's schema is needed, GraphEmUp goes through the whole database, showing its progress, with Stop, while you keep working with a quick sample. The result has every label, relationship type and property, with all the types each property has, and only relationships that really exist. It's saved on your computer and used by the schema window, snapshots, notebooks (autocomplete and the AI assistant), new models and Compare. Only names and types are saved, never your data.
- Light on the server: a database is read only once at a time in the whole app. Other windows, and other connections to the same database, wait for that read, and connections with the same address, database and user share the result.
- See which schema you have: each connection's schema icon has a ✓ when a complete schema is saved or a ~ when it uses a sample, and a Sample tag shows in the schema window, notebooks and Compare. Use a sample goes back to one.
- Reminder of an old schema: new properties can't be noticed without reading everything again, so after 7 days GraphEmUp says how old the schema is and offers to read it again. Connection Settings → Schema changes the days or turns it off. It also says when labels or relationship types were added or removed since; with Complete chosen, it then reads the schema again by itself.
- Schema documentation, or data dictionary: Export → Documentation… in the schema window writes every label and relationship with its properties, types, rules, indexes and a drawing, in HTML or Markdown. The descriptions come from the model you choose, and it lists what still has none. It contains no data from the database.

**Schema window**
- Routes between two labels: see every way to get from one to the other, up to 4 steps, with no Cypher. Right-click a label ▸ Routes from here to…, Ctrl-click two labels and right-click, or use Analyse ▸ Routes between labels. Each route lights up in the graph. Skip labels that connect to almost everything, or follow only the arrows' direction. Copy a route as a query for your data, or open it in a notebook.
- Check the schema, in the Analyse menu: lists what's worth a look, such as properties that only a few labels lack, properties stored with several types, names written in several ways (`createdAt` and `created_at`), and labels connected to nothing. Click one to see it in the graph, or copy the whole list.
- Examples ▾, beside the query: questions in plain words, such as "Which labels have no name?", filled in with names from your schema or with what you've selected. Choosing one writes the query and runs it.
- Recent ▾: the last 20 schema queries that ran in each connection, to run them again.
- Results in the same table as notebooks, up to 100,000 rows: sort, filter, choose columns, copy and export. Labels and relationships show their properties or, when comparing, what changed; click one to see it in the graph. Paths are written out, such as `Person –ACTED_IN→ Movie`.
- Arrange and Analyse menus, as in result graphs: by force, in layers, in a circle, by degree or around a label, and the matrix, the most connected labels, communities and islands.
- Right-click a label to query from it, arrange around it, hide it, or show only it and its neighbours. Ctrl-click picks several, to hide them, keep only them or make a model of them.
- Search labels, relationship types and property names in the graph, with Ctrl+F (⌘F on a Mac).

**Notes on models**
- Leave a note, a decision or a question on a label, a relationship, one of their properties, a kind or the whole model, from the right-click menu or in Properties. Notes can be replied to, and questions resolved.
- They're signed with your name, asked for the first time and kept in App Settings → General.
- A speech bubble marks what has notes, yellow while a question is open. Notes on the whole model show as a button in the canvas's top left corner. The new Notes tab lists them all, with a filter.
- They're saved in the model's file, so a shared model brings its notes along.
- A model's documentation can include its decisions and questions, and the other notes if you want, with their replies and the names of who wrote them.

**Comparing a model with a database**
- The new Differences tab lists the differences by label, with a filter, fixes and Previous / Next, and Fade on the drawing dims what's alike. The labels that differ most go first, or choose A to Z.
- Fix several at once: Take changes a label and its relationships to be as in the database, and Take all does it for everything listed, after asking. One Undo takes it back, nothing is removed from the model, and the database is never touched.
- Accept a difference (✓) when the model is right: it goes to an Accepted list, is saved with the model, and comes back if the difference changes.
- Likely renames: a label or relationship type missing from the database that seems to be there by another name is pointed out, with Rename.

**Notebooks**
- Text cells: write between your queries in Markdown, with headings, lists, tables, links and formulas (`$x^2$`, or `$$…$$` on its own line), using + Add text. Double-click to edit, with a preview. Text is never run, and it's kept in shared notebooks and in Markdown files, both ways. Older versions of GraphEmUp show it as a disabled query.
- Graph facts, in a result graph's Analyse menu: what kind of graph is shown, with its size, density, degrees, islands, diameter, triangles and clustering, and whether it's connected, a tree, bipartite, acyclic or Eulerian. Show highlights why on the drawing (the cycle, the longest shortest path, the two sides). Copy the facts, or add them as text below the query. They're of the graph shown, not the whole database.
- Chart, a new view of results beside Table, Graph and JSON: bars, lines, areas, points, pies and histograms of its columns or of its nodes' properties, added up as you choose and split in series. Axes can be logarithmic, and points can have a trend line with its formula. Click a bar, point or slice to see its rows in the table or its nodes in the graph. It's saved with the cell, and can be copied or saved as PNG or SVG.
- Python cells: run Python on the results of your queries. Name a query's result in its ⋯ menu and use it by that name in the Python cells below, with what they print, their tables and their errors shown under them. pandas tables, lists of dictionaries and NumPy arrays get the same Table, Chart and JSON views as a query's result, matplotlib's figures show as images to copy or save, a result's `graph()` gives its nodes and relationships to NetworkX, whose graphs are drawn like a query's, `show_on(…)` colors or sizes a query's own graph by scores or groups worked out in Python, and `display(…)` shows any of them in the middle of a cell. While you write, it suggests your variables, their functions, modules and the columns of tables and results, and shows a function's parameters and what a name is. Variables stay between cells: a panel lists them with their type and value, writes a name where your cursor is, and opens tables with the same views. Stop and Restart are at the top of the notebook. They use the Python on your computer with its libraries (choose it in App Settings → Python), and results work with or without pandas and NumPy. A notebook's Python never runs until you say you trust it, and it never gets the database's password.
- Embeddings (the long lists of decimals AI models give nodes) are shown short in tables, JSON and details, where opening one shows it as a vector, with its length and range, to copy as a list or for NumPy, MATLAB or LaTeX. Copying and exporting results still include every number.
- When embeddings make a result heavy, GraphEmUp says which and how much, and offers to ignore them in that connection from then on.
- Matrix, in a result graph's Analyse menu: the adjacency, degree, Laplacian or incidence matrix of the graph shown, following directions or not, ordered by label, name, degree, island or community. It opens whole, whatever its size, with a block for each label, island or community: zoom with the wheel for its numbers and names, or double-click a block to go into it. Point at a cell to see its nodes and relationships on the drawing. Copy it as LaTeX, NumPy, MATLAB or CSV, or add a small one as a formula below the query. App Settings ▸ Graphs ▸ Matrix sets how it opens.
- Show ▸ Groups in the matrix adds it up: a row and a column for each label, island or community, with how many relationships join them or, as Density, how many of the possible pairs of nodes are joined. Click a cell to see its relationships on the drawing, double-click it to see its nodes. A big graph's matrix now fits in a text cell this way.
- Similarity, in the matrix: how alike each two nodes are by their embeddings, with the cosine, angle and distance of the two you click. Order it by similarity to see which go together, average it by label, island or community, or mark the pairs above a value to see how many have no relationship.
- Export graphs to other tools: TikZ for figures in LaTeX, laid out as on screen; GraphML with properties, positions and colors for Gephi, yEd, NetworkX or igraph; and edge lists separated by commas, tabs or spaces. For result graphs and the schema.
- + Add cell is now also above the first cell. Between cells, + Add cell and + Add text show when you point at the gap, so cells sit closer together.
- Drag a result's bottom edge to make it higher or lower. The height is saved with the notebook; double-click for the usual one.
- Graph tools with names: Arrange, Analyse, Model and Export are now in a bar over the graph, beside the search. Zoom, reset view and full screen are always on the graph.
- One side panel for a graph's details, facts, matrix, ranking and groups, with a tab each, beside the graph instead of over it. The graph makes room, and goes back to how it was when the panel closes. In narrow cells it still goes over the graph.
- Hide query folds a cell's query to its first line, giving its room to the result.
- Clearer cells: the query with Run, then the result with its views as tabs and its rows and time. Profile and auto-refresh are in the ▾ beside Run, Format is in the editor's corner, and moving, duplicating, renaming, disabling and deleting a cell are in its ⋯ menu.
- A notebook as a report, to read without GraphEmUp: Export → Report… in its ⋯ menu writes its texts, formulas and results (tables, charts, graphs, what Python showed) as one HTML file that works without internet, or as Markdown with a folder of images. Queries and Python code are left out unless you ask for them.

**Drawing models**
- Views: work with part of a large model in a smaller drawing with only some of its labels, placed their own way. Make one from the selected boxes, a group, a label and what's linked to it, or a use case. A number on a box says how many labels linked to it aren't in the view: click it to bring them. The model stays one: a label renamed in a view is renamed everywhere, and taking one out of a view doesn't delete it. Views are saved in the model's file.
- Use cases: say what the model must be able to answer, by hand or from the queries in your notebooks, each with its path (`Actor-ACTED_IN->Movie`). The new tab shows which ones a change to the model breaks, adds what's missing, and starts a query for them in a notebook.
- Required, unique and key properties: say what identifies a label, and what must always be there, with the button beside each property's type or by typing it (`id: Integer key`). They show on the boxes and in images, Markdown and Arrows exports. Compare checks them against the database's constraints, new models from a database come with them, and Checks lists the labels with no key.
- Kinds: say that a label is a kind of another, such as Actor of Person, with the Kind tool (K), by dragging the triangle on a box's top edge, from the right-click menu or in Properties. It's drawn as a dotted line. Kinds are only for reading the model: images, exports, Compare and Checks leave them out.
- Reach a label that's out of view, to relate it or say it's a kind of another: the view moves along when you drag to the edge of the canvas, and clicking the arrow or the triangle on a box, instead of dragging it, opens a list of labels to choose from (or type a new one, for a relationship). Add a relationship to… in the right-click menu opens it too.
- A label's Properties list its relationships by type and direction, each a way to it and, while comparing, with how they differ.
- A label's or relationship's properties are a click away while another tab is showing: use the handle on the box's bottom edge, or Properties in the right-click menu.
- Descriptions of properties: Descriptions, under a label's or a relationship's properties, shows a line under each one to say what it means. They go in the documentation of the model and of the schema.
- Model documentation: Export → Documentation… in a model's window writes the whole model as one HTML file or as Markdown with its images: its drawing and those of its views, its labels, relationships and properties with their descriptions, its use cases and what has no description yet. It replaces the export as Markdown.

**App Settings**
- Search: type a word to find it in every section, in names, explanations and choices, and change the setting right there. Ctrl+F (⌘F on a Mac) goes to the search.
- Each section's parts are listed at the left, to go straight to one, and have a clear title and a box of their own, as in Connection Settings too.
- App Settings and Connection Settings open over the window you're in, instead of taking you to the main window. Connections are still added and deleted in the main window.
- After changing a connection's address, user, password or database, its open windows say they still use the old one, with a Reconnect button. Your notebook and its results stay, and nothing reconnects by itself.

### Changed
- **The schema window works like a notebook cell.** The query is at the top, folded to one line until you click it, with its results below as Graph or Table, and the details beside the graph. Enter now starts a new line: run with Ctrl+Enter or Shift+Enter (⌘+Enter on a Mac).
- **Writes start off in notebooks from others.** A shared or imported notebook that writes to the database now asks with a notice, and **Allow writes** turns them on for that notebook, in that connection, on your computer only. Shared notebooks you already write from ask once too.
- **Cells that run by themselves only read.** A cell that runs again when another one's result or selection changes can no longer create, change or delete data: press **Run** in it for that.
- **Update everyone who shares models with you.** Models saved by this version can't be opened by earlier ones, which ask to update instead of losing the notes, views, use cases and kinds they don't know. Your existing models open as always, and are saved in the new format when you change them.
- Notebooks keep what a later version of GraphEmUp added to them, and one in a newer format isn't opened, asking to update, instead of being saved with parts missing.
- Connections use a complete schema by default, including those you already had, unless you had chosen how properties are read in Connection Settings → Schema.
- Comparing a model looks only at what the model draws by default, for models of part of a database. Whole database also lists what only the database has.
- Comparing a model marks its differences with symbols as well as colours: ≠ for different and ✕ for missing from the database, on boxes and relationships, in the Differences tab and in exported images. Missing is no longer dashed, so it can't be taken for a kind.
- Arrange on large models no longer makes groups: it arranges them as a network. Arrange by groups is still there when you want framed groups.
- The selection in a model is easy to see in any theme: a ring around the box, clear of its own colour, and a band behind the relationship, at any zoom.
- The text about a label or relationship in a model, until now called Note, is now its Description.
- Exporting Highlighted only as text (Mermaid, Arrows and the new formats) leaves out relationships that aren't highlighted, when some are: a path or a cycle comes out alone.
- Analyse: Bridges is now called In between (betweenness), as in graph theory a bridge is something else.
- How to draw a model has its own Help tab in the side panel, instead of being at the end of Properties.

### Fixed
- Two queries sent to a notebook, the Performance window or a model in quick succession, or while its window was still opening, both arrive. The first could be lost.
- A window that's minimized is restored when something is sent to it or it's opened again, and asking for one that's just closing opens it anew.
- Very large graphs, of more than about 65,000 nodes, can be exported, and selected or highlighted whole, instead of failing.
- App Settings → General ▸ "Minimize this window after opening a connection" now works.
- Settings and colors changed quickly one after another are all kept. A change made while the one before was being saved could be undone.
- A schema query still running when the schema is read again, or another version is chosen, runs again on the new one. It used to dim the whole graph as if nothing matched.
- Clicking a node in a graph no longer moves the others: they only move when you drag it.
- Connections from a JSON file keep the types of the properties, when the file has them.
- Shared notebooks: when someone else changes a notebook's file while you're editing it, their version is no longer written over before you've chosen which one to keep.
- If the file with your connections, or the one with their passwords, can't be read, GraphEmUp says so and leaves it as it is, instead of starting an empty one over it.
- App Settings and Connection Settings: each section opens at its top, instead of where the last one was scrolled to.
- Saving a connection's settings writes only what you changed, so it can't undo something saved from another window meanwhile.
- Esc closes App Settings when they are open over Connection Settings, instead of doing nothing.
- After typing a label in the model window's bottom box and clicking the drawing, Delete and Undo work on the drawing again, instead of staying in the box.
- Two people working on the same model file: saving now checks first whether someone else changed it, instead of writing over their version. If you both changed the drawing, GraphEmUp asks whose to keep, and the notes of both are kept either way. A file left with git conflicts isn't written over without asking.
- A model made from a connection's schema no longer shows false differences when compared with that same database.
- Moving the view with the right button or Space no longer cancels a relationship waiting for its second label, and moving it exactly sideways or up and down no longer jumps back.
- A name typed while zoomed out is big enough to read.
- The Models tab no longer shows models from shared folders as recent files for a moment, and coming back to it shows its list at once.
- Graphs stay sharp when you move the window to a monitor with another scale.
- Windows: saving connections, settings and other files waits a moment when another program, such as an antivirus, is reading them, instead of failing.

## [0.1.24] - 2026-12-23
### Added
- Main window: Connections and Models now share a layout made for long lists. At the left are the places: Favourites (click a row's star), Recent and All, plus Open now and your environments for connections, and folders and shared folders for models. At the right is what the chosen place holds, as a compact list or cards, with the sort next to it. The filter looks everywhere, whichever place is showing, and Ctrl+F (⌘F) jumps to it; for connections it also matches the environment. With only a few items the places start hidden, and a button shows them.
- Large models: models with hundreds of labels and thousands of relationships are now practical to work with. They open whole, you can zoom out much further, and zooming, panning, selecting and moving boxes stay quick, because only what's near the view is drawn. Property rows and relationship labels appear from 40 % zoom. Boxes can show their name only, and relationship lines can all show, be faint, or show only for what's selected. A notice says when a step will take a moment. The new App Settings → Models has the defaults, and each model window can switch in its side panel.
- Arrange by groups: puts the labels most linked to each other together in framed, named groups, with the few that are linked to many others in a group of their own. Groups are saved with the model and are yours to edit: click a title to select its boxes, drag it to move them, double-click it to rename the group, press Ctrl+G (⌘G) to group the selected boxes, or right-click to move boxes to another group or out of theirs. Arranging again keeps your groups; Find groups again starts anew.
- More ways to arrange a model: as a network; around the selection, with the boxes linked to it in rings by distance; the selection only, leaving the rest where it is; and the groups only, moving each one whole.
- New model from the selection or from a group: a copy of those boxes and the relationships between them, optionally with the boxes linked to them, in a model of its own.
- Shared folders are now offered when you make a model from a graph, add to a model or compare with one, and shared models are listed among those to compare with a connection.

### Changed
- Connections show as a compact list by default on new installations. If you had saved any settings, yours stay as they were; the buttons at the top right switch between list and cards.
- In the Models tab, folders and shared folders moved from the page to the places at the left. + New makes the model in the folder showing, and the tab's count includes shared models.
- In models with more than 1,500 relationships, Arrange now works by groups, since arranging them in layers could take minutes. App Settings → Models changes that number.

## [0.1.23] - 2026-12-22
### Added
- Graph modeller: design a graph model in its own window, apart from any connection, from the new Models tab in the main window. Draw labels and relationships with the Select, Label and Relationship tools (V, L, R) or type `Person-ACTED_IN->Movie` in the quick entry bar, and give each a colour, a note and typed properties, as rows or as text (paste a list). Arrange, align, zoom, grid, snap and a minimap; copy and paste between models; undo and redo. A label can be drawn in several boxes to avoid crossing lines, and they stay one label. Models save themselves as you go.
- New models from one + New dialog: empty, from a connection's live schema or a saved snapshot, from an arrows.app JSON export, or by opening a model file. The Models tab has nested folders and a filter that also matches labels and relationship types.
- Compare a model with any connection's live schema or a snapshot: what matches, what's different and what's missing from the database is marked on the drawing, and the side panel lists the differences. It only reads the database.
- Models from the schema and result graphs: their Model menu makes a new model from the schema, a label and its neighbours, a result or the nodes you picked, adds them to a model, or compares the connection with a model. A model's label or relationship can be sent to a notebook as a read-only query.
- In a model window: Ctrl+F (⌘F) finds labels, types and properties; Outline lists every label and relationship; Checks points out labels without properties or relationships, properties with mixed types and names that don't follow Neo4j's naming (with Rename and Rename all); Versions saves a version inside the model, compares with it or restores it.
- Export a model as PNG, SVG, Markdown, Arrows JSON (which imports back with its property types) or a model file. GraphEmUp never generates `CREATE` queries from a model.
- Shared folders: add a folder on disk, such as a cloned git repository, and its notebooks (`*.notebook.json`) and models (`*.model.json`) appear next to your own, in its real folders, so a team can keep them in git. Shared notebooks show in every connection and run in whichever one you open them from. Make, duplicate, move, copy both ways and delete files and folders there; files are only written when their content changes, and changes on disk (a `git pull`) show up within seconds, asking first if you were editing the same file. Notebook windows and the Models tab each have their own list of shared folders, and a folder can be in both. + New in the Models tab can put the model straight into a shared folder.
- Kubernetes: a connection can reach Neo4j through `kubectl port-forward` (Connection Settings → Reach via), with context, namespace, target and port picked from your cluster. GraphEmUp starts the tunnel when a window needs it, shares it between windows, restarts it if it drops and stops it when you're done. kubectl must be installed; its path can be set in App Settings → General.
- App Settings → Graphs → Mouse wheel: choose whether the wheel zooms or scrolls in graphs and models. Dragging with the middle button always moves the view.

### Changed
- The dashed "+ New connection" card at the end of the connections list is gone; use + New in the toolbar.

## [0.1.22] - 2026-12-09
### Added
- Voyage: a 3D window to leave running on a screen while someone talks about a database. An avatar travels a random walk along the database's real relationships. Nodes appear as lights in their label's colour, with their names (or anonymously, labels only), and relationships as faint lines. It pauses at each node, and neighbours appear ahead as it goes. There are two worlds: Night sea, a sailboat under the stars, and Deep space, a small ship flying among planets. Each world has its own optional ambient sound, made in the app with no audio files, and a note on reaching each node. You choose the world, the labels shown, the speed, a label to start from, and the sound; settings are saved per connection, in the window's ⚙ panel or in Connection Settings → Voyage. Fullscreen with F, pause with Space, sound with M. Open it from a connection's ⋯ menu. It only reads: each step is one small read query.
- Notebooks: while a cell reruns, its last result stays visible, dimmed, until the new one arrives, instead of the cell going blank. An error replaces it, and Stop brings it back. App Settings → Notebook turns it off.
- Auto-refresh in notebook cells: ⟳ Refresh under a cell reruns it every 5 s, 10 s, 30 s, 1 min or 5 min, to watch a count or a result change. The result is updated in place, and the table keeps its sort and filter. It only reads (a query that writes is refused), isn't recorded in the query history, waits while the notebook or the window is hidden, and pauses after an error or Stop until you run the cell again. Saved with the cell.

### Changed
- Each connection has a ⋯ menu (top right of a card, end of a row) with Voyage and Edit…, so the card's footer keeps Schema, Notebook, Performance and Info.

### Fixed
- AI assistant: in a long conversation, when Claude Code compacts it (summarises the older part), GraphEmUp now gives it the schema again, so its answers don't lose track of the database.
- Windows: GraphEmUp now brings the Visual C++ runtime it needs, so it starts on a Windows that doesn't have it, instead of failing with "MSVCP140.dll was not found".
- When WebGL isn't available (in some virtual machines, over remote desktop, or with outdated graphics drivers), graphs say so and suggest what to do, instead of showing an error; results open in the table, and Voyage is greyed out with the reason.
- Notebooks: a query plan no longer shows through when you switch to another notebook tab.
- Linux: the window's title-bar buttons (minimise, maximise, close) work again on Wayland (Tauri 2.12).
- Server log: tested against real `query.log` files from Neo4j 5.26 and 4.4, text and JSON. Background queries from tools and drivers (such as cypher-shell's ping and routing lookups) are left out, a query that Neo4j 5 logs as finished twice counts once, failures before a transaction or database was chosen and schema commands are read correctly, and errors without a Neo4j code are grouped by their message.

## [0.1.21] - 2026-12-03
### Added
- macOS: the first Mac version, for Apple Silicon Macs (M1 and later) on macOS 13.3 Ventura or later. It has a Mac menu bar (Settings ⌘,, Close ⌘W, Quit ⌘Q, Edit, Window, Help), shows shortcuts as ⌘ ⇧ ⌥, and finds Claude Code for the AI assistant even when GraphEmUp is started from the Dock. The app isn't signed by Apple yet, so macOS asks you to allow it the first time: see [First launch on macOS](https://github.com/BGuardian76/GraphEmUp#first-launch-on-macos).
- New-version notice: at startup (at most once a day) GraphEmUp checks this repository's releases and, when there's a newer version, shows a notice with What's new and a download link. About shows the update status with Check now, and App Settings → General turns the check off. Nothing about you or your databases is sent.
- Format query: lays a query out one clause per line with keywords in capitals (Format under each notebook cell, or Shift+Alt+F / ⇧⌥F in any query editor). Only spaces and keyword case change; strings, comments, names and parameters stay exactly as written.
- Property statistics in the schema window: for a label or relationship type, read a sample of its first 100, 1,000 or 10,000 nodes or relationships and see, for each property, how many have it, its types (mixed types flagged), how many different values, the range of numbers and dates, and the most common values. Properties missing from the schema are pointed out. It's a read-only query, and the values stay in the window.
- Index health in Database info: indexes no query has read since the server started counting (Neo4j 5 and later), rarely read ones, indexes not online, and duplicates. It also lists the indexes your own queries would have used, from the plans in the query history, with the queries behind them. It names indexes but never creates or drops them.
- Running now, in the Performance window: what the server is running at this moment, longest first, refreshed every few seconds and pausable, with elapsed time, memory, page hits, locks and waiting, and which notebook ran it when it came from GraphEmUp. Without admin rights Neo4j shows only your own transactions. View only: GraphEmUp doesn't stop queries, and parameter values are never shown.
- Server log, in the Performance window: import a copy of the server's `query.log` (Neo4j Enterprise and Aura write it; ask whoever runs the server) and browse its queries by total time, runs, median, p95 and failures, with runs over time, users, clients, errors and the slowest runs. Plain or gzipped files, from Neo4j 3.5 to 5, in text or JSON. Everything stays on your computer, parameter values are dropped, and the tab never connects to the database. This is new: if a log isn't recognised, please open an issue.

### Changed
- The Performance window has three tabs: History (as before), Running now and Server log.

## [0.1.20] - 2026-11-27
### Added
- Themes: Dracula, Nord, Solarized Dark, EmUp Light and EmUp Dark, plus the four Catppuccin flavours (Latte, Frappé, Macchiato, Mocha), each with matching graph canvas and Cypher colours.
- Schema comparison across connections: in the schema window, "Compare with" also lists other connections' live schemas and their snapshots, so you can compare Dev with Prod. Differences read "only in Prod / only in Dev / different", in the summary bar, legend, changes panel, details and the exported report.
- Parameter inputs in notebook cells: each `$parameter` a query uses gets an input above the query (text, number, yes/no or JSON). The notebook's parameters are defaults, and a cell can have its own value (↺ goes back to the default) or parameters only it has. Enter runs the cell, and a parameter without a value is pointed out before the query is sent.
- Cells that use each other's results: a parameter can take its value from an earlier cell, from the nodes picked in its graph (Ctrl- or Shift-click picks several), the rows ticked in its table, a whole column or the first row's value. With Follow on, the cell runs again when that selection or result changes, for drill-down notebooks.
- Analyse result graphs: PageRank, Most connected and Bridges size the nodes by importance, with a ranking panel (pick the top nodes, save it as CSV). Communities and Separate islands colour the nodes by group, listed in the legend, with "Arrange by group". It runs in the app on the graph you're looking at, so it works with any Neo4j server (no plugins needed) and never changes the database.
- Cypher editor: typing `$` suggests the parameters a cell can use with their values, and `$parameters` are shown in italics.

### Changed
- Result graph layouts fill the cell's shape: wide cells get wide layouts and tall cells tall ones (up to 2.5 times). When a cell is resized, the graph offers to fit it again; × keeps the current layout. App Settings → Graphs → "Fit layouts to the cell" turns it off.

## [0.1.18] - 2026-10-10
### Added
- First public release of GraphEmUp, a desktop workbench for Neo4j.
- Connections: save several named connection profiles and open them side by side. Passwords are encrypted, with the key kept in the OS keychain (Windows Credential Manager, Linux Secret Service).
- Schema viewer: see each database's labels, relationship types and properties as a graph, query the schema itself with Cypher, and save schema snapshots to compare versions.
- Cypher notebooks: write and run queries in cells, organised in folders and tabs, with results as a graph, a table or JSON, plus export.
- Query performance: execution plans, a query history and a Performance window.
- AI assistant (optional, uses Claude Code): ask about a database's schema and get suggested queries, which you review and run yourself.
- Keyboard shortcuts list in every window.
