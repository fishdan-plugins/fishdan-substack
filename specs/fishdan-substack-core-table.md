# Cross-posting WordPress tables to Substack

**Status: discussion only. No technical solution has been chosen.** This spec describes the problem and lists options for Dan to consider. Every option below is a candidate to evaluate, not an approved design.

## Problem statement

A WordPress post that contains a `core/table` block cannot be cross-posted to Substack. The whole post stops, even when every other block is supported. The author has to edit the WordPress post and retry.

On December 27, 2026, this happened with the fishdan.com post "Bringing an AI Voice Assistant into a Live Call on Linux". The post was written in Markdown and contained this two-column table with three data rows:

```markdown
| Browser setting | Device |
| --- | --- |
| Microphone | `grok_to_browser_mic` |
| Speaker | `browser_to_grok` |
| Camera | `Grozo Virtual Camera` |
```

Bringing Markdown into Gutenberg turns a Markdown table like this into a `core/table` block. The Substack box showed **Needs review** and the error:

> The "core/table" block is not supported yet. Nothing was sent to Substack.

For this one post, Dan agreed to replace the table with a bulleted list:

- **Microphone:** `grok_to_browser_mic`
- **Speaker:** `browser_to_grok`
- **Camera:** `Grozo Virtual Camera`

That workaround changes the WordPress post as well as the Substack copy. Agreeing to it for this post does not select a general solution for the plugin. Dan asked to open a spec and said he does not want to commit to a technical solution until he has thought about it more.

The question to decide is how the plugin should handle tables so that authors can cross-post content without losing information or unexpectedly changing what readers see.

## Current behavior

Line numbers refer to `main` at `10a66d7`.

- `core/table` is listed in `BlockConverter::UNSUPPORTED` in `includes/BlockConverter.php` (line 59), along with audio, cover, embed, file, gallery, raw HTML, image, media-text, missing, and video blocks.
- `BlockConverter::convert_blocks()` rejects any block in that list, and any `core-embed/` block, by throwing `ConversionException` (lines 155–164). This also applies to tables nested inside groups or columns, because those containers recurse through the same function.
- A `<table>` element in classic/freeform content, or in the rendered HTML of another block, is rejected separately by `BlockConverter::convert_block_nodes()`, which throws `The <table> HTML element is not supported in a Substack post. Nothing was sent.` (lines 314–321). Removing `core/table` from the unsupported list alone would therefore still leave the table rejected.
- The converter stops at the first error, so the author sees only one problem at a time.
- `Publisher::process()` in `includes/Publisher.php` converts the post (line 126) before making any Substack request. It catches `ConversionException` (line 194), marks the post **Needs review**, and stores the error. The author can edit the post and use **Retry Substack draft**.
- The converter's stated principle is that unknown markup is a hard error rather than a best guess, so that an unsupported block does not silently disappear from a subscriber email.

### How supported blocks are converted

- `BlockConverter::convert()` parses the post with WordPress `parse_blocks()` and returns a ProseMirror-style document, `{ "type": "doc", "content": [...] }`, plus warnings.
- Groups and columns are flattened into their inner blocks. `core/more`, `core/nextpage`, and `core/spacer` are ignored.
- Other supported blocks are rendered with `render_block()`, and the HTML is parsed with PHP DOM. Paragraphs, headings (capped at level 3), flat ordered and unordered lists, blockquotes, code blocks, and horizontal rules become corresponding document nodes.
- `BlockConverter::inline_nodes()` preserves bold, italic, inline code, line breaks, and safe links as marks. Underline and strikethrough keep their text and add a warning. Unsafe or empty links become plain text with a warning.
- `BlockConverter::convert_code()` emits a `code_block` containing only plain text, with no inline marks.
- `BlockConverter::convert_list_item()` rejects nested lists.
- Warnings are stored on the post and shown in the Substack box in the WordPress editor.
- `Publisher::process()` optionally adds the featured image. `ApiClient::upload_image()` in `includes/ApiClient.php` uploads a local image to Substack's `/image` endpoint (20 MB limit) and returns a CDN URL. The featured image can appear at the start of the body as a `captionedImage` containing an `image2` node. The converter itself rejects body images (`core/image`).
- `Publisher::draft_payload()` sends the JSON-encoded document as `draft_body`.

