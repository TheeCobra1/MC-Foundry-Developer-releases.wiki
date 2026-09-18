## Settings

Open with the gear at the bottom of the rail or **Ctrl+,**.

**Account.** Who you're signed in as, with **Open profile** and **Sign out**. Or a **Sign in** button.

**Interface scale.** 80% to 160% in steps of 10. The whole window scales, including text. **Ctrl +** and **Ctrl -** do the same from anywhere, **Ctrl 0** resets.

**Workspace.** Where **New plugin** puts projects. Defaults to `%UserProfile%\MCFoundry\Projects`. **Open app data folder** opens `%AppData%\MCFoundry\Developer`.

**Default build system.** Maven or Gradle, preselected on the New plugin page.

**JDK.** *Auto* means the per-project rule described in [Toolchains](Toolchains). If you pressed **Use this** on a Java card, the path shows here and **Use auto** clears it.

**Test server memory.** The `-Xmx` for the local server, 512 MB to 16 GB in 512 MB steps. Default 2 GB.

**EULA.** Once you've accepted the Minecraft EULA for test servers, **Ask again** makes the next run prompt once more.

**Updates.** Your version, whether this copy receives updates, **Release notes** and **Check for updates**.

**About.** Link to the site and **Open crash log**, which is where unexpected errors are written. Attach it to bug reports.

The window size, position, maximized state, sidebar width and sidebar visibility are all remembered without a setting.

## Shortcuts

| Keys | Does |
|---|---|
| Ctrl+N | New plugin |
| Ctrl+O | Open folder |
| Ctrl+K | Jump to the search box |
| Ctrl+B | Show or hide the Explorer |
| Ctrl+, | Settings |
| F5 | Build |
| Ctrl+F5 | Package jar |
| Shift+F5 | Cancel the build, or stop the server |
| Ctrl+S | Save |
| Ctrl+Shift+S | Save all |
| Ctrl+W | Close tab |
| Ctrl+F | Find in file |
| Ctrl + / Ctrl - / Ctrl 0 | Interface scale |
| Ctrl + wheel | Editor zoom |
| Enter (server console) | Send the command |
| Enter (New plugin form) | Create the plugin |

## Search box

The box in the title bar (Ctrl+K) searches pages, commands and recent projects. Type a few letters, use Enter for the first match or click one. "toggle", "build" and "open" are in there as commands.
