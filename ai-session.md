# AI interaction record

Our team developed the application architecture and website design and used AI primarily to draft implementation code. The two interactions below document review and reporting decisions.

## Reviewing recipe cover permissions

### Prompt

The team asked AI to review its storage and access-control design against the course requirements. This is a summary from the [project proposal](docs/proposal.md#42-exploration-and-evaluation). The original prompt wording is unavailable here.

### AI response

The review considered an owner-only download rule within the team’s storage design. The proposal records the issue identified during review: a reader could open a public recipe but would be unable to see its photograph.

### What the team did with it

- Made cover reads follow the visibility of the associated recipe while retaining owner-only editing.
- Included a second reader in the browser check. Testing only as the owner would miss the error because the owner can view the cover in both visibility states. [Browser assertions](scripts/check-product.mjs)

## Checking a real-time claim in the final report

### Prompt

> I believe I have the real time one, like one person like a recipe, the other user will see it immeditaely on the other side

### AI response

The assistant traced reactions in the local `origin/main` snapshot at commit `843a066`. The server action saved the vote and revalidated the page data. The reaction component displayed counts supplied by the server. The review found no listener or polling mechanism that would deliver a new count to an idle second browser.

### What the team did with it

- Documented shared likes and dislikes in the report and identified automatic updates across open browsers as unverified.
- Used source inspection to check the claim. A timing claim about the deployed app would still require observing two independent browser sessions on the same recipe.