### Existing tests

`tests/run.php` checks that a table block fails closed (around lines 302–308) and uses a table to verify that unsupported content marks the post as needing review and makes no Substack requests (around lines 448–463).

## Constraints

- **Substack document format.** Substack has no public API for creating posts. The plugin uses the private editor endpoints, which can change. The plugin only emits the node types listed above, and none of them represents a table. Substack's editor is generally understood not to offer native tables; whether the private endpoint accepts any table node has not been tested for this spec and should be verified before relying on it.
- **WordPress table content.** A `core/table` block saves a `<figure class="wp-block-table">` containing a `<table>` and an optional `<figcaption>`. The table can have header, body, and footer sections, header cells, cell alignment, and inline formatting. Tables may have no header row, only one column, or empty cells. Some table markup may also contain cells spanning rows or columns.
- **Mobile and email rendering.** Substack posts are read on the web, on mobile devices, and in subscriber email. Wide content may overflow, scroll horizontally, or wrap and lose alignment. Email clients may block images. Screen readers need text or alternative text.
- **Fidelity versus failing loudly.** Every fallback loses some aspect of a table: its grid, its formatting, its links, or its accessibility. Automatic conversion reduces manual work, but a lossy conversion that happens without notice conflicts with the current fail-closed behavior. Continuing to reject tables preserves control but requires manual edits.
- **Automatic and unattended publishing.** Conversion normally runs in WP-Cron after first publication, when the author may not be watching. In **Publish and email subscribers** mode, the result can be emailed immediately and cannot be unsent. Default mode creates drafts only.
- **No update path.** The plugin does not rewrite existing Substack drafts or live posts after later WordPress edits.
- **WordPress source content.** An automatic conversion during cross-posting could leave the WordPress post unchanged. An editor action that rewrites the WordPress table would change what appears on the WordPress site too.
- **Hosting requirements.** The plugin requires WordPress 6.2+ and PHP 8.0+, and conversion already requires PHP DOM. Image generation would need additional server capabilities that may not exist on every host.
- **Safety.** Any conversion still needs to reject unsafe links and handle unexpected cell content explicitly.

## Candidate solution options

**These are options to evaluate. None is chosen or recommended by this spec.**

### 1. Convert tables to bulleted lists

Emit a `bullet_list` using nodes the plugin already supports.

- A two-column table could become key/value bullets, such as **Microphone:** `grok_to_browser_mic`.
- A wider table could use one bullet per row, with the first cell as the label and the remaining cells labeled by their column headers, either in the same bullet or in separate following bullets.

Benefits:
- Small change that reuses existing list and inline conversion.
- Preserves bold, italic, inline code, and links.
- Text reflows on mobile, works in email, and is readable by screen readers.
- Matches the manual workaround accepted for the triggering post.

Trade-offs:
- Loses the grid, making it harder to compare values across rows or columns.
- Wide tables become long and repetitive when every row repeats the headers.
- Treating the first column as a label is not always correct.
- Nested lists are currently rejected, so a row with nested sub-bullets would need either a flat representation or nested-list support.
- Tables without headers, merged cells, and footers need additional rules.

### 2. Convert tables to preformatted monospace or code blocks

Emit a `code_block` with cells aligned by spaces, optionally using separators between columns.

Benefits:
- Keeps the visual relationship between rows and columns.
- Reuses the existing `code_block` node and needs no new dependency.
- Remains selectable text.

