# RCFL Broadcast Studio releases

Windows installers and update files for RCFL Broadcast Studio.

## Download

Open the [latest release](https://github.com/MrsBrownEEA/rcfl-broadcast-studio-releases/releases/latest) and download the `RCFL-Broadcast-Studio-Setup-*.exe` installer under Assets. Install it once, then open RCFL Broadcast Studio from your desktop.

These are unsigned development builds. The full production feature set remains in progress.

## Updates

Version 0.1.1 introduces **Settings → Updates**. Current release builds already include this repository's address. If you installed an earlier 0.1.1 build without an update location, save this address there:

```
https://github.com/MrsBrownEEA/rcfl-broadcast-studio-releases
```

Choose **Check for updates**, **Download update**, then **Restart and install** when production has stopped. The app checks automatically when idle, but never silently installs on exit or during streaming/recording. Game data, teams, logos, recordings and saved destinations stay in the local user-data folder.

Downloads reuse unchanged installer blocks when the previous installer cache and partial-download support are available. A full download may still be necessary if those prerequisites are missing. The original 0.1.0 build requires one manual upgrade to add the updater.

The `.blockmap` and `latest.yml` assets are for the updater; operators only need the Setup executable. This repository contains release distribution files, not private stream keys or saved production data.
