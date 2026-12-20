# Handlebars – use it as much as possible

### Philosophy

Prefer Handlebars templates over raw HTML string concatenation in page JS. Use `renderTemplate(name, data)` (defined in `utils.js`) for every significant DOM insertion.

> **Current exceptions** (avoid repeating these patterns in new code):
> - `js/auth.js` renders the signed-out nav links via string literals because the fragment is trivial and static.
> - Some pages render one-off error/not-found states as inline `<div class="empty-state">…</div>` strings. New error states should use a registered template instead.

### Template files

- The canonical source for each template lives in `templates/<name>.handlebars`.
- The compiled versions are inlined as template-literal strings in `js/templates.js` and registered as Handlebars partials via `Handlebars.registerPartial(name, Handlebars.compile(src))`.
- When you add a new template:
  1. Create `templates/<name>.handlebars` with the HTML fragment.
  2. Add the same string as a `const` in `js/templates.js` and register it in the `defs` map at the bottom.

### Registered Handlebars helpers (defined in `utils.js`)

| Helper | Usage | Output |
|---|---|---|
| `{{timeAgo isoDate}}` | `{{timeAgo createdAt}}` | `"3h ago"` |
| `{{excerpt content}}` | `{{excerpt content}}` | stripped, truncated plain text |
| `{{initial name}}` | `{{initial username}}` | first character, uppercased |
| `{{urlEncode str}}` | `{{urlEncode authorId}}` | URI-encoded value |
| `{{markdown content}}` | `{{markdown content}}` | rendered + sanitised HTML (`SafeString`) |
| `{{icon name}}` | `{{icon "pen-line"}}` | inline Lucide SVG (`SafeString`) |

Use these helpers inside templates instead of pre-computing values in JS. For example:

```handlebars
<a href="profile.html?id={{urlEncode authorId}}">{{authorName}}</a>
· {{timeAgo createdAt}}
<p>{{excerpt content}}</p>
```

### Calling templates from JS

```js
// Render a partial by name, returns an HTML string
container.innerHTML = renderTemplate('post-card', {
  id:         post.$id,
  title:      post.title,
  authorId:   post.authorId,
  authorName: post.authorName,
  content:    post.content,
  tags:       post.tags || [],
  createdAt:  post.$createdAt,
});

// Render a list of items
container.innerHTML = docs.documents
  .map(post => renderTemplate('post-card', { /* … */ }))
  .join('');
```

### Using partials inside templates

Register the partial with a dash-case name (e.g. `'post-card'`) then reference it with `{{> post-card}}` inside another template.

### Conditional and loop patterns

```handlebars
{{#if showFollow}}
  <button id="follow-btn"
    class="btn {{#if following}}btn-secondary{{else}}btn-primary{{/if}} btn-sm"
    data-target-id="{{authorId}}">
    {{#if following}}Unfollow{{else}}Follow{{/if}}
  </button>
{{/if}}

{{#each tags}}
  <a href="search.html?tag={{urlEncode this}}" class="tag">#{{this}}</a>
{{/each}}
```

### Empty / loading states

Use a dedicated template (e.g. `empty-feed`, `no-results`, `no-following`) for reusable empty states rather than inline strings. Loading indicators are the only exception; inline strings are acceptable there:

```js
container.innerHTML = '<div class="loading">Loading…</div>';
```

One-off, page-specific error messages (e.g. "Post not found") may also be inlined where a dedicated template would be overkill.
## Page structure conventions

Every page script follows this pattern:

```js
let currentUser = null;

async function initPageName() {
  await renderNav();           // always first
  currentUser = await getCurrentUser();
  // … page-specific setup
}

document.addEventListener('DOMContentLoaded', initPageName);
```

Every HTML page follows this structure:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Page Title – Octopus</title>
  <link rel="stylesheet" href="css/style.css" />
</head>
<body>

<nav id="nav">
  <a class="nav-logo" href="index.html">🐙 Octopus</a>
  <div class="nav-links" id="nav-links"></div>
</nav>

<div class="page-wrap">
  <div class="main-col">
    <!-- main content injected by JS -->
  </div>
  <aside class="sidebar">
    <!-- optional sidebar content -->
  </aside>
</div>

<!-- Required CDN scripts in fixed order -->
<script src="https://cdn.jsdelivr.net/npm/handlebars@4.7.8/dist/handlebars.min.js"></script>
<!-- Add marked + DOMPurify only on pages that render markdown -->
<!-- <script src="https://cdn.jsdelivr.net/npm/marked@11/marked.min.js"></script>   -->
<!-- <script src="https://cdn.jsdelivr.net/npm/dompurify@3.2.5/dist/purify.min.js"></script> -->
<script src="https://cdn.jsdelivr.net/npm/appwrite@16/dist/iife/sdk.js"></script>
<script src="js/config.js"></script>
<script src="js/appwrite.js"></script>
<script src="js/templates.js"></script>
<script src="js/utils.js"></script>
<script src="js/icons.js"></script>
<script src="js/auth.js"></script>
<script src="js/pages/<page-name>.js"></script>
</body>
</html>
```
