---
name: upgrade-installed-server
disable-model-invocation: true
description: After the fork's build pipeline publishes a release, install that release's CLI archive on this machine and bring the background service onto it. Run by hand once the selfhost-desktop-build workflow has finished.
---

# Upgrade the installed server

Move this machine's installed `t3` onto the fork's newest published release.
The release archive layout matches what the background service manages, so
the download the installer unpacks is the runtime the service adopts.

## Steps

1. **Resolve the newest fork release** from the checkout's `origin` remote.

   ```sh
   repo="$(git remote get-url origin | sed -E 's#.*github.com[:/](.+)\.git$#\1#')"
   tag="$(gh release list --repo "$repo" --limit 1 --json tagName --jq '.[0].tagName')"
   ```

   The build workflow marks its releases as prereleases, so `releases/latest`
   does not find them; the release list does. An empty `tag` means no release
   exists yet — report that and stop.

2. **Compare with the installed version.** `t3 --version` (or
   `$T3CODE_INSTALL_BIN_DIR/t3`). A version equal to the release's means the
   install is current; confirm the background service reports the same
   version (`t3 service status`) and stop there.

3. **Install the release** from the checkout root.

   ```sh
   T3CODE_RELEASE_REPOSITORY="$repo" T3CODE_VERSION="${tag#v}" sh scripts/install.sh
   ```

   The installer verifies the release's `SHA256SUMS`, unpacks into
   `$T3CODE_HOME/runtime/versions/<version>`, and puts `t3` on
   `~/.local/bin`. It reads config (`$T3CODE_HOME/.env`) for any overrides;
   keep that file's contents out of the transcript and out of anything
   committed.

4. **Bring the service onto the new version.** If `t3 service status` reports
   an installed service: `t3 service restart`. Otherwise `t3 service
   install` — the managed service adopts the runtime the installer just
   unpacked instead of downloading it again.

5. **Verify.** `t3 --version` shows the release version, and
   `t3 service status` reports running. If the service fails to start,
   surface its logs before touching anything else.

Completion: the installed CLI and the background service both report the
newest fork release's version.
