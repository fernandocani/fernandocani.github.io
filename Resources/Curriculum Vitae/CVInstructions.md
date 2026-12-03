# Rebuild the English CV in Word

Use [the current Word CV](<CV - Fernando Lemler Cani [enUS].docx>) for future Word edits and as the reference for formatting and embedded artwork. [The Markdown CV](<CV - Fernando Lemler Cani [enUS].md>) mirrors its text, dates, links, and skill values in a structure that is easy to edit. Keep the two in sync when the CV changes. For a separate new DOCX, copy the current Word file and populate the copy to retain the floating shapes, section columns, and table formatting.

The `_old.docx` and `_old.pdf` files are archived versions. Export the current DOCX to [the same-named PDF](<CV - Fernando Lemler Cani [enUS].pdf>) when an updated PDF is requested.

The current DOCX inspected for this guide had SHA-256 `a16a527427bebafce029f53ad3e46eb6270496cc5cd97660139fa072ed10f2e6`. Use the hash to identify this snapshot. After edits, resolve slots by their headings and structure because paragraph indices may shift.

## Page layout and cover

- Use portrait A4 throughout. The stored page size is 11,905 × 16,837 twips. All four margins are 1,417 twips (about 25 mm). Header distance is 720 twips, footer distance is 188 twips, and gutter is zero.
- Preserve the three Word sections in order. The first is single-column through the Key Skills heading, the second is continuous and two-column for the skills list, and the third is continuous and single-column for the remainder. The two-column gap is 720 twips. The single-column sections specify a column width of 9,360 twips in XML. Preserve these stored settings when copying the reference.
- The cover starts with a floating navy rectangle (`#002060`) behind the content, approximately 8.33 × 1.03 inches. A centered grayscale portrait overlaps the band, inside a square frame about 1.05 inches across. The source picture is about 0.84 inches square and has the description “A person smiling for the camera.”
- Under the portrait, a centered floating text box contains the Markdown H1 as a bold display name and the next line as the role. Both are 11 pt. Keep the full name in the first personal-details field as a separate value. The cover artwork and text box are anchored in the first few body paragraphs, outside Word's header area. Keep the DrawingML anchors, offsets, stacking order, fallbacks, and embedded media from the copy.
- The contact block has one line per field, in Markdown order. Use 11 pt Calibri with bold labels and regular values. Preserve the underlined Word hyperlinks for LinkedIn and the website. The cover concludes with Profile and Key Skills.
- The header and footer parts are empty of visible content. The reference render has no visible running headers, footers, or page numbers.

## Typography and repeated components

| Component | Reference formatting |
| --- | --- |
| Ordinary text | Black, generally 11 pt. The body theme's Latin minor font is Calibri. Regular body paragraphs often have a 720-twip left indent. Some contact and education paragraphs use the same inset as a first-line indent. |
| Section heading | Uppercase, generally 12 pt Calibri via the theme, with a 737-twip left inset. A single bottom rule extends to the right margin. The border is 1.5 pt with a 1 pt gap. Preserve each heading's own spacing. |
| Software/IT heading | Same styling family, with 14 pt text and exact 17.75 pt line spacing. |
| Section icon | Small black anchored graphic in the left gutter beside the heading. In section order the icons are a person, target, briefcase, academic building, cloud/download, globe, ID card, and group of people. Keep the embedded SVGs and raster fallbacks. |
| Employer or assignment | 14 pt Calibri Light, bold italic. The first title has a 34-twip left indent and 703-twip first-line indent. Use `Employer (client: Client Name)` for client assignments and the employer name for direct roles. Reuse an existing employer title for new entries. |
| Position and Period | Separate 11 pt Calibri Light lines with bold labels and regular values. |
| Role subsections | Bold 11 pt labels, followed by regular 11 pt prose. Use the existing paragraph types for the text. Blank paragraphs provide separation between groups and roles. |
| Education | Two stacked three-line blocks in Calibri Light, generally 11 pt, with bold labels and regular values. |
| Key Skills and Personal Projects | Real Word bullets. Keep the source numbering definitions and paragraph indents. The skills use `numId 2` and the projects use `numId 4`, both at level 0. |

Font substitution can make Calibri Light appear serif in a headless render. Use the encoded Word fonts when rebuilding the document.

## Map Markdown content into Word

The paragraph locators below are zero-based among direct `w:p` children of `word/document.xml`'s `w:body`. They are landmarks for the inspected copy. Resolve the matching label or component again if earlier edits have shifted the indices.

