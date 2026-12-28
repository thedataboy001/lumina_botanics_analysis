# Cleaning Log

## Metadata Extraction

| Item | Description |
|---|---|
| Operation | Metadata extraction |
| Objective | Separate dataset metadata from product records |
| Method | Pandas iloc slicing |
| Metadata records | First 8 rows |
| Product records | Row 9 onwards |
| Data deletion | None |
| Validation | Confirmed original row count is preserved |

## Investigation: Completeness Score

**Column:** `completeness`

**Issue investigated:** Observed completeness scores exceeded 1.0.

**Investigation performed:**
- Reviewed descriptive statistics.
- Examined the distribution of completeness scores.
- Identified and inspected records with scores above 1.0.
- Found 27 records with values greater than 1.0.
- Compared observed values with the documented source scoring range.

**Findings:** Scores above 1.0 were consistent with the documented source scoring scale. Sampled records contained identifiable products and populated product attributes.

**Decision:** Retain all values without modification.

**Reason:** Removing or capping these values would alter a legitimate source-provided measure.

**Status:** Investigation completed.

## Removal of Duplicate Product-Category Associations

**Issue identified:**  
The product-category bridge table contained 10 duplicate product-category associations arising from repeated category entries in the original `categories_en` field.

**Investigation:**  
The duplicate records were inspected and confirmed to be repeated category values within individual product records.

**Action taken:**  
Removed duplicate combinations of `code` and `category` from the product-category bridge table using `drop_duplicates()`.

**Reason:**  
Each product-category relationship should appear only once in the bridge table. Retaining repeated associations could inflate category counts and distort analytical results.

**Data preservation:**  
The original `categories_en` field in the main product dataset was not modified.

**Result:**  
The bridge table was reduced from 71,725 to 71,715 rows, with no remaining duplicate product-category relationships.
