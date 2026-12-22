---
name: markdown-to-google-docs
description: Create or sync an editable Google Doc from Markdown while preserving structure, links, tables, Mermaid diagrams, and existing comments. Use when publishing Markdown to Google Docs or updating an existing document from a local source.
---

# Markdown to Google Docs

Create or update an editable Google Doc that preserves the meaning and reading order of the Markdown. Use the user's chosen Google account, destination and sharing settings. Prefer an existing Google Workspace connector for import, document edits and verification. For an existing document, follow the sync workflow below and update it in place.

## Prepare the document

- Inspect the source for headings, lists, links, tables, images and Mermaid diagrams. Keep the complete content, language, decisions, caveats and order unless the user requests edits.
- Use a readable, familiar font. Honor a stated preference, such as Helvetica, when available. Preserve heading hierarchy, emphasis and links. Avoid relying on an intermediate converter's default font without checking it.
- Resolve relative links against the source document's location. For repository files, use durable links to the appropriate repository and revision that the intended readers can access. Keep internal section links working where supported.
- Render Mermaid locally to images and place each at its original location. Preserve the original Mermaid source in the source Markdown, and explain that the images in Docs do not automatically update. Avoid sending private diagrams to a public rendering service.
- Prefer a conversion route that retains native, editable document elements, such as a formatted DOCX import, and avoid leaving raw Markdown or Mermaid code in the finished document unless requested.

## Sync an existing document

- Identify the existing Google Doc and the local Markdown. Read the current document and its open and resolved comments, including threads and available anchor text. Capture its revision and, when available, compare both versions against their last common baseline. Record enough context to recognize each thread after edits.
- Identify local changes, document-only edits and linked Sheets. Preserve document-only changes and existing links unless the user directs otherwise. When both sides changed the same passage and the intended result is unclear, surface the conflict rather than silently overwriting either version. Sync independent changes while that decision is pending.
- Update the same document with the smallest practical targeted edits. Preserve formatting, sharing, comment threads and their anchors. Avoid replacing the full document or deleting and recreating sections as a shortcut. Apply changes using revision guards where available and reread if the document changes concurrently.
- Comments can be detached or lost when their anchored text or object is replaced, including Mermaid images and table content. Check affected comments before changing those elements. Prefer edits that leave the anchored content intact. If an edit cannot preserve an affected thread or its context, leave that change pending and ask how to handle the conflict. Do not resolve, delete, recreate or reassign comments without explicit authorization.
- For changed Mermaid diagrams, update the corresponding image only after assessing comments attached to it. Preserve unchanged images. Treat linked Sheets as separate collaborative documents and preserve their existing contents and permissions. Do not overwrite or create a new Sheet without checking the requested sync scope and any changes made there.
- After editing, reread the document and its comments. Compare thread identities, status, anchor text and context with the pre-sync record where the tools expose them. Report any missing, detached or unverifiable anchors, conflicts and unfinished changes. A successful text update alone does not establish that comments were preserved.

## Tables and Sheets

Preserve tables in the document by default. Look for tables that are especially wide, dense, hard to scan, or likely to need collaborative editing. Tell the user when a Google Sheet linked from the document could improve readability and maintainability. Do not move a table solely because it is large. If the user asks to move one, create the Sheet, then replace that table with a descriptive link in the relevant section.

When moving a table, keep its values, order, labels, status indicators, meaning and nearby context. Apply text wrapping, readable column widths and useful frozen headers or columns. Keep any color legend and decision criteria clear. Check that the sheet is accessible to intended readers, and explain that its sharing permissions are separate from the document's. A linked Sheet and its original Markdown do not synchronize automatically.

## Verify and deliver

Read back the Google Doc and compare it with the source. Check section order, links, table content and the presence of rendered diagrams. Check the visual layout when a suitable preview is available. If a table was moved, inspect the Sheet and verify the document link. Report any visual checks or formatting that could not be verified, and give the document link and any linked Sheet.
