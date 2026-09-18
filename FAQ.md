**Is it free?**
Yes. So is publishing on mc-foundry.com.

**Does it need an account?**
Only for publishing. Everything else works signed out.

**Does it replace IntelliJ?**
No. It's for getting a project set up, building, running on a test server and shipping. For serious editing use the **IDEA** or **VS Code** buttons on the Build tab; the project layout is standard Maven or Gradle so any IDE opens it.

**Can I use it with a project I didn't create in the app?**
Yes. Anything with a `pom.xml` or `build.gradle`. It reads your descriptor and build file to work out the details.

**Which Minecraft versions?**
1.8.8 to 26.3 in the pickers. Newer ones work too if you type the API version into the build file yourself.

**Does the test server need a Minecraft account?**
Not to run it. To join it with a client you need a real Minecraft account, same as any fresh Paper server, unless you set `online-mode=false` in `run\server.properties`.

**Where does the server keep its world?**
`<project>\run`. Delete that folder for a fresh world. The server jar itself is cached once per version in `%AppData%\MCFoundry\Developer\servers`, so the second project on 26.3 doesn't download it again.

**Does it change my PATH or JAVA_HOME?**
No. Toolchains installs into the app's own folder and builds get the right environment per run.

**Is my password stored?**
No. After sign in only the session token is kept, encrypted with Windows DPAPI so only your Windows account can read it.

**How do updates work and can I turn them off?**
The app checks GitHub Releases on launch and offers a banner. It never installs without you pressing **Update now** and then **Restart to update**. There's no switch to disable the check, but ignoring the banner costs nothing.

**Why isn't the installer signed?**
Code signing certificates cost money. It's on the list. Until then SmartScreen shows a warning the first time.

**Why does the app write eula=true?**
Because a Minecraft server won't start without it. You're asked once before it's written, and the answer is remembered. Running a server means you agree to the [Minecraft EULA](https://www.minecraft.net/eula); the app just saves you the text editor.

**Can I build for Fabric or Forge?**
Not scaffold, no. Those are mods, not plugins, and need their own toolchains. You can still publish a Fabric or Forge jar from the Publish tab.

**Something's wrong, where do I report it?**
[Issues](https://github.com/TheeCobra1/MC-Foundry-Developer-releases/issues) here, with the crash log if there is one.
