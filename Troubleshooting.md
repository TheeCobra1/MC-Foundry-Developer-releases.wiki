## "Maven was not found" or "Gradle was not found"

The project has no wrapper and there's no Maven or Gradle on `PATH`, in `MAVEN_HOME` / `GRADLE_HOME`, or installed by the app. Open Toolchains and press **Install latest** under the one you need, then build again. If you do have it installed, check it's on `PATH` for your user (open a new terminal and run `mvn -v`), then **Rescan**.

## "cannot access org.bukkit.plugin.java.JavaPlugin" and dozens of errors like it

The API jar was compiled for a newer Java than the one compiling your project. Paper 26.x is Java 25; 1.20.5 to 1.21.x is Java 21. Check the Java shown under the project name on the Build tab. If it's too low, change `maven.compiler.release` in the pom (or the toolchain in the Gradle file) and make sure Toolchains has that JDK. The first line of the build output shows which JDK actually ran.

## "Heads up: this project targets Java 25 but the selected JDK is 21"

You have no JDK new enough. Toolchains > **Install 25**. Builds will pick it up automatically.

## Build works in IntelliJ but fails here

IntelliJ has its own bundled Maven and Gradle and its own JDK list. Compare the first two lines of the output here (the command and the JDK) with what IntelliJ uses. Usually it's Java: point the app at the same JDK with **Use this** on Toolchains, or just install the matching version.

## "Could not resolve dependencies" on a 26.x project

Paper's 26.x API is published per build (`26.3.build.16-alpha` style) rather than `-SNAPSHOT`. The app looks up the current one when you scaffold, but an older scaffold or a hand-written pom may point at a build that's been removed. Open the [Paper API listing](https://repo.papermc.io/service/rest/repository/browse/maven-public/io/papermc/paper/paper-api/), pick a current one for your Minecraft version, and update the pom.

## Server starts, then says "Initialized 0 plugins"

The server log (`<project>\run\logs\latest.log`) has the reason near the top. The usual one is an invalid `plugin.yml`: names can't contain spaces, `main` must be the full class name, `api-version` must be a version Paper knows. Projects created by the app get all of that right; hand-edited ones sometimes don't.

## Server download fails

The app talks to `fill.papermc.io`, `api.purpurmc.org` and `ci.md-5.net`. If those are blocked on your network, download the jar yourself, drop it in `%AppData%\MCFoundry\Developer\servers` named `paper-26.3.jar` (or `purpur-<version>.jar`, `velocity-<version>.jar`, `bungeecord-latest.jar`) and run again.

## Server won't stop

**Stop server** sends `stop` and waits 20 seconds. Paper waits for chunk saves, which can take a while on a big world. If it's truly stuck, closing the app kills it.

## The window is huge or tiny

**Ctrl 0** resets the interface scale. The window also refuses to go below 900×600 and clamps itself to the screen it opens on.

## Sign in with browser never comes back

The browser tab must finish on mc-foundry.com's connect page. Popup blockers and some privacy extensions stop the final redirect to `127.0.0.1`. Use username and password instead, or allow the site once.

## "This account has 2FA on"

Put the current code from your authenticator in the 2FA box and sign in again. Codes rotate every 30 seconds.

## Publishing says "The jar is over the 15 MB upload limit"

Shaded jars pull in every dependency. Mark server APIs as `provided` (Maven) or `compileOnly` (Gradle) so they aren't bundled, and relocate or drop libraries you don't need.

## The app crashed

Anything unexpected is written to `%AppData%\MCFoundry\Developer\crash.log` and a dialog shows the message. Open an [issue](https://github.com/TheeCobra1/MC-Foundry-Developer-releases/issues) with the log and what you were doing.

## Resetting everything

Close the app and delete `%AppData%\MCFoundry\Developer`. That drops settings, recent projects, the saved session, installed toolchains and cached server jars. Projects are untouched.
