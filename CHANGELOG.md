# Changelog

## 1.1.2

- **Jira left sidebar:** removed the 1.1.1 padding rule. It matched several nested wrappers, stripped padding from all of them and pushed the root icons off the left edge. The sidebar is back to Jira's own layout, where root icons line up with the top-left sidebar toggle.

## 1.1.1

- Jira left sidebar: tried removing the nav's left padding (superseded by 1.1.2).

## 1.1.0

- **Jira issue details pane:** each field's label and value now sit on one line instead of stacked, with the 12px gap between fields removed. Fields average 38px high (59px before), and single-line ones are 32px. Long labels wrap between words, and long values such as user names truncate sooner because the value column is narrower.
- The hover-only "pin field" icon in Jira field labels is hidden, since it used up label width.
- Animations are off in Jira too.
- Applies to `/browse/`, `/jira/` and `/issues/` on `*.atlassian.net`. The Confluence rules are unchanged.

## 1.0.1

- **Tree alignment:** the page tree moves 14px left so root chevrons line up with the "Content" section icon above it. Child indents are unchanged.
- **Header line:** the rule under the page actions (Updated / Edit / Share) now shows, so the line runs across the full header. It was hidden behind the bar's white background.

## 1.0.0

First publish.

### Clutter removed
- Upgrade nudges, the connect-apps pill, "Listen" and "Add a reaction" are hidden.
- The Rovo buttons are left visible.

### Fewer icons
- No emoji before page titles, in the page tree or in label lists.
- No page-type icons in the tree; the empty 24px icon box is hidden too, which fixes uneven indents.
- Smart-link icons are hidden (untested).

### Page tree
- Rows are 27px high (was 32px).
- Text is 13px (was 14px).

### Header
- A Forge app banner (for example "Subspace navigation") and the Updated / Edit / Share bar share one row instead of stacking.
- The empty breadcrumbs container is hidden.
- The gap above the title is 22px (was 72px), with 56px of clearance for the fixed bar.

### Page body
- Body text is 13px with tighter paragraph and table spacing.
- The title is 24px.
- Animations and transitions are off.
