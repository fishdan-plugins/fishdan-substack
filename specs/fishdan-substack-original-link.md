# Original post link setting

Add a setting on **Settings > Substack Publisher** that appends a line to the Substack post body saying where the post was originally published, with a link to the WordPress post.

## Purpose

Dan asked: "In the settings for the plugin, we should give an option, append this blog originally published at, and then the URL for it." Readers of the Substack copy should be able to find the original WordPress post.

## Behavior

- New publishing setting "Original post link": a checkbox labeled **Append "This blog was originally published at" and a link to the WordPress post**.
- Stored as `append_original_link` in the existing `dfish_substack_options` option.
- Default is **off**. Existing installs without the key behave as before, and no other setting defaults to on except the excerpt subtitle, which is unrelated.
- When off, the Substack draft body is unchanged.
- When on, after the post content is converted (and after the featured image is inserted at the top, when that option is on), a final paragraph is appended:

  `This blog was originally published at <permalink>`

  where `<permalink>` is the WordPress permalink of the post (`get_permalink()`), shown as the link text and linked to that permalink with the same link mark the converter uses for links in the post.
- If the permalink cannot be determined, nothing is appended.
- The line is added only when the Substack draft is first created. Existing Substack drafts are not rewritten.
- Saving the settings page keeps the other options as they are.

## Version

The plugin stays at `0.1.2`. No version bump, so merging does not publish a release.

## Out of scope

- Creating a git tag or GitHub release.
- Deploying to fishdan.com, let.live, or any live site.
- Publishing posts.

## Checks

- `php -l` on changed PHP files.
- Offline harness: `wp eval-file wp-content/plugins/fishdan-substack/tests/run.php`, including new checks for the default, sanitizing, and the appended paragraph with the setting off and on.