Trade-offs:
- The existing code block is plain text, so links and inline formatting would be lost unless link URLs were written out separately.
- Long lines may scroll horizontally or wrap on mobile and in email, breaking alignment.
- Emoji and wide characters make alignment harder.
- Screen readers may read the separators awkwardly, and the content looks like source code rather than article text.

### 3. Render tables to images and upload them

Generate an image of the table on the WordPress server and upload it through Substack's image pipeline.

Benefits:
- Preserves the visual layout most closely, including for comparison tables.
- The plugin already uploads featured images with `ApiClient::upload_image()` and can insert `captionedImage` nodes.

Trade-offs:
- The converter currently only transforms content and does not itself make Substack requests. It would need to coordinate with `Publisher::process()`, while still ensuring that a post with other unsupported content fails before anything is sent.
- Requires a rendering library or PHP extension, fonts, and handling for different languages and inline formatting.
- Links inside cells would no longer be clickable, and readers could not select or copy the text.
- Accessibility depends on alternative text. The current image node in the plugin only sets `src`; support for alt text would need to be checked.
- Large tables may become too small to read on mobile, and blocked images leave email readers without the content.
- Adds upload failures and possible unused uploads when a later step fails.

### 4. Hybrid, structure-based, or user-configurable fallback

Choose a representation based on the table, or let the author choose.

- A structure-based rule could automatically convert simple tables, such as two-column tables without merged cells, and warn about or reject complex ones.
- A site-wide setting, a per-post setting, or a per-table editor control could let the author pick between lists, code blocks, images, and rejection.

Benefits:
- Can handle common simple tables automatically while keeping strict behavior for cases likely to lose meaning.
- Gives the author control when different tables in the same post need different treatment.

Trade-offs:
- More implementation, testing, and documentation.
- Defining "simple" requires deciding thresholds and edge cases.
- Settings add UI and can make behavior less predictable.
- A per-table choice that must be made before publishing may still interrupt the author, although it could be made before the post is published.

### 5. Keep strict rejection with a better editor message or conversion hint

Continue to reject tables, but improve the author experience.

- Show a table-specific error explaining how to rewrite the table, with an example.
- Warn the author before publishing that the post contains a table.
- Offer a one-click action that converts the table in the WordPress editor into a supported block, which the author can review or undo.

Benefits:
- Preserves the current fail-closed behavior and keeps the author in control of every change.
- A better error message is the smallest change among these options.
- A pre-publish warning would let the author fix the problem before publishing.

Trade-offs:
- Every post with a table still needs manual action.
- Converting the block in the editor changes the WordPress post itself.
- Pre-publish warnings and one-click actions require new editor UI.

## Questions for Dan

1. Is the main goal to cross-post without manual edits, or to keep the author in control whenever a table changes form?
2. What kinds of tables are common in posts: mostly two-column key/value tables like the triggering one, or also wider comparison tables?
3. Should the WordPress post be able to keep its table while only the Substack copy is converted?
4. Which content must always survive: cell text, headers, captions, links, inline code and other formatting, footers, or merged cells?
5. If an automatic conversion loses formatting or links, is a warning in WordPress enough, or should the post stop for review?
6. Should publish-and-email mode behave differently from draft mode, for example by stopping for review before sending a converted table to subscribers?
7. How important are mobile reading, email reading, and screen-reader accessibility for tables?
8. Should the author be able to choose a behavior globally, per post, or per table?
9. Should this also cover HTML tables in classic content, or only `core/table` blocks?
10. Should the plugin check whether Substack now accepts any native table representation before choosing a fallback?
11. Should posts already marked **Needs review** because of a table stay as they are until the author retries them manually?

## Out of scope for this change

- Implementing any option or changing plugin code.
- Changing support for other unsupported blocks.
- Bumping the plugin version, creating a tag or release, or deploying to any live site. The plugin stays at `0.1.2`.

## Checks

- Confirm that this change only adds this spec.
- Review the description of current behavior against the source files named above.
