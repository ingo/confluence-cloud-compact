# Confluence Cloud – compact

A [Stylus](https://add0n.com/stylus.html) userstyle that makes Confluence Cloud denser and quieter, closer to the old Data Center look, and tightens the Jira Cloud issue details pane.

**[Install](https://raw.githubusercontent.com/ingo/confluence-cloud-compact/main/confluence-cloud-compact.user.css)** (needs the Stylus extension; click Install on the page that opens). Stylus checks this URL for updates.

## What it does

- Hides promo clutter: upgrade nudges, the connect-apps pill, "Listen", "Add a reaction".
- Fewer icons: no emoji before titles or in the page tree, no page-type icons, no smart-link icons.
- Compact page tree: 27px rows (down from 32px), 13px text, even indents.
- One header row: a Forge app banner (for example "Subspace navigation") and the Updated / Edit / Share bar share a line, and the 72px gap above the title is gone.
- Tighter body text and table cells, and animations turned off.

**Jira (issue view):** the details pane puts each field's label and value on one line instead of stacking them, which cuts its height by about a third. Matches `/browse/`, `/jira/` and `/issues/`.

It leaves the Rovo buttons alone. To hide them, add `[data-testid="app-navigation-ai-mate"], [data-testid="platform-ai-button"] { display: none !important; }`.

## Notes

- Matches `https://*.atlassian.net/wiki/*`.
- Selectors use `data-testid` attributes, which change less often than Atlassian's hashed class names, but expect to retune them now and then.
- The header rules assume the page-actions bar is 480px wide. If Share is clipped in a narrow window, raise `480px` in both places.
- The smart-link rule is untested.

MIT licensed.
