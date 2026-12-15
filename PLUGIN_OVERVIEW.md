Use the full width of the bb thread pane for messages, the composer, and cards
above the composer instead of capping them at 760px, so conversation prose
aligns cleanly with wide Markdown tables on large monitors.

## What you get

- **Full-width thread column:** Removes the 760px width cap on the thread
  transcript so wide code blocks, diffs, and prose use available horizontal
  space.
- **Matching composer width:** Widens the composer box and cards above it to
  match the transcript column.
- **Instant toggle:** Enabling or disabling the plugin applies immediately in
  every open bb window with no reload required.

## How it works

The plugin registers one frontend content script that injects a single
`<style>` element setting `max-width: none !important` on bb's thread
transcript container and composer container. When you disable or reload the
plugin, the content script removes its `<style>` element and bb returns to its
default 760px layout.

The plugin makes no network requests, reads no thread content, and stores no
state.

## Requirements

- bb `0.50` or later.
- To restore bb's default layout at any time, run `bb plugin disable fullwidth`.
