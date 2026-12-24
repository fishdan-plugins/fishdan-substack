# Automatic releases when main changes

Publish a GitHub release for fishdan-substack automatically when a push to `main` carries a plugin version that has not been released yet.

## Purpose

Releases are currently published only when someone pushes a `vMAJOR.MINOR.PATCH` tag. Dan wants releases to happen automatically when `main` changes and the plugin version is new.

## Behavior

- Add `.github/workflows/fishdan-substack-auto-release.yml`, triggered by `push` to `main`.
- Read the version from the `Version:` header in `fishdan-substack.php`. Fail if it is not `MAJOR.MINOR.PATCH`.
- If tag `vVERSION` already exists, or a release with that tag exists, skip every later step. Merges that do not bump the version do not republish.
- Otherwise build `fishdan-substack.zip` with `scripts/build-fishdan-substack-zip.sh`, passing `FISHDAN_RELEASE_TAG=vVERSION` so the build fails if the header, `DFISH_SUBSTACK_VERSION`, and readme.txt Stable tag do not all match.
- Create tag `vVERSION` at the pushed commit and publish a GitHub release with `fishdan-substack.zip` attached, in the same workflow.
- Do not depend on the existing tag-triggered `fishdan-substack-release.yml`. A tag or release created with `GITHUB_TOKEN` does not start another workflow run.
- Permissions: `contents: write`.
- Run only in `fishdan-plugins/fishdan-substack`. Serialize runs with a concurrency group.

## Out of scope

- Changing the existing tag-triggered release workflow.
- Creating any tag or release by hand while adding this workflow.
- Deploying to fishdan.com, let.live, or any live site.

## Checks

- Validate the workflow YAML.
- Run the build script locally with `FISHDAN_RELEASE_TAG` set to the current version and confirm the zip layout.
- Simulate the skip decision against the existing `v0.1.1` tag.
