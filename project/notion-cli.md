# Notion Zsh Integration

This module provides a seamless way to sync local Markdown notes to a master Notion database with relational categorization.

## 📂 Directory Structure

- \`notion.zsh\`: The primary entry point containing Zsh functions and API logic.
- \`notion_parser.py\`: Python helper that translates Markdown (Rich Text, Headers, Callouts, Checklists) into Notion Blocks.
- \`secrets.zsh\`: (**GIT IGNORED**) Stores sensitive API tokens and Database IDs.

## 🚀 Functions

### \`notion-upload <file>\`
The primary command for syncing a local Markdown file to Notion.
- **Title**: Uses the filename (e.g., \`ideas.md\` -> "ideas").
- **Notebook Mapping**: Automatically detects the notebook based on the file's parent directory within \`~/notes/\`.
- **Rich Text**: Supports **Bold**, *Italics*, Headers (H1-H3), Bulleted Lists, Checklists, Callouts, and Table of Contents (\`[TOC]\`).
- **Sync Behavior**: 
    - **New Pages**: Creates a new page if it doesn't exist.
    - **Existing Pages**: Overwrites the content of an existing page by deleting old blocks and appending the new ones from the local file.

### \`notion-download <file>\`
The reverse command for syncing a note from Notion back to your terminal.
- **Search**: Finds the Notion page matching the local filename's title.
- **Overwrite**: Downloads the latest content from Notion and overwrites the local file completely.
- **Content Conversion**: Translates Notion blocks (Headers, Lists, To-Dos, Callouts, TOC) back into standard Markdown.
- **Formatting**: Automatically adds blank lines between different block types for readability while keeping list items grouped.

### \`notion-note <notebook> <text>\`
A quick-entry command for short snippets.
- Sends a simple text-only note to the specified notebook without requiring a local file.

## 📝 Supported Markdown

The \`notion_parser.py\` handles the following translations between Markdown and Notion blocks.

### Block Elements

| Markdown Syntax | Notion Block Type | Structure / Metadata |
| :--- | :--- | :--- |
| \`[TOC]\` | \`table_of_contents\` | \`{ "table_of_contents": {} }\` |
| \`# Heading 1\` | \`heading_1\` | Uses \`rich_text\` for the title. |
| \`## Heading 2\` | \`heading_2\` | Uses \`rich_text\` for the title. |
| \`### Heading 3\` | \`heading_3\` | Uses \`rich_text\` for the title. |
| \`- [ ] Task\` | \`to_do\` | \`checked: false\` |
| \`- [x] Task\` | \`to_do\` | \`checked: true\` |
| \`- Item\` or \`* Item\` | \`bulleted_list_item\` | Standard bullet list. |
| \`> [!INFO] Content\` | \`callout\` | Icon: ℹ️ |
| \`> [!WARNING] Content\` | \`callout\` | Icon: ⚠️ |
| \`> [!ERROR] Content\` | \`callout\` | Icon: 🚨 (also matches \`[!DANGER]\`) |
| \`> [!SUCCESS] Content\` | \`callout\` | Icon: ✅ |
| \`> Content\` | \`callout\` | Default Icon: 💡 |
| \`Any other text\` | \`paragraph\` | Default fallback for lines. |

### In-line Styles

| Markdown Syntax | Notion Annotation | JSON Structure |
| :--- | :--- | :--- |
| \`***text***\` or \`___text___\` | **Bold + Italic** | \`{ "bold": true, "italic": true }\` |
| \`**text**\` or \`__text__\` | **Bold** | \`{ "bold": true }\` |
| \`*text*\` or \`_text_\` | *Italic* | \`{ "italic": true }\` |

## ⚙️ Setup & Environment Variables

The following variables must be defined in \`notion/secrets.zsh\`:

| Variable | Description |
|----------|-------------|
| \`NOTION_TOKEN\` | Your Notion Internal Integration Token. |
| \`NOTION_NOTES_DB_ID\` | The ID of your master "Notes" Database. |

### Relational Mapping
The script uses a helper function \`_get_notion_id\` inside \`notion.zsh\` to map folder names (e.g., \`scratch\`, \`blogs\`) to their respective **Page IDs** in your Notion Notebooks database.

## 🛠 Execution Flow

1. **Invocation**: You run \`notion-upload path/to/note.md\`.
2. **Path Resolution**: Zsh resolves the absolute path and identifies the "Notebook" name from the folder structure.
3. **Parsing**: The Zsh function calls \`notion_parser.py\`.
4. **Translation**: Python parses the Markdown line-by-line:
   - Identifies block types (Paragraph, Header, To-Do, etc.).
   - Breaks down lines into "Rich Text" objects for styling (Bold/Italics).
   - Returns a JSON array of Notion blocks.
5. **API Request**: Zsh uses \`curl\` to send a POST request to the Notion API, creating a new page in the master database with a relation link to the correct notebook.

---

**Note**: Ensure \`notion/secrets.zsh\` is added to your \`.gitignore\` to prevent leaking credentials!
