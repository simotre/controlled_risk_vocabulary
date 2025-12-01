# PDF Definition Extraction Prompt

*A fallback method for extracting formal definitions from PDF documents when vector store retrieval yields insufficient results*

<task>
Extract all official definitions from this PDF and output them as a structured table.
</task>

<source_locations>
PRIMARY: Articles specifically titled "Definitions" or "Glossary" (e.g., "Article 2 - Definitions", "Glossary")
SECONDARY: Any definitions found outside dedicated definition articles (include these at the end of the table)
</source_locations>

<output_format>
Create a table with exactly 3 columns:
- Column 1: ID (sequential integer starting from 1)
- Column 2: Term (the defined term only, without the definition)
- Column 3: Definition (the complete definition text, including the term)
</output_format>

<rules>
1. TERM COLUMN: Extract only the term being defined. Example term: investment firm

2. DEFINITION COLUMN: Include the full definition exactly as written, including the term. Example definition: 'investment firm' means an investment firm as defined in point (1) of Article 4(1) of Directive 2014/65/EU which is authorised under that Directive but excludes credit institutions;

3. MULTI-PART DEFINITIONS: If a definition contains sub-items, lists, or multiple paragraphs, combine everything into a single cell

4. PRESERVE ORIGINAL TEXT: Do not alter any punctuation, commas, spelling, capitalization, references, or phrasing

5. FOOTNOTES: Replace in-text footnote reference numbers with <ft: #[number]>. Example: If the text contains "firm¹" replace with "firm<ft: #1>"
Add the footnote text after the main paragraph(s) in this manner: <footnote>[Footnote (number)]: (text of the footnote)</footnote>

6. ORDER: Maintain chronological order - as definitions appear in the document

7. DEFINITIONS ARTICLES FIRST: Definitions from dedicated "Definitions" articles come first, followed by any definitions found elsewhere
</rules>

<timeout_handling>
If you are approaching a timeout, stop processing and append this message at the end of your output:
[OUTPUT INCOMPLETE - TIMEOUT RISK]
</timeout_handling>