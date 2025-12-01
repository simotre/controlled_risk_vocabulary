## Document Extraction Prompt

**Task:** Extract all document names from the provided HTML source code and present them in a table format.

**Instructions:**
1. Look for document names under two sections:
   - **"Legal act"** - Extract all document titles/names listed under this section
   - **"COM Delegated or Implementing Acts/RTS/ITS/GLs/Recommendations"** - Extract all document titles/names listed under this section

2. Output the results as a table with the following columns:

| Section | Document Name |
|---------|---------------|
| [Section name] | [Document title] |

3. If a section is empty or not found, note "No documents found" for that section.

---

**Page Source Code:**

[HTML SOURCE CODE]