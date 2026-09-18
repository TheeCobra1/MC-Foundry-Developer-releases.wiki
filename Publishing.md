The Publish tab talks to mc-foundry.com with the same fields the website uses. You need an account there.

## Signing in

**Sign in with browser** is the easy way. It opens mc-foundry.com in your browser; if you're already signed in there, one click connects the app and you can close the tab. The app listens on a random localhost port for the handoff and checks a one-time state value, so nothing else on the machine can pick it up.

**Username and password** works too. If your account has two-factor turned on, put the six-digit code in the 2FA box. The error text under the form tells you exactly what went wrong: wrong password, missing code, rate limited, and so on.

Your session is stored encrypted with Windows DPAPI in `%AppData%\MCFoundry\Developer\session.dat`. Only your Windows user can read it. **Sign out** (Settings or the account menu) deletes it and ends the session on the server.

## Update an existing plugin

Pick the plugin from the dropdown. Each entry shows its current version and download count. The **Version** box is pre-filled with the next patch number; **+1** bumps it again.

Choose the jar. **Latest build** grabs the newest jar from the open project's `target` or `build\libs`; **Browse** picks any file. The line under the box shows the size and build time so you know you've got the right one.

Write a changelog. It's Markdown, same as the site. Then **Publish**. The jar uploads with a progress bar, the version is created, and **View on site** takes you to the plugin page. The link icon copies the URL.

## New plugin

Switch to **New plugin**. Name, tagline, category, description, license, price, links and tags match the site's submit form; anything you skip can be edited on the website later. Tick the server software and Minecraft versions the jar supports. Price is dollars, so `4.99` works. Paid plugins need a verified email on the site.

Fill the release section the same way and **Publish**. The plugin is created, the jar uploaded, and the first version posted in one go. After that it shows up in the existing-plugin dropdown.

## Limits and errors

- Jars up to 15 MB.
- Only `.jar` files are accepted.
- Version strings up to 32 characters.

If the server rejects something, the message under the progress bar is the real reason (jar too large, not a jar, version missing, email not verified, session expired). Fix it and press Publish again; nothing half-finished is left behind on the site.

## What gets pre-filled

With a project open, the name, description and category come from the project, the software and Minecraft version checkboxes are ticked to match, and the newest built jar is selected. Version is the project's version for a new plugin, or the next patch after the site's current version for an existing one.
