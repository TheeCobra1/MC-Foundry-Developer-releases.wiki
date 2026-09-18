The Build tab is where you spend most of your time. It needs an open project.

## What the buttons do

| Button | Maven | Gradle |
|---|---|---|
| **Build** (F5) | `mvn -B -ntp compile` | `gradle classes` |
| **Package jar** (Ctrl+F5) | `mvn -B -ntp package` | `gradle shadowJar`, or `gradle build` if the project doesn't use the Shadow plugin |
| **Run on ...** | package, then start the test server | same |
| **Clean** | `mvn clean` | `gradle clean` |
| **Cancel** (Shift+F5) | kills the running build | same |

If the project has `mvnw.cmd` or `gradlew.bat`, the wrapper is used. Otherwise the Maven or Gradle from Toolchains is used. The first two lines of every build show exactly what ran and which JDK it ran with.

## Which Java gets used

Each project has a Java version, read from `maven.compiler.release` in the pom, `JavaLanguageVersion.of(...)` in the Gradle file, or guessed from the Minecraft version. The build picks the newest JDK on your machine that is at least that version. If it can't find one, it uses whatever it has and prints a warning at the top of the output telling you which version to install.

## Problems list

Errors from javac, Maven and the Kotlin compiler are parsed into a list above the output. Each row shows `File.java:line` and the message. Click it to open the file at that line in the editor. The list clears at the start of the next build.

## Output panel

- Colors: errors red, warnings yellow, success green, paths and URLs blue. Server log lines like `[12:00:00 INFO]:` are colored the same way.
- **Wrap** (the icon at the top right) toggles line wrapping. It's remembered.
- **Copy** puts the whole log on the clipboard.
- **Reveal** opens the project folder in Explorer. **Server folder** opens `<project>\run` while a server is up.
- The panel keeps the last 8000 lines and auto-scrolls unless you've scrolled up to read something.

## Test server

**Run on Paper** does a package build first. If that fails, nothing starts. If it succeeds:

- **EULA.** The first time, you're asked to accept the Minecraft EULA. The app writes `eula=true` into the run folder. You can make it ask again from Settings.
- **Server jar.** Downloaded from PaperMC (Paper, Folia, Velocity), PurpurMC (Purpur) or the BungeeCord CI, and cached under `%AppData%\MCFoundry\Developer\servers`. The build for your exact Minecraft version is used. If Purpur or Folia has no build for that version yet, Paper is used instead and the output says so. Spigot and Bukkit projects run on Paper.
- **Plugin.** The newest jar from `target` or `build\libs` is copied into `run\plugins`, replacing older copies of the same plugin.
- **Memory.** 512 MB minimum, 2 GB maximum by default. Change the maximum in Settings.
- **Java.** Same rule as builds: the newest JDK that meets the project's version. A 26.x server needs Java 25.

The status pill turns green and says *Server running*, the **Run** button becomes **Stop server**, and a command line appears under the output. Type a command and press Enter. `stop` from the box or the **Stop server** button both shut it down cleanly; if it hasn't exited after 20 seconds it's killed.

Closing the project or the app while a server is running asks you first, then stops it.

## IDEA and VS Code

The two buttons at the right of the toolbar open the project folder in IntelliJ IDEA or VS Code if either is installed in the normal place. If it can't find them, the output panel says so.

## Opening an existing project

Anything with a `pom.xml` or `build.gradle` works. The app reads the descriptor (`plugin.yml`, `paper-plugin.yml`, `bungee.yml` or `velocity-plugin.json`) and the build file to figure out the name, version, main class, software, Minecraft version and Java. That's what shows under the project name on the Build tab and on the recent cards.
