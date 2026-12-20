# CSS

- All styles live in `css/style.css`. Do not add inline `<style>` blocks.
- Use the existing utility classes: `.btn`, `.btn-primary`, `.btn-secondary`, `.btn-danger`, `.btn-sm`, `.btn-nav-primary`, `.alert`, `.alert-error`, `.alert-success`, `.loading`, `.empty-state`, `.post-card`, `.widget`, `.form-group`, `.form-control`, `.tag`, `.avatar`, `.post-actions`, `.action-btn`.
- Inline styles are acceptable only for one-off layout tweaks directly on an element (e.g. `style="margin-top:10px"`), matching the existing code style.

---

## Icons

### Source

All icons come from **[Lucide](https://lucide.dev)** (MIT licence, https://lucide.dev).
They are inlined as SVG strings in `js/icons.js` — **no CDN script tag is needed**.
The SVGs use `stroke="currentColor"` so they inherit the surrounding text / button colour automatically.

### Available icons

| Key | Usage |
|---|---|
| `pen-line` | Write / New Post |
| `user` | Profile |
| `log-out` | Sign Out |
| `log-in` | Sign In |
| `user-plus` | Sign Up / Follow |
| `user-minus` | Unfollow |
| `search` | Search |
| `users` | Find people / followers list |
| `settings` | Edit Profile |
| `message-circle` | Comment |
| `repeat-2` | Repost |
| `share-2` | Share |
| `x` | Cancel / close |
| `send` | Publish / submit |

To add a new icon: copy the SVG path data from https://lucide.dev, add an entry to the `ICONS` object in `js/icons.js`, and document it in this table.

### Using icons in Handlebars templates

Use the `{{icon "name"}}` helper (registered in `utils.js`). It returns the SVG as a `SafeString` — the icon name is always a hard-coded string, never user input.

```handlebars
<a href="create.html" class="btn btn-primary btn-sm">{{icon "pen-line"}} New Post</a>
<button class="btn btn-danger btn-sm">{{icon "log-out"}} Sign Out</button>
```

Always put the icon **before** the label text with a single space separator.

### Using icons in static HTML (xhtml source files)

For buttons and links that are hard-coded in `src/*.xhtml`, add a `data-icon="name"` attribute.
`js/icons.js` processes these automatically at `DOMContentLoaded`:

```xml
<button class="btn btn-primary" type="submit" data-icon="search">Search</button>
<a href="index.html" class="btn btn-secondary" data-icon="x">Cancel</a>
```

### Using icons in plain JS string concatenation

When building HTML strings in JS (e.g. `auth.js` signed-out nav), reference `ICONS` directly:

```js
'<a href="signin.html">' + ICONS['log-in'] + ' Sign In</a>'
```

Guard with `typeof ICONS !== 'undefined'` if the call-site might run before `icons.js` loads.

### Post action bar

Post cards and the single-post view include a `.post-actions` bar with `.action-btn` elements for comment, share, and repost. The share button carries `data-share-id` and `data-share-title` attributes; a document-level click listener in `utils.js` calls `sharePost(id, title)`, which uses the Web Share API with a clipboard fallback.
