# Publish on Substack cookie check

Check the saved Substack session cookie when an admin clicks **Publish on Substack** on the WordPress post edit screen. If the cookie no longer works, show an error instead of opening the Substack dashboard.

## Purpose

The button currently links straight to the Substack dashboard. When the saved `substack.sid` cookie has expired (Substack cookies usually last two to four weeks), the admin only finds out after reaching Substack signed out. This change checks the cookie first. It also gives version `0.1.2` so the GitHub update flow can be tested with a real version bump later. This branch does not create a tag or release.

## Behavior

- The button keeps its label, styling, `target="_blank"`, and `rel="noopener noreferrer"`, and is still shown only to users with `publish_posts`.
- The button links to `admin-post.php?action=dfish_substack_open_dashboard&post_id={id}` with a nonce, instead of linking straight to Substack.
- The handler requires `publish_posts`, `edit_post` for that post, and a valid nonce.
- The handler checks the cookie with a lightweight authenticated `GET https://substack.com/api/v1/user/profile/self`, sending the saved cookie. This request is always made; the cached publication and user IDs are not treated as proof that the cookie still works.
  - `valid`: HTTP 2xx with a JSON profile that has a user `id`.
  - `invalid`: no saved cookie, a cookie that cannot be decrypted, HTTP 401 or 403, a 3xx redirect (Substack sends signed-out sessions to sign in), or a 2xx response without a signed-in profile.
  - `unreachable`: a transport error, or any other non-2xx status such as 429 or 5xx. The cookie is not declared bad in this case.
- When the cookie is valid, the handler redirects to the same dashboard URL as before: the stored edit URL, else the URL built from the stored draft ID, else the publication drafts list. The URL must be HTTPS on the configured publication host or `substack.com`.
- When the cookie is invalid, the handler does not open Substack. It returns to the post edit screen and shows the error **The Substack cookie is no longer useful. Paste a fresh substack.sid cookie in Settings > Substack Publisher.**
- When Substack cannot be reached or returns another error, it returns to the post edit screen and shows **Could not check the Substack connection. Try again in a moment.**
- The error is stored in a short-lived transient for the current user and shown once at the top of the post edit screen, so editors without `manage_options` see it too.
- The check does not create, change, or publish anything on Substack, and does not change the saved credentials.

## Version

Set the plugin header `Version`, `DFISH_SUBSTACK_VERSION`, and `readme.txt` `Stable tag` to `0.1.2`, and add a `0.1.2` changelog entry.

## Out of scope

- Creating a git tag or GitHub release.
- Deploying to fishdan.com, let.live, or any live site.
- Publishing or emailing posts.
- Changing draft creation, retry, or publish-and-email behavior.

## Checks

- `php -l` on changed PHP files.
- Offline harness: `wp eval-file wp-content/plugins/fishdan-substack/tests/run.php` in a local WordPress install with the fake HTTP client.
