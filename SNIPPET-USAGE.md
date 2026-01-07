# Custom Obsidian Snippet Usage Guide

This repository includes a custom CSS snippet for Obsidian that provides enhanced bullet points and highlighting styles.

## Installation

1. Copy the `.obsidian/snippets` folder to your Obsidian vault
2. In Obsidian, go to **Settings → Appearance → CSS snippets**
3. Click the **Reload** button (refresh icon)
4. Enable the **custom-bullets-and-highlights** snippet by toggling it on

## Features

### Custom Bullet Points

The snippet provides several bullet point styles:

- **Default Circle** (`○`) - Automatically applied to all unordered lists
- **Filled Circle** (`●`) - Add `{.filled-bullet}` after list item
- **Square** (`▢`) - Add `{.square-bullet}` after list item
- **Diamond** (`◇`) - Add `{.diamond-bullet}` after list item
- **Arrow** (`→`) - Add `{.arrow-bullet}` after list item
- **Bell/Alert** (`🔔`) - Add `{.alert-bullet}` after list item (or just use the emoji directly)
- **Checkmark** (`✓`) - Add `{.check-bullet}` after list item

### Highlighting

Use the standard Obsidian highlighting syntax to highlight key terms:

```markdown
==highlighted text==
```

The snippet will style highlighted text with:
- Subtle background color
- Border bottom underline
- Increased contrast for better readability

### Connecting Lines

Nested list items automatically get connecting lines that show the hierarchical structure, similar to a tree view or mindmap.

## Example Usage

See `jurisdiction-example.md` for a complete example that replicates the legal jurisdiction notes styling.

### Basic Example

```markdown
- Main Topic
	- Subtopic with ==highlighted term==
	- Another subtopic
		- 🔔 Important note
		- Nested detail
```

### Using Custom Bullets

```markdown
- Normal bullet point
- Another point with {.filled-bullet}
- Important item with {.alert-bullet}
- Completed task with {.check-bullet}
```

## Customization

You can edit the CSS file to customize:
- Bullet colors and sizes
- Highlighting colors
- Connecting line styles
- Spacing and indentation

The file is located at: `.obsidian/snippets/custom-bullets-and-highlights.css`

## Dark Theme

The snippet is optimized for dark themes but will also work with light themes. Colors automatically adjust based on your theme.

## Tips

1. Use highlighting sparingly for maximum impact on key terms
2. Use the bell icon (🔔) or alert bullet for important notes
3. Nested lists will automatically show connecting lines
4. The snippet works in both Reading Mode and Live Preview mode

## Troubleshooting

If the snippet doesn't work:
1. Make sure it's enabled in Settings → Appearance → CSS snippets
2. Try reloading Obsidian (Ctrl/Cmd + R)
3. Check that the file is in the correct location: `.obsidian/snippets/`
4. Ensure the file extension is `.css`
