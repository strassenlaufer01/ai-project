# Secret Santa

A browser-based Secret Santa organiser, currently in **local prototype** stage.

## What's in the prototype

- Add and remove participants.
- Add mutual "must not draw each other" restrictions.
- Generate a draw with no self-assignments.
- Add wishlist items with descriptions and links.
- Preview a participant's assigned person and that person's wishlist.
- Edit your own wishlist in the participant preview.
- Original Tic Tac Toe demo is preserved at [tictactoe.html](./tictactoe.html).

## Important: prototype limitations

The current version stores everything in the browser's `localStorage`. This is useful for trying the interface, but it does **not** synchronise data between devices or users. The participant preview is not authenticated, and the admin view is not protected. Do not enter real private participant information or share this prototype as a live Secret Santa event yet.

## Next implementation step: Supabase

The multi-user version needs a Supabase project and a secure backend before real invitations can be issued. Planned implementation:

1. Store events, participants, restrictions, assignments and wishlists in Supabase.
2. Issue high-entropy participant invitation tokens and a separate admin token; store only token hashes.
3. Enforce access on the server/database, so a participant can read only their own assignment and the wishlist of the person they drew.
4. Keep admin-only access to the full draw and all wishlists.
5. Add event settings, a draw deadline and a shareable invitation flow.

GitHub Pages hosts the static frontend; it does not provide the database or access control.

## Pokémon Champions Lab

An early browser prototype is available at [pokemon-champions.html](./pokemon-champions.html). It currently includes a six-slot team builder, Champions Stat Point allocation, a basic level-50 damage calculator, and a Speed comparison. The first species list is intentionally limited to example Pokémon; full roster/forms, Champions-specific move pools, and verified item/ability interactions remain to be implemented. Data is saved locally in the browser.
