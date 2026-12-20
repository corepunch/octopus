# Octopus

Octopus serves static pages on GitHub Pages with Appwrite. Edit XHTML in
`src/` and the shared `src/page.xsl`. Use `bash scripts/build.sh` for page
changes. Never edit generated `dist/*.html` by hand. Keep CDN dependencies
in order and avoid npm or a separate JavaScript build.

## On-demand guides

- [File layout, XHTML, XSLT and script loading](../docs/agents/pages.md)
- [Handlebars and page conventions](../docs/agents/templates.md)
- [Appwrite schema and API usage](../docs/agents/appwrite.md)
- [CSS, icons and action bars](../docs/agents/design.md)
- [Browser checks for changed utilities and helpers](../docs/agents/tests.md)

## Security

- Never trust user-generated content. All template output is auto-escaped by Handlebars by default.
- Use `{{markdown content}}` (which wraps `renderMarkdown` + DOMPurify) when rendering markdown; never use `{{{triple-stache}}}` for user content.
- Never store secrets in source files. API keys live in GitHub Secrets and are passed to scripts at runtime.
- The Appwrite `client.ping()` call in `appwrite.js` verifies the connection on every page load and logs a warning to the console if it fails.
