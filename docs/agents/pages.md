# Folder structure

```
octopus/
├── src/                # XHTML page sources — edit these, not the generated HTML
│   ├── page.xsl        # Shared XSLT template (nav, head, script tags)
│   ├── index.xhtml
│   ├── signin.xhtml
│   ├── signup.xhtml
│   ├── create.xhtml
│   ├── search.xhtml
│   ├── post.xhtml
│   ├── profile.xhtml
│   ├── about.xhtml
│   ├── terms.xhtml
│   ├── privacy.xhtml
│   └── impressum.xhtml
│
├── css/
│   └── style.css       # Single global stylesheet
│
├── js/
│   ├── config.js       # Appwrite endpoint / project / collection IDs
│   ├── appwrite.js     # Appwrite SDK initialisation (client, account, databases)
│   ├── templates.js    # All Handlebars templates compiled + registered as partials
│   ├── utils.js        # Shared helpers (escapeHtml, timeAgo, renderTemplate, sharePost, …)
│   ├── icons.js        # Lucide SVG icon strings + {{icon}} Handlebars helper
│   ├── auth.js         # getCurrentUser, signIn, signUp, logout, renderNav
│   └── pages/
│       ├── index.js    # Feed page logic
│       ├── post.js     # Single post page logic
│       ├── profile.js  # Profile page logic
│       ├── search.js   # Search page logic
│       ├── create.js   # Create/edit post logic
│       ├── signin.js   # Sign-in page logic
│       └── signup.js   # Sign-up page logic
│
├── templates/          # Canonical Handlebars source files (*.handlebars)
│   ├── post-card.handlebars
│   ├── post-header.handlebars
│   ├── post-author.handlebars
│   ├── more-posts.handlebars
│   ├── profile-header.handlebars
│   ├── user-widget.handlebars
│   ├── guest-widget.handlebars
│   ├── user-result.handlebars
│   ├── nav-auth.handlebars
│   ├── section-heading.handlebars
│   ├── no-results.handlebars
│   ├── no-following.handlebars
│   ├── empty-feed.handlebars
│   └── sign-in-prompt.handlebars
│
└── scripts/            # Bash provisioning / seeding scripts (no Node required)
    ├── provision-appwrite.sh
    └── seed-appwrite.sh
```

Each HTML page is standalone – it loads its own `<script>` tags in the order described below and calls `document.addEventListener('DOMContentLoaded', initXxx)`.

---

## XHTML + XSLT build system

### How pages are authored

- **Never edit generated HTML files directly.** All pages are authored as small XHTML files in `src/` and transformed into `dist/*.html` by `scripts/build.sh` using `xsltproc`.
- The shared template `src/page.xsl` wraps every page with the `<nav>`, `<head>`, and CDN `<script>` tags.
- To build locally: `bash scripts/build.sh` (requires `xsltproc` — `apt install xsltproc` or `brew install libxslt`).

### Page element attributes

```xml
<page title="…"           ← <title> text
      name="…"            ← page script basename (js/pages/<name>.js); omit for static pages
      type="feed|static"  ← layout type (default: "feed")
      markdown="true|false">  ← include marked + DOMPurify CDN scripts
  <body>…page HTML…</body>
</page>
```

### Layout types

| `type` | Description |
|---|---|
| `feed` (default) | Two-column layout with sidebar. Page JS (`js/pages/<name>.js`) is loaded. Use for interactive pages with Appwrite data. |
| `static` | No sidebar. Content is wrapped in `.static-col` (680 px centred). No page-specific JS — auth/nav scripts are still loaded so the nav bar renders. Use for legal pages, About, etc. |

### Adding a new feed page

1. Create `src/<name>.xhtml` with `<page title="…" name="<name>" type="feed">`.
2. Create `js/pages/<name>.js` with the page logic.
3. Place the two-column layout (`.page-wrap`, `.main-col`, `.sidebar`) inside `<body>`.

### Adding a new static page

1. Create `src/<name>.xhtml` with `<page title="…" type="static">` (no `name` attribute needed).
2. Place content inside `<div class="static-col">…</div>` within `<body>`.
3. No page-specific JS file is required.

---

## Script loading without npm

**Never add a `package.json`, `node_modules`, or a separate JavaScript build tool.**

- All dependencies are loaded from CDN `<script>` tags. The **required** scripts that every page must load, in this fixed order:

  ```html
  <script src="https://cdn.jsdelivr.net/npm/handlebars@4.7.8/dist/handlebars.min.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/appwrite@16/dist/iife/sdk.js"></script>
  <script src="js/config.js"></script>
  <script src="js/appwrite.js"></script>
  <script src="js/templates.js"></script>
  <script src="js/utils.js"></script>
  <script src="js/auth.js"></script>
  <script src="js/pages/<page-name>.js"></script>
  ```

- Add `marked` and `DOMPurify` **only on pages that render markdown** (currently `index.html`, `post.html`, `create.html`). Place them immediately before the Appwrite SDK script:

  ```html
  <script src="https://cdn.jsdelivr.net/npm/marked@11/marked.min.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/dompurify@3.2.5/dist/purify.min.js"></script>
  ```

  `utils.js` guards every call with `typeof marked` / `typeof DOMPurify`, so pages that omit these scripts still work correctly.

- The load order matters: `config.js` → `appwrite.js` → `templates.js` → `utils.js` → `icons.js` → `auth.js` → page script.
- Pin CDN dependencies to their **exact version** as shown in the snippets above (e.g. `handlebars@4.7.8`, `dompurify@3.2.5`). Only update a pinned version when there is a known breaking change or security fix.
- Provisioning and seeding scripts use only `bash`, `curl`, and `jq` – no Node.
