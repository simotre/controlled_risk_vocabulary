# Regulatory Definition Extraction

The goal of this project is to create a controlled vocabulary for credit risk regulations. A controlled vocabulary is a standardised set of terms used to describe and categorise information, ensuring consistency across documents and systems. It reduces ambiguity by mapping synonyms and related concepts to preferred terms. This makes searching and retrieving information more efficient and precise. Controlled vocabularies also improve data quality by transforming unstructured text into countable, well-defined categories. For regulatory compliance, this enables clearer communication and better alignment between different regulatory documents.

This repository documents the workflow for collecting, processing, and extracting definitions from banking regulations using AI-assisted tools. 

## Workflow

1. **Document Identification** - Give an LLM the EBA Q&A page and identify documents related to credit risk. Use [document_extraction_prompt.md](document_extraction_prompt.md) to extract document names from HTML source code.

2. **Link Extraction** - Use the LLM to identify and extract PDF download URLs for the identified documents.

3. **Automated Download** - Run [urls_to_pdfs.ipynb](urls_to_pdfs.ipynb) to download all PDF documents from the extracted URLs.

4. **Manual Review** - Review downloaded documents to assess the quantity and quality of definitions present in each document.

5. **Vector Store Upload** - Run [pdfs_to_vectorstore.ipynb](pdfs_to_vectorstore.ipynb) to upload chosen documents to an OpenAI vector store.

6. **Initial Extraction** - Run [definitions_from_vector_store.ipynb](definitions_from_vector_store.ipynb) to extract definitions using the vector store's retrieval capabilities.

7. **Supplementary Extraction** - For documents where initial extraction was incomplete, use [pdf_definition_extraction_prompt.md](pdf_definition_extraction_prompt.md) with a multimodal LLM to extract remaining definitions directly from PDFs.

8. **Secondary Review** - Review all extracted definitions and standardise them using [definition_style_formatting_prompt.md](definition_style_formatting_prompt.md).

9. **Final Review** - Conduct a file-level review to ensure accuracy and completeness.

10. **Independent Verification** - A second reviewer independently verifies the extracted definitions.

## Results

- **Document metadata** - Excel file containing document names and their metadata
- **Definitions** - Excel file containing ~1530 extracted definitions
