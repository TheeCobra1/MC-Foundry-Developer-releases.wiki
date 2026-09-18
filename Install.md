## Download

Get `MCFoundryDeveloper-win-Setup.exe` from the [latest release](https://github.com/TheeCobra1/MC-Foundry-Developer-releases/releases/latest). It's a per-user install, so there's no admin prompt. It takes a few seconds, adds a desktop and Start menu shortcut, and launches the app.

The `.nupkg` files in each release are update packages. You don't need to download those; the app fetches them itself.

## SmartScreen

The installer isn't code signed, so Windows may show "Windows protected your PC" on first run. Click **More info**, then **Run anyway**. It only asks once.

## First run

The app scans for JDKs, Maven and Gradle in the usual places (`JAVA_HOME`, `PATH`, Program Files, `%UserProfile%\.jdks`, the JetBrains and scoop folders). The status bar at the bottom shows which Java it picked. If it says *No JDK*, open **Toolchains** from the left rail and click **Install 21** or **Install 25**.

You can use the app without an account. Signing in is only needed to publish.

## Updates

Every launch, the app asks this GitHub repo whether there's a newer release. If there is, an orange banner appears at the top with **Update now**. That downloads the package in the background and turns the button into **Restart to update**. Restarting swaps in the new version and reopens the app. **Later** hides the banner until next launch.

You can also press **Check for updates** in Settings at any time. The Settings page shows the version you're on and says *Installed build* when updates are active. A copy run straight from a build folder says *Development build* and never updates itself.

Updates come from `github.com/TheeCobra1/MC-Foundry-Developer-releases` over HTTPS. Each package is checked against the hash in the release manifest before it's applied.

## Opening projects

Three ways:

1. **Open folder** on the Home page or in the Explorer header
2. Drag a project folder, or any file inside it, onto the window
3. Run the exe with a path: `"MC-Foundry Developer.exe" C:\path\to\project`

The app walks up from whatever you give it until it finds `pom.xml` or `build.gradle`, so dropping a file from deep inside a project still opens the right root.

## Uninstall

Windows Settings > Apps > MC-Foundry Developer > Uninstall. That removes the program from `%LocalAppData%\MCFoundryDeveloper`. Your settings, installed toolchains and cached server jars in `%AppData%\MCFoundry\Developer` stay, delete that folder by hand if you want them gone. Your projects are never touched.
