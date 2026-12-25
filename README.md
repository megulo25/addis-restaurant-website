# Addis Restaurant website

# How to make updates to the site for free
It's likely that after some time I would have removed the wordpress site from AWS Lightsail and exported the project using the `All-in-one-wp-migration` plugin. If we need to make an update then we'll need to spawn a new wordpress instance on AWS Lightsail and import the latest exported file. 

## How to start an instance on AWS Lightsail
- Go to AWS console and search for Lightsail service.
- Create a new instance
- Connect to terminal
- run `cat bitnami_credentials`. This will show the username and password for your dashboard, but they will be temporary. I'll explain in a minute.
- Go to `ip_address.com/wp-admin` and enter credentials.

## How to import .wpress file
- Go to plugins and deactivate the `All-in-One-WP-Migration` plugin if activated.
- Import the 6.7 version of the `All-in-One-WP-Migration` plugin. You can find it here: `https://victorchinedu.com/rollback`
- Activate the plugin.
- Go to Tools -> Plugin File Editor
- On the top right select the drop down and look for the `All-in-One-WP-Migration` plugin.
- On the right sidebar select the `constants.php` file then search for `Max file`
- Update the value from 28 -> 40 then press `Update File` on the bottom. This should increase the file size you can upload.
- Go to the `All-in-One-WP-Migration` plugin and import the zip file of the website.
- Note: You'll likely get logged out but the old password won't work because it's tied to password from the initial instance. The password is in 1password under `addis-restaurant`

## Install Simply Static
- This will export your project into static files and directories: `index.html`, `wp-content`, `wp-includes`. 
- When we're done making updates and ready to export go to the `Simply Static` settings.
- Under Settings go to General
- Make sure to set `Replacing URLS` to `Offline Usage` and enable `Force URL replacements`
- Scroll down to `Save Settings`
- On the left side bar go to `Activity Log`
- Then press `Generate` on the top-left sidebar.
- The process should begin and you'll see a link in the Activity log section to download the site files.
- You'll have to dig into directory to find the 3 files/directories mentioned earlier and they will be your static website.

## How to host on Github Pages
- Go to Github
- Create a new public repo and commit the 3 files/directories to the repo.
- Go the Settings -> Pages
- Under `Branch` select the `release` branch. With `release` selected, merging to `main` doesn't publish; a release is a fast-forward of `release` to `main` plus a version tag, on Megulo's go-ahead. If `main` is selected here instead, every merge to `main` goes live straight away.
- **Check this setting before merging to `main`; don't assume it's `release`.** The Pages deployments of Dec 15 and Dec 22 were built from `main`, and nobody has confirmed a switch since. Once someone has confirmed `release` is selected, remove this line.
- This should make your app available under the following domain: `https://www.megulo25.github.io/PROJECT_NAME`
- You can configure it to work for a custom domain.

## How to configure a custom domain on Github Pages

Done! The site should be available with the changes! It may take a while for the servers to update the cache.

## Report button (owner only)

The site has a small round button, hidden from visitors, that lets the owner send Megulo a problem report, a feature idea or a change request, with an optional screen recording of up to 60 seconds that they can talk over and draw on. Recordings go privately to Megulo's own reporter server.

- **Turning it on:** the site has no accounts, so the owner turns it on in their own browser by opening the site once with `#reporter=` followed by the owner code Megulo gives them (for example `https://www.addisrestaurantsd.com/#reporter=` and the code). It stays on in that browser; opening the site with `#reporter=off` turns it off at once. A wrong code, or a page opened over plain http, shows a short message. Only a hash of the code is in this repo.
- **Giving out the code:** only ever send the `#reporter=` link; the part after `#` never reaches the web host. A `?reporter=` link is not accepted (it would put the code in the host's logs). The hash is public and can be guessed against offline, so the code must be long and random; if it isn't, issue a new one and update `ownerCodeSha256` in `index.html`.
- **Tell the owner:** when attaching a video, they should pick a screen recording, not a camera video: the file is sent as it is, and camera videos can include the location where they were filmed.
- **Making the hash:** run `printf %s "CODE" | tr a-z A-Z | sha256sum` (on a Mac, `shasum -a 256` in place of `sha256sum`) and copy the 64 characters it prints. The script trims and uppercases the code before hashing, so a hash of lowercase letters, or of the extra newline plain `echo` adds, never matches. Codes aren't case-sensitive, so mixed case adds no strength. Use only letters and digits: `+`, `&`, `%` and `#` can be changed when the link is read. Never commit the code itself.
- **Reports are unverified:** the owner code is only checked in the browser and isn't sent with a report. The `clientKey` in `index.html` is public, so anyone could send a report under this client's name. Check with the owner before acting on one. What the server is built to do (not yet checked on the deployed server): 30 reports a day and 4 GB per client, 95 MB per recording, MP4/WebM/MOV only, upload links that expire after 15 minutes and work once, per-address limits in the meguloabebe.com Worker, deleting reports and recordings after 180 days and unfinished uploads after an hour, and recordings that only Megulo's admin login can open. Before giving out the owner code, test these on the deployed server (a 31st report, an oversized or non-video file, a reused upload link, the per-address limits). Also check that an expired test report and its recording are both really deleted from the server, and that a recording's address returns an error when opened without Megulo's admin login. Then lose the server's reply to the final submit (after the report has gone through) and press Send again, once with a video and once without: it should say the report was sent, with no error and no duplicate report. (The server answers a repeated submit of an already submitted report with success, and since client reporter `6742a8c` a saved report the server refuses is dropped, so the next Send starts a new one instead of failing for 13 minutes.) Don't give out the code until all of these pass. Megulo can delete a report sooner on request.
- **Files:** `client-reporter.js` at the repo root (vendored from `megulo25/client-reporter`, `web/dist`, at `e747c39`; rebuild it there and copy it over to update it), and three lines before `</body>` in `index.html` that set `window.ClientReporterConfig` and load the script.
- **After a Simply Static re-export:** the new `index.html` won't have those lines. Copy the block that starts with the `Owner-only report button` comment from the old `index.html` (or from git history) back in before `</body>`, and keep `client-reporter.js` at the root.
