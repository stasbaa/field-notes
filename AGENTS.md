# Field Notes project workflow

Use this GitHub repository, `stasbaa/field-notes`, as the source of truth for WebPage1 and Paper Orbit. Read current files from GitHub before editing, preserve existing remote changes, and make requested web project updates directly in GitHub. Do not treat a local checkout as canonical unless the user asks to switch back.

Maintain the Learning timeline in `index.html` as one entry per date. Put the day's creation or creations first, then one always-visible general paragraph headed “What I learned today.” Put specific progress notes inside the collapsed “See detailed progress notes” disclosure as visibly numbered notes. When meaningful progress happens, add a numbered note and revise the general paragraph to synthesize the full day's work and learning. Do not create a second daily entry for the same date, and do not invent progress.

When adding a creation, place it in the matching expandable catalog category in the top navigation: Games, Creations, Art, or Music. Link catalog items to an on-page section or local file. Embed local web projects when practical; otherwise, link to them. Replace a category's empty-state text when its first item is added.

Paper Orbit lives in `meteor-game.html` and is featured on `index.html`. Preserve its game controls and existing layout unless the user asks for changes.

Keep the introduction on one line at desktop widths while allowing it to wrap on small screens. Keep the Explore label and arrow vertically aligned. Size the embedded game frame to the game's content so there is no large blank area above or below the game.

Keep the date within the main content frame. At desktop widths, keep the intro sentence on one line when it fits, then allow it to wrap on narrower screens. Vertically center the Explore arrow beside its label. Avoid a continuous timeline rail running alongside the long creation and details content.
