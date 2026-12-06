# From My Kitchen
"From My Kitchen" is a recipe-sharing web app for home cooks who want to adapt recipes to the ingredients they have on hand. For example, if a cookie recipe calls for 250g of butter and you have 125g, entering that amount scales all other ingredients. The app can also scale recipes by servings. When browsing shared recipes, cooks can use dietary tags to filter out recipes containing ingredients they want to avoid. We built the website with Next.js and TypeScript. Vercel hosts the app, and Neon hosts its PostgreSQL database.

## Team information

| Team member | Student number | Preferred email |
| --- | --- | --- |
| Rachel Zhu | 1006661676 | rachelzrq.zhu@mail.utoronto.ca |
| Grace Cheng | 1006721772 | grace.cheng@mail.utoronto.ca |

## Individual Contributions
- **Rachel Zhu** proposed the project and led backend development. She implemented recipe persistence and private image storage, added two-account checks for access permissions, and built the service that creates independent private copies of published recipes. [Recipe and storage services](https://github.com/rachelrzhu/ece1724project/commit/5b5996573cbc586e42793dc9b778f8f74c812a04) · [Two-account verification](https://github.com/rachelrzhu/ece1724project/commit/7d66df0e86b4bcbabb7cd3b898e841d24213f837) · [Private recipe copies](https://github.com/rachelrzhu/ece1724project/commit/c92cbf5df8342f27aba4e379aa7b1c0e22ab0502)
- **Grace Cheng** led frontend development. She built the recipe discovery and navigation interface, connected the recipe detail page to the Redux ingredient-scaling workspace, and redesigned the app’s visual identity as From My Kitchen. [Discovery and navigation](https://github.com/rachelrzhu/ece1724project/commit/0b5b83debc2afb5b9d99a7a158335949ebd8f42c) · [Scaling interface](https://github.com/rachelrzhu/ece1724project/commit/06367d2f8efd4cb4dc113e72767ee5fd945a6db6) · [Visual redesign](https://github.com/rachelrzhu/ece1724project/commit/1e047f15092f20131e780213adca827fc79e7550)

## Motivation and objectives
Recipes usually list ingredient amounts for a fixed number of servings. When someone wants to cook for a different number of people, they must recalculate those amounts themselves. They may also need to make a smaller batch because they have a limited amount of an ingredient. Manual calculations can introduce errors, while keeping recipes in browser bookmarks and personal notes makes changes difficult to track. People with dietary preferences or restrictions may also find it difficult to identify suitable recipes when ingredient information is incomplete or inconsistently written.

We propose a recipe-sharing application where users can create, browse, and save recipes. Its main feature will automatically adjust ingredient quantities based on either the desired number of servings or the available amount of one selected ingredient. For example, a user could change a four-serving recipe to two servings, or halve a recipe that requires 400 g of flour when they have only 200 g. Users can bookmark recipes, with editable personal copies and dietary filtering planned as later features.

The application will adjust ingredient quantities while keeping the original cooking instructions. Users will be reminded that cooking time and temperature may need separate adjustments. If implemented, dietary filtering will flag listed ingredients that match a user’s restrictions, but it will not guarantee that a recipe is free from allergens or cross-contact.

## Features
- **Adaptive ingredient scaling.** Cooks can resize a batch by serving count or by the amount of one ingredient on hand, and view quantities in original, metric, or imperial units.
- **Recipe discovery.** Readers can browse cards or a list, search by title or ingredient, explore a cook’s public recipes, and filter by available time, excluded ingredients, or dietary preferences.
- **Multilingual reading and search.** The interface and built-in recipes support English, French, and Chinese. Ingredient searches recognize names across all three languages, and supported browsers can translate cook-authored text on the device.
- **Recipe sharing.** Authors can draft, edit, and publish recipes with cover photos. Readers can bookmark, react, or make a private copy to adapt.
- **Profiles and appearance.** Cooks can personalize their public profiles. The interface supports mobile navigation and remembers language and theme choices.

### Advanced features
- **Authentication and authorization (Better Auth).** Cooks can register and sign in with an email address and password. When Google sign-in is configured, users can also sign in with their Google account. The server checks the session before allowing edits. Publishing a recipe gives readers access to its cover photo, and making it private restricts both the recipe and its cover to the owner.
- **Shared scaling state (Redux Toolkit).** Changing the flour available from 500 g to 250 g in the four-serving example updates the serving estimate to two and halves every measured ingredient. The controls, preview, and warnings all read from the same state. **Undo** restores the previous settings, and **Reset** returns to the original quantities.
- **File handling and processing (Sharp).** Before storing a cover photo, the server checks its byte signature, reads its dimensions and format, and decodes the pixels to catch corrupt images. Uploads are limited to 3 MiB and 16 million pixels. This lets the server reject a text file renamed to `.png` and detect a damaged image with a valid header.
- **Real-time functionality.** Recipe likes and dislikes are shared across users. When one cook reacts, the server saves the vote and revalidates the displayed totals. Another cook sees the updated count on their next page request. Automatic updates to a second cook’s already-open page are unverified.

## User guide
1. Open **Explore** and search for a title or ingredient. Open a result to read its ingredients and ordered steps.
2. Change the target servings, or select a measured ingredient and enter the available amount in a compatible unit. Check the adjusted quantities and any fractional-count warnings. Use **Undo** to revisit the previous setting and **Reset** to restore the base quantities. Review cooking times yourself when changing batch size.
3. Open **Account** and register or sign in. In the recipe editor, enter servings, ingredients and steps, optionally attach a cover, and save. Go to **My recipes** to edit, publish, change visibility, or delete your recipe.
4. Bookmark a public recipe and find it in **Saved**. To change someone else’s ingredients or steps, open the public recipe and make a private copy. Edits to the copy belong to your account.
5. Set preferences and allergens under **Account**. Return to discovery and enable the option to hide recorded conflicts. An unreviewed ingredient means the catalogue has insufficient information to assess it.
6. Use the language switcher in the header to choose English (**EN**), French (**FR**), or Chinese (**中**). The site remembers user's choice for future visits.

## Development guide
### 1. Set up the environment
Clone the repository or extract the project ZIP and open a terminal in the folder containing `package.json`. Install Node.js 24 with npm and PostgreSQL 18 command-line tools. Confirm that the following commands print the expected versions. The first package installation requires internet access.

```bash
node --version
npm --version
initdb --version
pg_ctl --version
```

### 2. Initialize the local database and start the app
Use a fresh checkout for the seeded demo. Setup creates a Git-ignored `.env.local` with the loopback database URL, app origin, and a generated authentication secret. If the checkout already has settings for another environment, use a separate checkout for the demo.

```bash
npm ci
npm run poc:setup
npm run poc:dev
```

Setup starts PostgreSQL on port 55432, applies the committed Prisma migrations, and seeds recipes and two demo accounts. Open [the local app](http://127.0.0.1:3100) and leave the terminal running. The demo keeps the database and uploaded images in `.local-poc/`. All checks in step 3 can run without Neon, Google, or Vercel credentials.

### 3. Verify the local workflows
| Workflow | What to do | Expected result |
| --- | --- | --- |
| Sign-in and publishing | In separate browser profiles, sign in as `rachel@savor.local` and `grace@savor.local`. Both local demo accounts use `SavorKitchen2026!`. As Rachel, create a private four-serving recipe with 400 g of flour and a cover. Give Grace the detail URL, then publish the recipe and reload it as Grace. | Grace can open the recipe and see its cover after publication. While it is private, only Rachel can open it. |
| Scaling |Set the target to two servings. Reset, switch to ingredient mode, and enter 200 g of flour. | Both adjustments show 200 g of flour for two servings. Reset restores four servings and 400 g. |
| Bookmarks and access | Bookmark Rachel’s public recipe as Grace and open **Saved**. As Rachel, make the recipe private again. Refresh Grace’s saved list and reopen the original URL. | Grace can find the bookmark while the recipe is public and loses access after Rachel makes it private. |

To verify the API and browser workflows automatically, run these commands in a second terminal from the project folder while the seeded app is running:

```bash
npm run poc:verify
npx playwright install chromium
npm run test:product
```

The API check signs in and verifies cover access before and after publication. The browser check exercises two independent sessions, ingredient search, bookmarks, and visibility changes. For lint, type checking, and the isolated automated tests, run `npm run check`. When finished, stop the web server with **Ctrl+C** and run `npm run poc:stop-db`. To resume with the same data, run `npm run poc:setup` followed by `npm run poc:dev`.

### 4. Configure and verify cloud storage locally (optional)
Use this workflow to exercise the real private Vercel Blob service from a local app.

1. In a separate checkout, run `npm run setup -- --install-only` to install the locked dependencies and prepare `.env.local`. The [environment template](.env.example) lists the supported settings.
2. Set `DATABASE_URL` to a dedicated development PostgreSQL database, such as a Neon development branch. Set `DIRECT_URL` if migrations use a separate direct connection. For an empty database, run `npm run db:migrate`. For a database with existing tables, follow the [baseline instructions](prisma/README.md#existing-database-with-users-and-files) first.
3. Create or select a **private** Vercel Blob store for development. Put its read/write token in `BLOB_READ_WRITE_TOKEN` in `.env.local`. Leave `POC_LOCAL_ONLY` unset. Keep the generated `BETTER_AUTH_SECRET` and set `BETTER_AUTH_URL` to the origin you will open, normally `http://localhost:3000`. For optional Google sign-in, follow the [OAuth callback setup](docs/deployment.md#google-sign-in).
4. Run `npm run env:check` to validate configuration, then `npm run storage:probe` to check read access to the database and Blob store. Run `npm run dev`, open the configured origin, register an account, and upload a cover in the recipe editor. Save and reopen the recipe to confirm that the app retrieves the stored image.
5. To check the live storage round trip independently, run `npm run storage:check` with a development database role that can create schemas. The check writes and reads a sample image, tests database rollback, removes its test data, and records its [results](docs/storage-test-results.json).

## Project docs
- [Architecture](docs/architecture.md) and [requirements](docs/requirements.md) cover the data model, permissions, and scaling rules.
- [Database workflow](prisma/README.md) covers migrations, local test data, and existing databases.
- [Deployment guide](docs/deployment.md) covers releases from `dev` through `preprod` to `main`.

## Technical stack and architecture
Next.js serves the React pages and TypeScript API routes from the same process. Tailwind CSS and HeroUI provide the interface. Prisma stores structured recipe and account data in PostgreSQL (Neon in the hosted configuration). Vercel Blob stores private cover images. PostgreSQL holds the file metadata so the application can check access when serving an image.

The two advanced features are session-based authentication and the Redux Toolkit scaling workspace. Better Auth identifies the caller on the server before a recipe mutation. Within a recipe page, Redux tracks the selected scaling mode, inputs, and undo history. Selectors derive quantities and warnings from the base recipe on each change, avoiding cumulative rounding errors. A row such as “salt to taste” retains its note. Mass and volume each support conversions within their own unit family.

- The Next.js App Router serves discovery at `/`, sign-in and registration at `/account`, the editor at `/recipes/new`, and recipe details at `/recipes/[id]`. Shared UI lives in `app/_components/`. Recipe mutations run through `app/actions.ts`.
- Explore searches public recipes by title or ingredient. Sign in to create and manage recipes under **My recipes** and revisit bookmarks under **Saved**. New recipes are private until you publish them.
- On a recipe page, scale the ingredient list by target servings or by the amount of one ingredient you have. Use **Undo** to recover the previous settings or **Reset** to return to the base recipe. The cooking instructions stay as written. See the [scaling workspace](docs/recipe-scaling.md).
- Open a public recipe while signed in to make an editable private copy. It includes the original quantities, units, and ordered steps. You can edit it and upload your own cover from the recipe editor.
- Set dietary preferences and allergens in **Account** to see ingredient matches when browsing recipes. You can hide recipes with recorded conflicts. Ingredients outside the catalogue stay visible and are marked as unreviewed.
- `app/api/health/route.ts` serves `GET /api/health`, a liveness endpoint that returns `{ "status": "ok" }` without checking cloud services.
- `lib/db/client.ts` creates the server-only Prisma client lazily. `prisma/schema.prisma` defines profiles, file metadata, recipes, ingredients, steps, and bookmarks.
- `lib/recipes/` contains Zod input contracts and owner-scoped creation, detail, listing, update, and delete services. Product Server Actions use the Better Auth session reader to authorize recipe and bookmark changes.
- `lib/storage/` validates actual image content, writes private Blob objects and file metadata, compensates failed writes, and provides owner-scoped reads.
- The homepage and account form offer **Continue with Google** when the provider is configured. Use **Account** to see the signed-in email after the callback. [Google sign-in setup](docs/deployment.md#google-sign-in)
- `/backend-test` is a temporary development-only interface for recipe CRUD and image uploads.

On subsequent runs, setup adds missing keys from `.env.example` and preserves existing values. Database features use `DATABASE_URL`. Private image services also require `BLOB_READ_WRITE_TOKEN`. Get development credentials from the project owner and keep them in `.env.local`, which is ignored by Git. The authentication API uses `BETTER_AUTH_URL` and `BETTER_AUTH_SECRET`. If an older environment file has an empty secret, set it to a unique value of at least 32 characters before using authentication.

Migrations are explicit. Read the [database workflow](prisma/README.md) before running `npm run db:migrate`, especially against an existing database with `users` and `files` tables. The automated tests use isolated in-memory PostgreSQL and do not access Neon or Blob.

## Everyday use
Run `npm run dev` to start the app again. After a dependency change, stop the dev server and rerun `npm run setup`.

| Command | When to use it |
| --- | --- |
| `npm run check` | Run Prisma validation, lint, TypeScript, and the unit and migration tests. |
| `npm test` | Run the test suite on its own. |
| `npm run test:product` | Run the two-account browser check against the seeded local app. |
| `npm run build` | Check the production build. |
| `npm run setup -- --install-only` | Install dependencies without starting the app. |
| `npm run dev -- --port 3002` | Start the dev server on a specific port. |
| `npm run env:check` | Check local configuration and see which services have credentials configured. |
| `npm run storage:probe` | Check read access to the configured development database and Blob store. |

For the browser check, start the [seeded local app](prisma/README.md#local-database-and-api-tests) with `npm run poc:dev`. In a second terminal, run `npx playwright install chromium` once, then `npm run test:product`. The test creates a recipe and cover, searches by ingredient, bookmarks from two tabs, makes the recipe private, and verifies the reader loses access after refresh. It deletes the test recipe and signs out both accounts. The uploaded file remains eligible for the local cleanup command after 24 hours.

## Simple local backend tester
Set `DATABASE_URL` in `.env.local` to your development database. Add `BLOB_READ_WRITE_TOKEN` if you're testing image uploads. From the project folder, run:

```bash
npm run backend-test:setup
npm run dev -- --hostname 127.0.0.1
```

Open `/backend-test` on the local address printed by Next.js. You can create a recipe, edit its ingredients and first cooking step, upload a cover, and inspect each HTTP response. For an ingredient like “salt to taste,” leave the quantity blank and enter “to taste” in the note.

The tester uses a fixed user in a separate PostgreSQL schema and stores its local configuration in the Git-ignored `.backend-test.json`. Its APIs accept loopback development requests and return 404 in production. Test recipes survive server restarts. When you finish with all the test data in that schema, run the following command to remove the schema, uploaded images, and local configuration.

```bash
npm run backend-test:cleanup
```

The test APIs are `GET/POST/PATCH/DELETE /api/backend-test/recipes` (use `?id=...` for a single recipe) and `GET/POST/DELETE /api/backend-test/images`. Writes require a matching `Origin` header, which the test page sends automatically.

For repeatable checks, use the [Postman collections](postman/README.md). The [November 8 CRUD review](docs/crud-review.md) records the requests, results, and fixes from that run.

## Manual live storage check
For a read-only connectivity check, run `npm run storage:probe`. It checks access to the existing database tables and lists up to one Blob object without printing object names or credentials.

With development database and Blob credentials configured, run `npm run storage:check`. It creates a temporary PostgreSQL schema, checks recipe writes and rollback, uploads and reads a sample image, then removes its test data. The database role needs permission to create schemas. The script writes its [results](docs/storage-test-results.json) to the repo.

## Troubleshooting
| Problem | What to try |
| --- | --- |
| Node or npm is missing | Install Node.js 24 with npm, reopen the terminal, and run `node --version`. With nvm, run `nvm install` and `nvm use` in the project folder. |
| PowerShell blocks `npm.ps1` | Use `setup.cmd` or run `npm.cmd run setup`. |
| npm can't find `package.json` | Open a terminal in the extracted project folder. |
| Server already running | Use the URL in the existing terminal, or stop that server with **Ctrl+C** before running setup. If a crash left a stale lock, confirm the server has stopped before removing `.next` and restarting. |
| The page won't open | Check the **Local** URL in the terminal. Next.js can choose a different port if 3000 is busy. |
| Package or font download fails | Check your connection or proxy, then rerun the command. 
## Deployment
The [production application](https://ece1724project.vercel.app) is configured on Vercel from the `main` branch. The [deployment guide](docs/deployment.md) documents preview environments, database configuration, private Blob storage, and Google sign-in callbacks.

## AI Assistance & Verification
Our team designed the website and its architecture. We used AI primarily to turn those decisions into draft code and to help write documentation. During an AI-assisted review, we found a gap in the proposed rule for recipe photos. Restricting each cover to its uploader would prevent other cooks from seeing the photo on a published recipe. We changed the rule so anyone can see a public recipe’s cover and only the author can see a private recipe’s cover. Testing this rule requires a second account because the author can see the cover in both cases. Our browser test checks whether a reader can open the cover after publication and loses access when the author makes the recipe private again. A separate integration run passed all 17 database and storage checks, including two-user permissions and a private image upload and read. [Browser test](scripts/check-product.mjs) · [Integration results](docs/crud-review.md) · [AI interaction examples](ai-session.md)
