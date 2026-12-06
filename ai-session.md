# AI interaction record

## Who could see a recipe cover after publication?

### Prompt

> test the database by trying to add, modify and delete. also setup blob and test sample image upload.

### AI response (summary)

Codex tested the recipe writes in a temporary PostgreSQL schema. It left a step's instructions empty on purpose and checked that the failed save rolled back the recipe and its ingredients. For the photo, it uploaded a PNG to our private Blob store, read it back byte for byte, and tried opening it as a second test user. The storage service correctly denied that last read. We still needed to know what would happen when the author published a recipe with the photo attached.

### What we did with it

- We kept the Blob private and had the image route check who could read the recipe it belonged to. An uploader-only rule would have passed the first test and hidden every published cover from its readers. [Design decision](docs/proposal.md#42-exploration-and-evaluation) · [Recorded storage checks](docs/storage-test-results.json)
- On preprod, we signed in as two cooks and requested the same cover URL as the reader three times. It returned 404 while the recipe was private, 200 with the original PNG after publication, and 404 again after the author made it private. The author could see the photo throughout. That last change in visibility is the one we would have missed by testing only with the author's account. [Two-account browser check](scripts/check-product.mjs)

## Why Google sign-in failed on the way back

In an earlier preprod test, we'd completed Google sign-in, refreshed the page, and signed out. The failure came back after a change to user profiles.

### Prompt

> when user signup, the default userid should be their name. if not available, add random number. also, google oauth doesnt work again

### AI response (summary)

Google's account picker opened and redirected back to our app. The production callback log showed where sign-in actually failed. Better Auth tried to read the user profile, and Prisma reported `P2022` for a missing column. The deployed code expected `username_change_available_at`, the field we had added for the username cooldown. The database still needed that migration. Opening the Google screen had only tested the first half of sign-in.

### What we did with it

- We applied the missing migration and checked that a session still worked after refresh. For the naming change, we kept the user's UUID for recipe ownership and generated a separate public handle from the display name. We tested 48 simultaneous signups with the same name. One got the plain handle and the other 47 got distinct numbered handles. [Migration](prisma/migrations/20261124000000_username_cooldown/migration.sql) · [Signup and callback verification](https://github.com/rachelrzhu/ece1724project/pull/69)
- We followed up by changing how we release database changes. CI now applies the committed migrations to fresh PostgreSQL and compares the result with the Prisma schema. Vercel also applies pending migrations to the database for the release branch before serving the new build. A clean CI database alone could never tell us whether production had received the migration. [CI check](.github/workflows/ci.yml) · [Release change](https://github.com/rachelrzhu/ece1724project/commit/1d6e06c1a4b678890f822a705f195c0d8d3dc273)

## Switching units without changing the batch

### Prompt

> i also want a feature that user can easily translate unit like tsp tablespoon to ml g etc。 add a unit change toggle that can switch between imperial ， and unit like oz or lb

### AI response (summary)

Our request grouped millilitres and grams together. Codex pointed out that a teaspoon tells us a volume. To give its weight in grams, we'd also need the density of that ingredient. It used the unit definitions we already had and converted the scaled amount for display. On our pancake recipe, 2 tsp showed as 10 mL and 400 g showed as 14.1 oz.

### What we did with it

- We kept the exact amount behind the rounded controls. In our four-serving test recipe, 177.8 g of the original 400 g of flour gives 1.778 servings. Switching the control to kilograms shows 0.2 kg. Using that displayed number for the next calculation would quietly turn the batch into two servings. Our test switches units and then modes and checks that the batch still serves 1.778. [Scaling regression test](tests/scaling-workspace.test.ts)
- A browser check caught something the arithmetic tests couldn't. We changed units on a second recipe and pressed Back. The first recipe brought back its old unit choice. We moved the display preference into the shared layout and kept each recipe's batch settings in its own Redux store. We checked both scaling modes on mobile in English, French, and Chinese. [Shared display preference](app/_components/display-unit-provider.tsx) · [Recipe scaling workspace](app/recipes/_components/scaling-workspace.tsx)
