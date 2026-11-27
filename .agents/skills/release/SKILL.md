---
name: release
description: Release Git Mate - bump the package version, push a v* tag, watch the release workflow, verify the draft DMG (checksums, stapling, Gatekeeper), publish only after approval, and remind the user about the manual landing deploy. Use when the user asks to release Git Mate.
---

# Release Git Mate

## Steps

1. Agree the version with the user. Set it in `package.json`, run `node scripts/sync-version.cjs`, and add release notes in `release-notes/`.
2. Run the checks: `npm run check && npm run build`.
3. Commit, then tag and push (only on the user's request).
   Run: `git tag v<version> && git push origin master v<version>`
4. Watch the workflow.
   Run: `gh run list --workflow release.yml --limit 3`, then `gh run watch <id>`
   Check: secret scan and the macOS job succeed.
5. Verify the draft.
   Run: `gh release download v<version> -D "$TMPDIR/gm-<version>" && cd "$TMPDIR/gm-<version>" && shasum -c SHA256SUMS.txt && xcrun stapler validate GitMate-<version>-arm64.dmg`
   Then mount the DMG and run `spctl -a -t exec -vv "/Volumes/<vol>/Git Mate.app"`.
   Check: checksums OK; stapled; "Notarized Developer ID".
6. For migration or updater changes, run the `test-updater` skill now.
7. Get the user's yes, then publish.
   Run: `gh release edit v<version> --draft=false --latest`
8. Tell the user `gitmate.artsvit.com` needs a manual redeploy for its static version text. Update README download links.

## Error recovery

| Problem | Fix |
| --- | --- |
| Jobs "cancelled" with 0 steps | The runner image is retired. Update `runs-on` (now `macos-15`). |
| Tests fail only in CI on branch names | Fixtures must use `git init --bare -b main`. Reproduce with `GIT_CONFIG_COUNT=1 GIT_CONFIG_KEY_0=init.defaultBranch GIT_CONFIG_VALUE_0=master`. |
| Need to rebuild a pushed tag after CI-only fixes | Do not move the tag. Run `gh workflow run release.yml --ref master -f tag=v<version> -f source_ref=<sha>`. The package version must still match. |
