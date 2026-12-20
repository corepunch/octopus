# Appwrite usage

### Configuration (`js/config.js`)

```js
const APPWRITE_ENDPOINT   = 'https://fra.cloud.appwrite.io/v1';
const APPWRITE_PROJECT_ID = '69f1c06800389dc6a1a0';
const APPWRITE_DB_ID      = 'octopus-db';

// Collection IDs – must match the provision script
const COL_POSTS   = 'posts';
const COL_FOLLOWS = 'follows';
const COL_USERS   = 'profiles';
```

Never hard-code endpoint / project IDs outside `config.js`.

### Client initialisation (`js/appwrite.js`)

```js
const { Client, Account, Databases, Query, ID } = Appwrite;

const client    = new Client().setEndpoint(APPWRITE_ENDPOINT).setProject(APPWRITE_PROJECT_ID);
const account   = new Account(client);
const databases = new Databases(client);
```

`account` and `databases` are globals available in every page script.

### Authentication patterns (`js/auth.js`)

```js
// Get current user (returns null if not logged in)
const user = await getCurrentUser();

// Sign in
await signIn(email, password);

// Register
const user = await account.create(ID.unique(), email, password, name);

// Sign out
await logout(); // redirects to index.html

// Render nav bar (call on every page)
await renderNav();
```

Always call `renderNav()` at the top of every `initXxx()` function.

### Database patterns

```js
// Read a single document
const post = await databases.getDocument(APPWRITE_DB_ID, COL_POSTS, postId);

// List documents with filters
const docs = await databases.listDocuments(APPWRITE_DB_ID, COL_POSTS, [
  Query.equal('authorId', userId),
  Query.orderDesc('$createdAt'),
  Query.limit(30),
]);

// Create a document
await databases.createDocument(APPWRITE_DB_ID, COL_FOLLOWS, ID.unique(), {
  followerId:  currentUser.$id,
  followingId: targetId,
});

// Delete a document
await databases.deleteDocument(APPWRITE_DB_ID, COL_FOLLOWS, docId);

// Search (fulltext index required on the attribute)
const results = await databases.listDocuments(APPWRITE_DB_ID, COL_POSTS, [
  Query.search('title', query),
  Query.limit(20),
]);
```

### Database schema (collections)

| Collection | Key attributes |
|---|---|
| `posts` | `title` (string 256, **required**), `content` (string 65535), `authorId` (string 36, required), `authorName` (string 128, required), `tags` (string[] 64), `published` (bool), `postType` (string 16: `"text"\|"photo"\|"quote"\|"link"`), `linkUrl` (string 2048), `imageId` (string 36), `quoteSource` (string 256), `userText` (string 2048) |
| `follows` | `followerId` (string 36, required), `followingId` (string 36, required) |
| `profiles` | `userId` (string 36, required), `username` (string 128, required), `bio` (string 1024) |

The profile document ID is always the Appwrite user `$id`.

> **`title` is always required** when creating a `posts` document, regardless of post type.
> - For `text` posts: set `title` to the user-supplied title string.
> - For `photo`, `quote`, and `link` posts: `title` must still be present. Use the photo caption, quote text summary, or link headline as the value — never omit the field or the Appwrite API will reject the document with *"Missing required attribute: title"*.
>
> The UI (`create.js`) initialises `docData` with `title: ''` so the field is always sent. Scripts and server-side code must do the same — always include `title` in the document payload.

### Appwrite metadata fields

Appwrite injects `$id`, `$createdAt`, `$updatedAt`, `$permissions` on every document. Use `$id` as the document identifier and `$createdAt` for timestamps.

### Error handling

Wrap every Appwrite call in try/catch. Show user-facing errors via `showAlert(elementId, message, 'error')` (defined in `utils.js`). Log technical errors to `console.error`.
