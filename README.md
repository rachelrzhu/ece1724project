# From My Kitchen

From My Kitchen is a recipe-sharing app for home cooks. You can save a recipe once and adjust it to the number of people at the table or the amount of an ingredient you have. If a four-serving recipe calls for 400 g of flour and you have 200 g, the app shows the quantities for two servings. The original recipe stays available for the next time you cook.

[Open the live app on Vercel](https://frommykitchen.vercel.app/) · [Run it locally](#development-guide)

## Motivation and objectives

Recipes usually list ingredient amounts for a fixed number of servings. When someone wants to cook for a different number of people, they must recalculate those amounts themselves. They may also need to make a smaller batch because they have a limited amount of an ingredient. Manual calculations can introduce errors, while keeping recipes in browser bookmarks and personal notes makes changes difficult to track. People with dietary preferences or restrictions may also find it difficult to identify suitable recipes when ingredient information is incomplete or inconsistently written.

We wanted cooks to be able to adapt a saved recipe to the servings or ingredients available, keep their own variations, and find recipes that fit their dietary preferences. The app scales ingredient quantities while preserving the original instructions. Cooks review time and temperature themselves. Dietary filters use recorded ingredient information and cannot establish that a dish is free of allergens or cross-contact.

## Features and user guide

| What you want to do | How to do it |
| --- | --- |
| Find a recipe | Open **Find recipes** in the top navigation and search by title or ingredient. Switch between **Cards** and **List**, or select a cook’s name to see their public recipes. |
| Choose a language | Use **EN**, **FR**, or **中** in the header. The site starts in a supported browser language and remembers your choice across visits. |
| Change the appearance | The moon or sun button in the header switches between light and dark mode. The site follows your device setting until you choose one. On a phone, open the menu beside the site name to browse recipes or reach your account. |
| Read a recipe in your language | The built-in recipes include English, Chinese and French titles, descriptions, ingredient notes and directions. Desktop Chrome can translate cook-authored text on your device and may ask to download a language pack the first time. **Show original** restores the cook’s wording. |
| Find or exclude an ingredient | **Egg**, **鸡蛋**, and **œuf** match the same catalog ingredient in search and filters. Catalog ingredient names are available in all three languages, including when a device cannot translate recipe text. |
| Find something quick | Enter your available minutes in **Ready in** and choose **Search**. A 30-minute limit includes 30 minutes exactly. The filter uses combined prep and cook time or a published total-time estimate. Recipes with unknown times appear when you leave the limit blank. |
| Adjust a batch | Open a recipe and choose **By servings** or **By ingredient**. Enter your target servings or the quantity and unit you have. The measured ingredients update together. **Undo** restores the previous adjustment and **Reset** returns to the original quantities. Cooking times and instructions stay as written. |
| Change ingredient units | Under **Ingredients**, choose **Metric** for mL, L, g, and kg, or **Imperial** for teaspoons, tablespoons, cups, ounces, and pounds. **Original** shows the author’s units. Your browser remembers the choice for other recipes. |
| Write and publish | Sign in, choose **Share a recipe**, and add servings, ingredients, ordered steps, and an optional cover photo. Recipes start private. Choose public visibility to share one, or open **My recipes** to edit or delete it. |
| Save or adapt someone’s recipe | Bookmark a public recipe to find it under **Saved**. Choose **Make an editable copy** to get a private copy of its ingredients and steps. You can edit the copy and add your own cover. Signed-in cooks can also like or dislike recipes. Other readers see the updated totals when they reload the page. |
| Filter ingredients | In **Find recipes**, open **More filters** to exclude allergens or an ingredient by name, then choose **Apply filters**. Saved dietary preferences from **Account** also appear here. Remove an applied filter individually or use **Clear filters** to reset the search and filters together. |
| Manage your profile | Register with email and password, or use Google sign-in when configured. In **Account**, edit your display name, username, and avatar or open your recipe page. |

## Stack and architecture

| Layer | Implementation |
| --- | --- |
| Web app | Next.js 16 App Router, React 19, and TypeScript. Next.js renders the pages, handles form submissions through Server Actions, and serves the authentication and image routes. |
| Interface and scaling | Material Tailwind React and Tailwind CSS 4 for the interface. Each open recipe has a Redux Toolkit store that coordinates the scaling controls, quantities, warnings, and undo history. |
| Database and accounts | Prisma 7 with PostgreSQL, hosted on Neon for deployments. Better Auth stores accounts and sessions in PostgreSQL. The server checks the cook’s identity and recipe visibility before serving private content. |
| Images | Sharp validates uploads. Vercel Blob stores private images in hosted environments. The local demo stores images on disk. |

For ECE1724, the recipe editor demonstrates relational create, read, update, and delete operations. Cover uploads link private cloud files to recipe records. The demo shows four advanced features. [Architecture](docs/architecture.md) · [Course requirement mapping](docs/requirements.md#course-alignment-and-evidence)

### Advanced features

- **Authentication and authorization (Better Auth).** Cooks can register and sign in with an email address and password. When Google sign-in is configured, users can also sign in with their Google account. The server checks the session before allowing edits. Publishing a recipe gives readers access to its cover photo, and making it private restricts both the recipe and its cover to the owner.
- **Image processing (Sharp).** Before storing a cover photo, the server checks its byte signature, reads its dimensions and format, and decodes its pixels. This catches a damaged JPEG even when its header is readable. Uploads are limited to 3 MiB and 16 million pixels. [Image validation](lib/storage/image.ts)
- **Shared scaling state (Redux Toolkit).** Changing the flour available from 400 g to 200 g in the four-serving example updates the serving estimate to two and halves every measured ingredient. The controls, preview, and warnings all read from the same state. **Undo** restores the previous settings, and **Reset** returns to the original quantities.
- **Third-party API integration (Chrome Translator API).** When a cook switches to French, the app can ask desktop Chrome to translate the author's recipe directions on the device. Chrome downloads the language pack if needed. **Show original** restores the directions exactly as written. [Translation implementation](lib/i18n/on-device.ts)

The scaling workspace derives each preview from the saved ingredient amounts, keeping the calculation independent of earlier rounding. An ingredient such as “salt to taste” keeps its note. [Scaling design](docs/recipe-scaling.md)

## Development guide

### 1. Download the code

Install **Node.js 24.x** with npm and **PostgreSQL 18** with the server tools. Check that `node --version`, `initdb --version`, and `pg_ctl --version` work in your terminal. You need an internet connection to install dependencies the first time. [Node.js downloads](https://nodejs.org/en/download) · [PostgreSQL downloads](https://www.postgresql.org/download/)

Clone the final report and source from the main branch, then enter the project folder.

```sh
git clone --branch main https://github.com/rachelrzhu/ece1724project.git
cd ece1724project
```

You can also choose **Code → Download ZIP** on the main branch, extract it, and open a terminal in the folder containing `package.json`. [Main branch on GitHub](https://github.com/rachelrzhu/ece1724project/tree/main)

### 2. Start the local demo

From a fresh checkout, run the following as your regular user. The setup script creates its own `.env.local`.

```sh
npm ci
npm run poc:setup
npm run poc:dev
```

`npm ci` installs the locked dependencies and generates the Prisma client. The setup command creates an authentication secret, starts PostgreSQL on port `55432`, applies the migrations, and seeds recipes, covers, and demo accounts. The app uses port `3100`. Both ports must be free. This setup works without cloud credentials.

### 3. Try a recipe

Open the app at **http://127.0.0.1:3100**. Choose **Find recipes** and open a recipe to try both scaling modes. To try publishing and bookmarks, choose **Sign in**. Use either local demo account, `rachel@savor.local` or `grace@savor.local`, with the password `SavorKitchen2026!`.

| Workflow | What to do | Expected result |
| --- | --- | --- |
| Sign-in and publishing | In separate browser profiles, sign in as `rachel@savor.local` and `grace@savor.local`. Both local demo accounts use `SavorKitchen2026!`. As Rachel, create a private four-serving recipe with 400 g of flour and a cover. Give Grace the detail URL, then publish the recipe and reload it as Grace. | Grace can open the recipe and see its cover after publication. While it is private, only Rachel can open it. |
| Scaling | Set the target to two servings. Reset, switch to ingredient mode, and enter 200 g of flour. | Both adjustments show 200 g of flour for two servings. Reset restores four servings and 400 g. |
| Bookmarks and access | Bookmark Rachel’s public recipe as Grace and open **Saved**. As Rachel, make the recipe private again. Refresh Grace’s saved list and reopen the original URL. | Grace can find the bookmark while the recipe is public and loses access after Rachel makes it private. |

To stop, press **Ctrl+C** in the app terminal, then run `npm run poc:stop-db`. Recipes and images persist in `.local-poc/`. To resume, run `npm run poc:setup` followed by `npm run poc:dev`.

### Use hosted services locally (optional)

In a separate fresh checkout, run `npm run setup -- --install-only` to install dependencies and create `.env.local`. Set `DATABASE_URL` to a development PostgreSQL database and `DIRECT_URL` to its direct connection for migrations. For hosted image uploads, set `BLOB_READ_WRITE_TOKEN` to the token for a private development Blob store. Setup generates `BETTER_AUTH_SECRET` and sets `BETTER_AUTH_URL` to `http://localhost:3000`. Optional Google sign-in also needs `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, and a registered callback. [Environment template](.env.example) · [Google sign-in configuration](docs/deployment.md#google-sign-in)

For an empty development database, run `npm run db:migrate`, then `npm run dev` and open [localhost:3000](http://localhost:3000). For a populated database, follow the baselining instructions first. If setup reports a Next.js lock, stop the server or build using that checkout. After a crash, confirm the process has stopped before clearing its generated `.next` directory. [Database setup](prisma/README.md) · [Deployment guide](docs/deployment.md)

Run `npm run env:check` to validate settings and `npm run storage:probe` to check access to the database and private Blob store. Upload a cover in the recipe editor, save the recipe and reopen it to verify the image. To check the live storage round trip independently, run `npm run storage:check` with a development database role that can create schemas. The check writes and reads a sample image, tests database rollback, removes its test data, and records its [results](docs/storage-test-results.json).

<a id="everyday-use"></a>

### Run the checks

- `npm run check` validates the Prisma schema, runs ESLint and TypeScript, and executes the Vitest suite, including migration tests.
- With the seeded local app running, run `npm run poc:verify` in a second terminal to check sign-in, recipe access, and cover visibility over HTTP.
- Run `npm run test:product -- --chrome` for the two-account browser test against the running local demo in Google Chrome. For Playwright’s Chromium, run `npx playwright install chromium` once and use `npm run test:product`.

<a id="simple-local-backend-tester"></a>

The separate development-only backend tester supports manual recipe and image requests. The Postman guide covers setup, sample requests, and cleanup. [Run the backend tester](postman/README.md#start-the-tester)

<a id="team-and-contributions"></a>

## Team information

| Team member | Student number | Preferred email |
| --- | --- | --- |
| Rachel Zhu | 1006661676 | rachelzrq.zhu@mail.utoronto.ca |
| Grace Cheng | 1006721772 | grace.cheng@mail.utoronto.ca |

## Individual Contributions

- **Rachel Zhu** proposed the project and led backend development. She implemented recipe persistence and private image storage, added two-account checks for access permissions, and built the service that creates independent private copies of published recipes. [Recipe and storage services](https://github.com/rachelrzhu/ece1724project/commit/5b5996573cbc586e42793dc9b778f8f74c812a04) · [Two-account verification](https://github.com/rachelrzhu/ece1724project/commit/7d66df0e86b4bcbabb7cd3b898e841d24213f837) · [Private recipe copies](https://github.com/rachelrzhu/ece1724project/commit/c92cbf5df8342f27aba4e379aa7b1c0e22ab0502)
- **Grace Cheng** led frontend development. She built the recipe discovery and navigation interface, connected the recipe detail page to the Redux ingredient-scaling workspace, and redesigned the app’s visual identity as From My Kitchen. [Discovery and navigation](https://github.com/rachelrzhu/ece1724project/commit/0b5b83debc2afb5b9d99a7a158335949ebd8f42c) · [Scaling interface](https://github.com/rachelrzhu/ece1724project/commit/06367d2f8efd4cb4dc113e72767ee5fd945a6db6) · [Visual redesign](https://github.com/rachelrzhu/ece1724project/commit/1e047f15092f20131e780213adca827fc79e7550)

## AI assistance, verification, and lessons learned

Our team designed the website and its architecture. We used AI primarily to turn those decisions into draft code and to help write documentation. During an AI-assisted review, we found a gap in the proposed rule for recipe photos. Restricting each cover to its uploader would prevent other cooks from seeing the photo on a published recipe. We changed the rule so anyone can see a public recipe’s cover and only the author can see a private recipe’s cover. Testing this rule requires a second account because the author can see the cover in both cases. Our browser test checks whether a reader can open the cover after publication and loses access when the author makes the recipe private again. A separate integration run passed all 17 database and storage checks, including two-user permissions and a private image upload and read. [Browser test](scripts/check-product.mjs) · [Integration results](docs/crud-review.md) · [AI interaction examples](ai-session.md)

Reviewing the reaction controls also helped us distinguish a count refreshed on request from one delivered to an idle browser. [Project proposal](docs/proposal.md#42-exploration-and-evaluation) · [Storage results](docs/storage-test-results.json)

## Video Demo

[Watch the narrated From My Kitchen demo on YouTube (4:43)](https://youtu.be/k_W6BPULm-U)

## License

The project code is licensed under the [MIT License](LICENSE). For third-party recipes and photographs, see the [source and attribution notes](public/images/SOURCES.md).
