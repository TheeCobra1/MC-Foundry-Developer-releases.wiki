Toolchains is the page on the left rail with the stacked-layers icon. It lists every Java, Maven and Gradle the app can see and lets you install more.

## Detection

**Java** is found from `JAVA_HOME`, from `java.exe` on `PATH`, and by scanning:

- `%UserProfile%\.jdks` (IntelliJ downloads go here)
- `Program Files\Java`, `Eclipse Adoptium`, `Eclipse Foundation`, `Microsoft`, `Zulu`, `Amazon Corretto`, `BellSoft`, `Semeru`, `OpenJDK`, `JetBrains`
- `Program Files (x86)\Java`
- `%LocalAppData%\Programs`
- `%UserProfile%\scoop\apps`
- anything the app installed itself

The version comes from the JDK's `release` file, so scanning is instant and doesn't spawn a dozen `java -version` processes.

**Maven** and **Gradle** are found from `MAVEN_HOME`, `M2_HOME`, `GRADLE_HOME`, from `mvn.cmd` and `gradle.bat` on `PATH`, and from the app's own installs.

Press **Rescan** after installing something by hand.

## Which one is used

The card marked **IN USE** is what builds get. For Java that's the one you picked with **Use this**, else `JAVA_HOME`, else the newest one the app installed, else the first on `PATH`. Per-project rules on top of that: a project that needs Java 25 gets the newest JDK that's at least 25 even if a 21 is marked in use. See [Build and run](Build-and-run).

For Maven and Gradle, **Use this** pins that install. The pin is stored in settings; **Rescan** keeps it.

## Installing

- **Install 25 / 21 / 17** downloads that Temurin JDK from Adoptium (64-bit Windows, HotSpot).
- **Install latest** under Maven and Gradle fetches the current release from Apache and Gradle respectively.

Downloads land in `%AppData%\MCFoundry\Developer\sdks\<java|maven|gradle>\<version>` and are unzipped in place. A progress bar shows at the top of the page; **Cancel** stops it. Nothing is written to `PATH` or the registry. The trash icon on a card the app installed removes it again.

Which Java you need:

| Minecraft | Java |
|---|---|
| 26.1 and newer | 25 |
| 1.20.5 to 1.21.x | 21 |
| 1.17 to 1.20.4 | 17 |
| 1.16 and older | 8 (17 works for building) |

## Check updates

Asks Adoptium, Gradle and Apache for the current versions and marks cards that are behind with a green **AVAILABLE** chip. It's informational; nothing updates on its own.

## Gradle wrapper note

New Gradle projects get a `gradle-wrapper.properties` pointing at Gradle 9.7.1 (8.14.5 for Java 8 or 11 targets) but no `gradlew.bat`, so the first build uses the Gradle from this page. Run `gradle wrapper` once from the project folder if you want the real wrapper scripts for IntelliJ.
