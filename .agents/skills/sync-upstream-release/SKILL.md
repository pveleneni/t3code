---
name: sync-upstream-release
disable-model-invocation: true
description: Rebase the fork onto the latest upstream stable release tag, force-push, and dispatch the self-hosted desktop build workflow. Run by hand when a new upstream release should land in this fork.
---

# Sync upstream release

Move this fork's commits on top of the newest stable release tag of the
`upstream` remote, push the rebased branch, and start the fork's own build
pipeline. Upstream's default branch may be ahead of the release tag; this
skill follows the tag, so the fork tracks what upstream actually shipped.

## Steps

1. **Require a clean tree.** `git status --porcelain` must be empty; a dirty
   tree stops the skill until stashed or committed.

2. **Fetch tags and pick the release.**

   ```sh
   git fetch upstream --tags --force
   git fetch origin
   git tag --sort=-creatordate --list 'v*' \
     | grep -E '^v[0-9]+\.[0-9]+\.[0-9]+$' | head -n 1
   ```

   The regex skips nightly tags (`v*-*` shapes). If `git rebase <tag>` then
   reports the branch is already up to date, the sync is done: report the
   state and stop.

3. **Rebase onto the tag.** `git rebase <tag>`. Resolve each conflict by
   preserving both sides' intent. A hunk whose only effect is reverting newer
   upstream code — an import or a call signature the fork never meant to
   touch — is a carryover from an older base: take upstream's side. A hunk
   that removes an upstream feature the fork deliberately removes (fork
   policy, branding, privacy) keeps the fork's side. `git log --oneline
   upstream/main..main` before the rebase lists exactly what the fork owns.

4. **Run the changed checks before pushing** (see AGENTS.md): `vp run
   check:changed`, prefixing the session PATH with the checkout's
   `node_modules/.bin` when `vp` is not installed globally. Fix or adapt the
   fork's code and tests until the checks pass; the conflict types that need
   real judgment show up here as type errors or failing tests.

5. **Push.** `git push --force-with-lease origin main`. A push that adds or
   edits files under `.github/workflows/` needs a credential with GitHub's
   Workflows write permission; if the push is refused for that scope, say so
   and wait for the maintainer to grant it, rather than rewriting history to
   drop the workflow commit.

6. **Create the release tag that triggers the build.**

   ```sh
   version="$(node -p "require('./apps/server/package.json').version")-fork.$(date -u +%Y%m%d).$(git rev-parse --short HEAD)"
   git tag "v${version}"
   git push origin "v${version}"
   ```

   The selfhost-desktop-build workflow fires on pushing a `v*-fork.*` tag and
   publishes its artifacts as the release with that same tag; its version comes
   from the tag name. The workflow builds from the repository's Actions
   secrets; local files hold none of those values. Give the maintainer the run
   URL from `gh run list --workflow selfhost-desktop-build.yml --limit 1`.
   Watching it to completion is the follow-up skill's job, not this one's.

Completion: the rebased branch is pushed, and the maintainer holds the URL of
a running (or queued) selfhost-desktop-build run on that commit.
