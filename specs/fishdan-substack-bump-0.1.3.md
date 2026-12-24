# Bump plugin version to 0.1.3

Release the original-post link setting from PR #3 as plugin version `0.1.3`.

## Purpose

PR #3 added the **Original post link** setting but left the plugin at `0.1.2`, so the auto-release workflow skipped it and live sites cannot receive it through the update checker. Dan asked: "Yes, bump the release number, but don't do anything on the live sites. I want to see if they can handle it all on their own."

## Changes

- Set the plugin header `Version` in `fishdan-substack.php` to `0.1.3`.
- Set `DFISH_SUBSTACK_VERSION` in `fishdan-substack.php` to `0.1.3`.
- Set `Stable tag` in `readme.txt` to `0.1.3`.
- Add a `0.1.3` changelog entry in `readme.txt` describing the original-post link setting.

No code behavior changes.

## Release

When this pull request is merged to `main`, the auto-release workflow reads the header version, sees that tag `v0.1.3` does not exist, builds `fishdan-substack.zip`, creates tag `v0.1.3`, and publishes the release. Sites using the update checker can then offer the update on their own.

## Out of scope

- Creating a git tag or GitHub release by hand.
- Pushing to `main`.
- Deploying to or changing fishdan.com, let.live, or any live site.

## Checks

- The three version strings all read `0.1.3`.
- `php -l fishdan-substack.php`.
- `scripts/build-fishdan-substack-zip.sh` builds the zip and reports version `0.1.3`; with `FISHDAN_RELEASE_TAG=v0.1.3` it accepts the tag.