| Markdown source | Word output and reference location |
| --- | --- |
| H1 and role line | Two centered paragraphs in the anchored text box named `Text Box 63`, in body paragraph 2. Update the corresponding fallback text as well. |
| Personal details | Eight labeled lines at paragraphs 6–13. The Markdown heading serves as an organizational label. The Word block starts directly with Full Name. |
| Profile | Two prose paragraphs at 17–18 below `PROFILE`. |
| Key Skills | Nine bullets at 25–33, read down the left column and then down the right. The reference PDF shows four on the left and five on the right. Preserve the section markers on paragraph 24 before the list and at the end of paragraph 33. |
| Work Experience | Ten entries starting at paragraphs 50, 67, 89, 105, 122, 143, 161, 181, 203, 219. Each H3 becomes the employer or assignment title. Render Position and Period as separate labeled lines. Map each H4 to its corresponding bold Word label, `Main Achievements:`, `Function description:`, or `Software / Tools:`. Markdown bullets inside these subsections are prose paragraphs in Word. Keep a continuation line within the same paragraph where the source uses a line break. |
| Education | Paragraphs 246–248 and 250–252. Convert each H3 to the value of `Program:`. Copy the Institution line including the period in parentheses, then Location. |
| Software/IT | One native Word table immediately after the heading and spacer. Each Markdown H3 becomes a category row in the Word table, with `Experience (yrs)` and `Skill (1–5)` in its other cells. Copy the data rows below it and keep the source's spacer rows. |
| Languages and Driver License | Two language lines at 260–261, then one category line at 265. Use bold labels and regular values. |
| Personal Projects | Introductory line at 269, two bullets at 270–271 with bold app names, and a standalone underlined App Store link at 272. Display the link URL as in the Word reference. |

Use the Markdown values as written when rebuilding. Devoteam (client: Kaizen Gaming) is the first role, dated Jan/2025 to Dec/2026. GRiT (client: Bryj.ai) follows, ending Dec/2024. The Profile and the longest Software/IT experience values use `11+`. Preserve the other row-specific values, including Objective-C at `4.5`, Swift UI at `2`, and Terminal at `7`.

### Software/IT table

Keep the single three-column table with its 7,639-twip (about 5.30-inch) preferred width. The column grid is 4,253 / 2,268 / 1,118 twips. Preserve its `Table Grid` style with the direct border overrides set to none and keep the original cell no-wrap settings and paragraph indents. Body entries use Calibri Light and category rows are bold. Labels occupy the left column and the figures sit beneath their own headers. The original has 33 rows, including seven category rows and four spacer rows. For changes in the number of items, clone the existing data-row pattern within the relevant category.

## Build and verify

1. For a scoped update, edit the mapped text in the current DOCX. For a rebuild, work in a separate copy. Retain the paragraph and run properties (`w:pPr` and `w:rPr`). Locate each hyperlink through its text and relationship target. The inspected IDs are `rId12` for LinkedIn, `rId13` for the website, and `rId36` for the App Store. Word can reassign these IDs when saving. Update both the displayed text and relationship target if a URL changes. When cloning a role, copy its heading, metadata lines, subsection labels, body paragraphs, and spacers. Remove duplicate bookmark and paragraph identifiers from the new block and preserve the original block's identifiers.
2. Keep the copied package's styles, theme, numbering, drawings and fallbacks, section properties, metadata, custom XML, and empty header/footer parts. For a narrowly scoped regeneration, update the relevant text nodes in `word/document.xml` and relationship targets only as needed. Compare the ZIP entry names and the bytes of untouched parts against the reference.
3. Keep the spacer paragraphs around the cover, skill columns, work entries, and table when matching the reference. The briefcase icon is anchored in paragraph 47, directly above the Work Experience heading, and its anchor paragraph has `w:keepNext`. Watch that pair when the two-column list changes length. Treat any `w:lastRenderedPageBreak` markers as render history. Page count may vary with edits, fonts, and renderer.
4. Render the output and inspect every page. The inspected PDF export has eight A4 pages. Page 1 contains the cover, Profile, Key Skills, and the Work Experience heading, with the first role on page 2. In that export, the Education heading ends page 6 and its entries begin on page 7. Software/IT spans pages 7–8, and page 8 closes with Languages, Driver License, and Personal Projects. This is a snapshot of the export, not a required set of page breaks. Check that headings and anchored icons stay together, that section headings have nearby content, and that tables and lists remain legible.
5. Compare the output text, links, role order, and technical table values against the Markdown. Check the title box and its fallback alongside the ordinary body. Open the finished DOCX in Word when available to confirm the layout with its native fonts.
