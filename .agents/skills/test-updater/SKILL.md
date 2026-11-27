---
name: test-updater
description: Test Git Mate's real electron-updater path and startup data migrations from a previous version to a CI draft build, with a local update feed and CDP, before the release is published. Use for any change to electron/userData.cjs, migrations, app paths, or update settings.
---

# Test the updater and migrations

## Steps

1. Quit the installed Git Mate (single-instance lock and port 3001).
2. Get the previous version: `ditto "/Applications/Git Mate.app" "$TMPDIR/gm-old/Git Mate.app"`, or extract the published ZIP (`gh release download v<old> -p '*-mac.zip'`).
3. Edit `Contents/Resources/app-update.yml` in the copy: `provider: generic`, `url: http://127.0.0.1:8765/`.
4. Re-sign the outer bundle BEFORE the first launch.
   Run: `codesign --force --options runtime --entitlements build/entitlements.mac.plist --sign "Developer ID Application" "$TMPDIR/gm-old/Git Mate.app"`
   Check: `codesign -v` passes. After one launch macOS blocks re-signing.
5. Serve the new draft assets.
   Run: `python3 -m http.server 8765` in the folder with the CI draft files (DMG/ZIP and `latest-mac.yml`).
6. Launch the old app with a scratch profile and CDP.
   Run: `GITMATE_CONFIG_DIR="$TMPDIR/gm-cfg" "$TMPDIR/gm-old/Git Mate.app/Contents/MacOS/Git Mate" --user-data-dir="$TMPDIR/gm-data" --remote-debugging-port=9333`
7. Over CDP call `window.electronAPI.checkUpdates()`, then `downloadUpdate()`, then `installUpdate()`.
   Check: the app restarts on the new version and the migrated data (accounts, SSH keys, models, chats, settings) is present in the scratch folders.
8. Clean up the scratch folders. Report the versions tested.

## Error recovery

| Problem | Fix |
| --- | --- |
| Edited copy dies at `_dyld_start` with no message | It is unsigned or was signed after launch. Start again from step 2. |
| Local `electron-builder --mac dir` build dies silently | Ad-hoc sign it: `codesign --force --deep --sign - <app>`. |
| A stray `~/.ssh/gitmate_ed25519` appears | A run used the real config. Tell the user; always set `GITMATE_CONFIG_DIR`. |
| App does not relaunch after a bundle rename | Known: the old updater does not relaunch a renamed bundle. Note it. |
