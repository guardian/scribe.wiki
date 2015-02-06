## Can multiple Scribe instances be loaded on a page?

Yes, it should be possible to have multiple contenteditable instances wrapped with Scribe. You should initialise each one explicitly.

## Can you underline with Scribe?

Yes, but if you are using the [sanitizer plugin](https://github.com/guardian/scribe-plugin-sanitizer) then make sure you have whitelisted the underline element (`u`).