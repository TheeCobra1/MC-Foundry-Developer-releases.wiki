## Explorer

The panel on the left. Hide and show it with the icon next to the app name or **Ctrl+B**, drag its edge to resize. It remembers both.

With no project open it shows **Open folder**, **New plugin** and your recent projects. Right-click a recent one to open, reveal or remove it.

With a project open it shows the tree, minus `target`, `build`, `run`, `.gradle`, `.git`, `.idea` and a few others that are never worth browsing. `src` starts expanded.

- Click a file to open it in the editor. Jars, images and other binaries open the folder in Explorer instead.
- Click a folder to expand it.
- Right-click anything for **New file**, **New folder**, **Rename**, **Delete**, **Copy path** and **Reveal in Explorer**. New file and New folder go next to the file you clicked, or inside the folder you clicked.
- New `.java` files get the package line filled in from where they are under `src\main\java`, and an empty class.
- Delete goes to the Recycle Bin, not straight to the void. Open tabs for deleted or renamed files follow along.
- The plus icon in the header is New file at the project root. Right-click the project name for **Collapse all**.

The **Build output** section at the bottom lists jars in `target` and `build\libs` with size and time. Drag one out to copy it somewhere, or use the buttons to publish it or reveal it.

## Editor

The code icon on the rail. Tabs across the top, one per file, with a dot when unsaved. Middle-click or the x closes a tab; right-click for **Close others** and **Reveal in Explorer**.

- **Ctrl+S** saves, **Ctrl+Shift+S** saves all, **Ctrl+W** closes.
- **Ctrl+F** opens find and replace inside the file.
- **Ctrl + mouse wheel** zooms the text. The zoom shows at the bottom right.
- Each tab keeps its own undo history for as long as it's open.
- The bottom bar shows the full path and the caret position.

Syntax highlighting covers Java, Kotlin, Gradle files, XML, JSON, HTML, CSS, Markdown, Python, PowerShell and SQL. YAML is shown plain.

Closing a tab, the project or the app with unsaved changes asks whether to save. The file's original encoding is kept when saving; new files are UTF-8 without a BOM.

Files over 4 MB don't open in the editor.
