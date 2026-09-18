This walks through making a plugin, building it and watching it load on a test server. Ten minutes, most of which is downloads.

## 1. New plugin

Press **Ctrl+N** or click **New plugin** on the Home page.

Pick a template at the top. Each one writes different starter code:

| Template | What you get |
|---|---|
| Paper Plugin | A main class with `onEnable` and `onDisable` |
| Command Plugin | The above plus a `/yourplugin` command with tab completion and a `reload` subcommand |
| Event Listener | A listener class that logs player joins, registered for you |
| Configurable | A `config.yml`, `saveDefaultConfig()` on enable, and the reload command |
| Velocity Proxy | A `@Plugin` class with the proxy and logger injected |
| BungeeCord Proxy | A Bungee `Plugin` subclass and `bungee.yml` |
| Library / API | A bare main class meant to be shaded into other plugins |
| Folia Plugin | `folia-supported: true` and a scheduler call that works on Folia |

Picking a template sets the server software for you. Change it after if you want, for example Paper Plugin on Purpur.

## 2. Fill in the details

Only **Name** is required. The package and main class are suggested from the name and author, and they keep updating until you type your own. Names with spaces are fine: the descriptor gets a version without spaces, since Bukkit doesn't allow them.

Pick the **Minecraft version**. The **Java** box follows it: 25 for 26.x, 21 for 1.20.5 and newer, 17 for 1.17 to 1.20.4. You can override it, but the API jar for a version is compiled for that Java, so going lower won't compile.

The **Coordinates** box shows the Maven coordinates and the exact API dependency that will be written. For 26.x that's a per-build version like `26.3.build.16-alpha`, which the app looks up from the PaperMC repository the moment you change the version. If you're offline it falls back to the last one it knew about.

Choose **Maven** or **Gradle**, check the **Location** (defaults to the workspace from Settings), and press **Create plugin**.

## 3. Look around

The app switches to the Build tab and opens your main class in the editor. The Explorer on the left shows the tree with `src` already expanded. The header of the Build tab shows what it detected: build system, software, Minecraft version, Java.

## 4. Build

Press **F5** or click **Build**. The first time, Maven or Gradle downloads the API and plugins, which can take a minute or two on a fresh machine. After that a build takes a few seconds. The output panel colors the log, and the status pill at the top right shows *Succeeded in 3.1s* or *Failed*.

If it fails, a **Problems** list appears above the output. Each row is a compiler error with the file and line. Click one and the editor opens that file at that line.

## 5. Run it

Click **Run on Paper** (or Purpur, Folia, Velocity, BungeeCord, whichever your project targets). The app:

1. packages the jar
2. asks you to accept the Minecraft EULA the first time
3. downloads the server jar for your Minecraft version if it hasn't already
4. copies your jar into `<project>\run\plugins`
5. starts the server with the console streaming into the output panel

When you see *Done (5.3s)!*, the server is up on the default port. A command box appears under the console. Type `plugins` and press Enter to see yours listed, or run your own command. **Stop server** sends a clean `stop` and waits for it to save.

Everything the server writes lives in `<project>\run`, so you can edit `server.properties`, add other plugins to `run\plugins`, or delete the folder to start fresh.

## 6. Publish

When it's ready, open **Publish** from the rail, sign in, and follow [Publishing](Publishing).
