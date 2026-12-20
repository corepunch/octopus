# Tests

There is no test runner or framework. Because there is no npm, do **not** add Jest, Mocha, or any other npm-based test tool.

The `tests/` directory holds plain HTML test files. To add tests for utility functions or Handlebars helpers, create `tests/<name>.test.html`:
- Load the same CDN scripts as a normal page (add `marked`/`DOMPurify` if the file under test needs them).
- Import the JS file under test with a `<script src="../js/…">` tag.
- Run assertions using the inline helper below.
- Open the file directly in a browser; all results appear in the console.

```js
function assert(label, actual, expected) {
  const ok = JSON.stringify(actual) === JSON.stringify(expected);
  console[ok ? 'log' : 'error'](`${ok ? '✓' : '✗'} ${label}`, ok ? '' : `\n  expected: ${JSON.stringify(expected)}\n  actual:   ${JSON.stringify(actual)}`);
}
```

See `tests/utils.test.html` for a working example covering `timeAgo`, `excerpt`, `escapeHtml`, and `parseTags`.
