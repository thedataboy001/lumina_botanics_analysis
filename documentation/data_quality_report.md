# Data Quality Report

## Issue: Non-standard records at the beginning of the dataset

- Dataset contains 81,669 rows and 191 columns.
- First eight records have unusual structures.
- First four records contain product-like information with apparent column misalignment.
- Next four records contain values only in the `url` column.
- Standard-looking product records begin at index 8.
- Records are being preserved separately pending further investigation.

## Issue: Inconsistent record structure

| Investigation | Finding |
|---|---|
| Expected field count | 191 |
| First four non-empty records | 166 fields each |
| Next four records | 2 fields each |
| Remaining inspected records | 191 fields |
| Blank physical lines | 14 |
| Corrective action | Pending investigation |

## Issue: Inconsistent field counts in source dataset

| Metric | Result |
|---|---|
| Expected fields per record | 191 |
| Records with expected field count | 81,656 |
| Records with unexpected field counts | 14 |
| Product-like records with 166 fields | 4 |
| Two-field records | 4 |
| Other inconsistent records | 6 |

The counts above include the header in the 191-field group, so there are 81,655 standard-width data records and 14 anomalous data records.

## Data Quality Assessment and Initial Cleaning

### 1. Overview

The initial data quality assessment was conducted to understand the structure, completeness and reliability of the Open Beauty Facts dataset before undertaking further analysis.

The objective was to identify structural anomalies, duplicate records, missing values and columns that could potentially affect the reliability of subsequent analysis.

The original dataset contained 81,669 records and 191 columns. Following the investigation of the first eight anomalous records, these records were excluded from the main analytical dataset.

This resulted in an initial working dataset of 81,661 records and 191 columns.

### 2. Dataset Structure

| Metric | Result |
|---|---:|
| Initial analytical records | 81,661 |
| Initial columns | 191 |
| Data types | 134 float64, 57 object |
| Completely duplicated rows | 0 |
| Duplicate product codes | 0 |
| Missing product codes | 0 |

All 81,661 records contained a product code, and no duplicate product codes or completely duplicated records were identified.

This provided a useful starting point for subsequent data quality checks.

### 3. Missing Value Assessment

A missingness assessment was performed across all 191 columns.

The initial distribution was:

| Missingness category | Number of columns |
|---|---:|
| Complete (0% missing) | 3 |
| 1–5% | 10 |
| 5–30% | 6 |
| 30–60% | 6 |
| 60–90% | 17 |
| 90–100% | 149 |
| **Total** | **191** |

The results indicated substantial sparsity across the dataset, with 149 columns containing missing values in at least 90% of records.

#### 3.1 Standardisation of Missing Values

An additional check identified three empty or whitespace-only string values across two columns:

- `quantity`: 2 empty values.
- `ingredients_text`: 1 empty value.

These were standardised to Pandas `NaN` values to ensure consistent missing-value representation.

The affected product records were retained because missing information in individual fields does not necessarily make an entire product record unsuitable for analysis.

#### 3.2 Missingness in Important Analytical Attributes

Some attributes relevant to the project also exhibited substantial missingness.

| Attribute | Missing records | Missing percentage |
|---|---:|---:|
| Product name | 27,559 | 33.75% |
| Brand | 36,383 | 44.55% |
| Quantity | 47,336 | 57.97% |
| Categories | 49,237 | 60.29% |
| Ingredients text | 57,158 | Approximately 70% |

These findings have implications for the analytical methodology.

Rather than removing every product with missing information, different analytical populations will be considered depending on the availability of the attributes required for each analysis.

For example, ingredient intelligence will be conducted using products with usable ingredient information, while the broader market overview will use the wider eligible product catalogue.

This approach helps avoid unnecessarily reducing the dataset and potentially introducing selection bias.

### 4. Removal of Completely Empty Columns

A total of 55 columns were identified as having 100% missing values.

The affected columns predominantly related to nutritional composition, fatty acids, vitamins, minerals, fibre and other measurements.

Examples included:

- `energy-from-fat_100g`
- `behenic-acid_100g`
- `omega-3-fat_100g`
- `vitamin-d2_100g`
- `vitamin-d3_100g`
- `collagen-meat-protein-ratio_100g`
- `glycemic-index_100g`
- `carbon-footprint_100g`

Since none of these columns contained recorded information in the dataset, they could not contribute to the planned analysis.

**Decision:** All 55 completely empty columns were removed from the working analytical dataframe.

The original dataset was retained separately to preserve data traceability.

Following this operation, the dataset contained:

| Metric | Before | After |
|---|---:|---:|
| Records | 81,661 | 81,661 |
| Columns | 191 | 136 |
| Columns removed | - | 55 |

### 5. Assessment of Remaining High-Missingness Columns

After removing the completely empty columns, a further assessment identified 101 columns with missingness exceeding 80%.

These columns were not automatically removed.

The decision to retain or exclude them will depend on their relevance to the analytical objectives.

For example, ingredient information, brand attributes, product labels and additives may be essential to the project's ingredient intelligence and brand benchmarking objectives, even when their completeness is relatively low.

Conversely, some nutritional attributes inherited from the wider Open Food Facts data structure may have limited relevance to a beauty-product analysis.

These columns will therefore be assessed individually before any further exclusions are made.

### 6. Initial Cleaning Decisions

| Data quality issue | Finding | Action |
|---|---|---|
| Anomalous initial records | First eight records excluded from main analysis | Excluded from analytical dataset |
| Empty strings | Three cells identified | Standardised to `NaN` |
| Completely duplicated records | None identified | No action required |
| Duplicate product codes | None identified | No action required |
| Missing product codes | None identified | No action required |
| Completely empty columns | 55 identified | Removed |
| High-missingness columns | 101 identified above 80% | Retained pending relevance assessment |

### 7. Current Dataset Status

The working analytical dataset currently contains:

- 81,661 product records.
- 136 columns.
- No missing product codes.
- No duplicate product codes.
- No completely duplicated records.
- 55 completely empty columns removed.

Further cleaning will focus on assessing the relevance of remaining attributes, investigating missingness patterns, validating data consistency and identifying potential issues in product information.

**Important limitation:** The completeness of the dataset varies considerably across attributes. Subsequent findings will therefore need to account for the number of products with usable information for each analysis.

## Relationship Between Completeness and Attribute Availability

An investigation was conducted to understand the relationship between the source-provided completeness score and the availability of six important analytical attributes.

The attributes examined were:
- Product name
- Brand
- Category
- Ingredients
- Packaging
- Labels

### Findings

Products with available information across all six attributes recorded higher mean and median completeness scores than products with missing information.

| Attribute | Mean: Available | Mean: Missing | Difference |
|---|---:|---:|---:|
| Product name | 0.422 | 0.116 | 0.306 |
| Brand | 0.455 | 0.151 | 0.304 |
| Category | 0.460 | 0.218 | 0.242 |
| Ingredients | 0.523 | 0.228 | 0.295 |
| Packaging | 0.629 | 0.280 | 0.349 |
| Labels | 0.495 | 0.286 | 0.209 |

Packaging information showed the largest difference in mean completeness (0.349), while labels showed the smallest difference (0.209).

### Interpretation

The findings demonstrate a positive descriptive association between attribute availability and the source-provided completeness score.

This relationship is expected to some extent because the completeness score incorporates the availability of product information fields.

The results should therefore not be interpreted as evidence of causation or as an independent assessment of the quality of individual attributes.

### Analytical implications

1. Completeness will be retained as a supplementary data-quality indicator.
2. Products will not be excluded solely because of low completeness scores.
3. Missing analytical attributes will be assessed individually according to their relevance to the project.
4. Attribute availability will be reported using appropriate denominators.
5. The completeness score will not replace direct assessments of missingness.

**Decision:** Retain the completeness field and all six analytical attributes for subsequent investigation and analysis.

## Brand Field Consistency Assessment

An investigation was conducted to assess the relationship between `brands_en` and `brands_tags`.

### Missingness comparison

| Condition | Records |
|---|---:|
| Both fields populated | 45,218 |
| Both fields missing | 36,383 |
| `brands_en` missing, `brands_tags` populated | 60 |
| `brands_tags` missing, `brands_en` populated | 0 |

### Multiple-brand consistency

All 45,218 records with both fields populated had matching counts of brand associations.

This indicates consistent representation of the number of brands across the two fields.

### Source-data anomaly

The 60 records with missing `brands_en` but populated `brands_tags` contained the value `xx:null`.

This value does not represent a valid brand and will be treated as missing during brand standardisation.

### Cleaning decisions

- Retain both brand fields.
- Use `brands_en` as the preferred readable brand field.
- Retain `brands_tags` for supporting brand identification and standardisation.
- Treat `xx:null` as missing.
- Preserve multiple brand associations.
- Do not infer missing brands from product names.

**Status:** Initial investigation completed. Brand-name correspondence still requires validation.

### Brand Name and Brand Tag Consistency

A comparison was conducted between `brands_en` and `brands_tags` for the 45,218 records where both fields were populated.

**Results:**

- 42,043 records (92.98%) matched after removing the `xx:` prefix, trimming whitespace and converting values to lowercase.
- 3,175 records (7.02%) did not match under this initial comparison.
- All records had matching numbers of brand associations across both columns.

**Observations:**

The mismatches include differences in punctuation, spacing, hyphenation, apostrophes and accent representation.

Examples include:
- `Bed Head` versus `bed-head`
- `Trader Joe's` versus `trader-joe-s`
- `Traditional Medicinals` versus `traditional-medicinals`
- `L'Oréal` versus `l-oreal`

These differences suggest that `brands_tags` applies additional name-normalisation rules.

**Cleaning decisions:**

- Retain both fields.
- Use `brands_en` for readable brand presentation.
- Use `brands_tags` as a supporting standardised identifier.
- Do not overwrite original brand names with tag values.
- Investigate the remaining mismatches before finalising brand standardisation.

**Status:** Initial comparison completed. Further mismatch investigation pending.

### Brand Association-Level Comparison

A comparison was conducted between `brands_en` and `brands_tags` at the individual brand-association level. Both fields contain comma-separated values, and their associations were compared positionally.

The initial comparison produced 50,521 matches and 2,498 mismatches, representing a 95.29% match rate. Further investigation showed that many mismatches resulted from differences in punctuation, accents and naming conventions.

After applying Unicode-aware normalisation, which removes accent marks and non-alphanumeric characters while standardising case, the comparison produced 53,010 matches and 9 mismatches, achieving a 99.98% match rate.

Both columns will be retained. `brands_en` will be used as the human-readable brand field, while `brands_tags` will be retained as the source taxonomy representation. The nine remaining mismatches will be investigated separately.

### Investigation of Remaining Brand Mismatches

Following Unicode-aware normalisation, nine brand associations remained unmatched out of 53,019 comparisons. These were investigated individually.

The differences were associated with shortened brand names, abbreviations and extended brand identities. Examples included Sainsbury's versus Sainsbury, Marks & Spencers versus M&S, Merci versus Les Éleveurs vous disent Merci, and Patanjali versus Patanjali Ayurved.

These differences appear to reflect variations in naming conventions and source taxonomy representations rather than clear evidence of incorrect product-brand associations.

No source values were modified, and no records were removed. Both `brands_en` and `brands_tags` were retained.

## Category Field Consistency Assessment

The `categories_en` and `categories_tags` fields were compared at individual category-association level. All 32,424 records containing both fields had identical numbers of category associations.

Following Unicode-aware normalisation and removal of the English language prefix from the tag representation, 71,687 of 71,725 category associations matched, producing a 99.95% textual match rate.

The remaining 38 associations included differences such as the English description After Sun Care and the French taxonomy tag `fr:apres-solaires`. These differences demonstrate that the English category field may contain translated descriptions while the corresponding taxonomy tag retains its original language representation.

The original fields will be retained, and unmatched associations will be investigated before any transformation is applied.

**Status:** Preliminary finding. Investigation of unmatched associations pending.

### Main Category Consistency Assessment

The main category fields were compared against the full category fields to establish whether the primary category was consistently represented within the product's category assignments.

An initial exact comparison identified 29,043 matches out of 32,421 records (89.58%). Unicode-aware normalisation increased this to 29,045 matches (89.59%).

Further investigation of the remaining 3,376 records revealed recurring differences involving multilingual category assignments, broader or more specific classifications, and singular/plural naming conventions. Examples included Dutch perfume categories mapped to the English main category Perfumes, and nail-polish categories mapped to Nail polishes.

These findings indicate that the main category is not necessarily a direct copy of one of the full category assignments. All four category fields will therefore be retained, with `main_category_en` used as the primary reporting field and the full category fields preserved for detailed analysis.

### Category Availability and Completeness

The four category fields were assessed for missingness and consistency. `categories_en` and `categories_tags` contained 49,237 missing records each, while `main_category` and `main_category_en` contained 49,240 missing records each.

A cross-tabulation of category availability identified 32,421 products with both full category information and a main category, three products with full category information but no main category, and 49,237 products with neither. No products had a main category without corresponding full category information.

The three records without main categories were retained. No categories were inferred or imputed.

All four category fields were retained for subsequent analysis. `main_category_en` will serve as the primary reporting category, while the full category fields will support more detailed product classification.

### Product-Category Coverage

The product-category bridge table contains 32,424 unique products out of 81,661 products in the main dataset.

| Metric | Result |
|---|---:|
| Total products | 81,661 |
| Products with category information | 32,424 |
| Products without category information | 49,237 |
| Category coverage | 39.71% |
| Missing category information | 60.29% |

**Finding:**

Category information is available for approximately 39.71% of products. The remaining 60.29% have no recorded category associations.

**Analytical implications:**

- Category-level analysis will be based on products with available category information.
- Products without categories will remain in the main product table.
- Missing category information will not be replaced with an assumed category.
- Products may belong to multiple categories, so category counts are not mutually exclusive.
- Category percentages must clearly state whether their denominator is the full product catalogue or only categorised products.

### Initial Category Distribution Assessment

The 20 most frequently occurring categories were examined to understand the structure of the category taxonomy.

The assessment identified three broad types of classifications:

- Product-specific categories, including Shampoos, Deodorants, Makeup and Sunscreen.
- Broad product classifications, including Hygiene, Hair, Face and Body.
- General or platform classifications, including open-beauty-facts and non-food-products.

Language-prefixed categories were also identified, including Dutch-language categories such as nl:Beauty and nl:Verzorging.

**Finding:**

The category taxonomy contains a mixture of product classifications, broad groupings, platform-related labels and multilingual values.

**Implication:**

Category values require further assessment before being used for market segmentation. Removing categories solely because they are broad or language-prefixed could result in the loss of useful classification information.

No category values were removed or modified during this assessment.

#### Language-Prefix Assessment

The category taxonomy was divided into language-prefixed and unprefixed values.

| Category type | Distinct categories | Associations |
|---|---:|---:|
| Language-prefixed | 3,926 | 17,746 |
| Unprefixed | 3,079 | 53,969 |
| Total | 7,005 | 71,715 |

Language-prefixed values account for approximately 24.75% of all product-category associations but 56.05% of distinct category values.

**Finding:**

The taxonomy contains substantial multilingual variation. This increases the number of distinct category values and may affect category-level reporting.

**Decision:**

Original category values will be retained. Language identification and category standardisation will be investigated before any transformation or removal is performed.

#### Language Distribution Assessment

The language prefixes in the category taxonomy were analysed using product-category associations and distinct category counts.

**Association distribution:**

| Language | Associations |
|---|---:|
| English | 53,938 |
| Dutch | 10,886 |
| French | 3,320 |
| German | 1,067 |
| Spanish | 580 |
| Italian | 522 |
| Portuguese | 412 |

English and Dutch account for approximately 90.39% of language-prefixed category associations.

**Distinct category distribution:**

English contains 3,108 distinct category values, followed by French with 1,390, German with 509 and Dutch with 456.

**Findings:**

- English and Dutch dominate category associations.
- French has considerably more distinct categories than Dutch despite fewer associations.
- One category uses the `xx` prefix.
- Two category associations have no extracted language prefix.

**Implication:**

Language metadata should be retained as a separate analytical attribute. Categories should not be removed solely because they are represented in a language other than English.

The exceptional prefixes will be investigated before category standardisation.

#### Exceptional Language Prefix Investigation

Three exceptional category associations were initially identified.

Two records contained the uppercase prefix `En:` rather than lowercase `en:`. These were incorrectly classified as missing language prefixes because the original extraction pattern was case-sensitive.

One record contained the prefix `xx:` with the category value `pasta-gigi`. This prefix remains unclassified.

**English category consistency:**

See *English Category Naming Consistency* below.

**Decision:**

- Language extraction will be made case-insensitive.
- Extracted language codes will be stored in lowercase.
- Original category values will remain unchanged.
- The `xx` prefix will be retained as an unclassified language indicator pending further investigation.
- No category associations will be removed based on this assessment.

#### English Category Naming Consistency

The English category display values were compared with their corresponding English category tags after normalisation.

Of the 53,936 associations initially assessed, 53,935 (approximately 99.998%) matched exactly after normalisation.

One mismatch was identified:

| Product code | Category display value | Category tag |
|---|---|---|
| 7320011345550 | Halloween cosmetics | en:halloween-makeup |

The difference appears to represent a semantic naming variation rather than a confirmed classification error.

**Decision:**

Both source values will be retained. The category tag and display value will remain separate attributes in the analytical model. No automatic replacement or correction will be performed.

#### Assessment of Unprefixed Categories

The 3,079 distinct unprefixed categories were further examined.

The most frequent values include product-specific classifications, broad product groupings, platform-related labels and potentially overlapping category names.

Examples include:

- Platform classifications: open-beauty-facts and non-open-products-facts.
- Broad classifications: Hygiene, Hair, Face and Body.
- Product categories: Shampoos, Deodorants, Soaps and Perfumes.
- Product subcategories: Anti-dandruff shampoos, Roll-on deodorants and Facial creams.
- Potentially overlapping names: Cosmetics, cosmetic-products and Cosmetic products.

**Finding:**

Unprefixed category values do not represent a single consistent level of product classification. Some describe broad product groups, while others identify specific products or catalogue classifications.

**Decision:**

No category values were removed or merged during this assessment. Further investigation of their relationship with `main_category_en` will inform the analytical category hierarchy.

#### Category-to-Main-Category Relationship Assessment

The relationship between unprefixed category values and `main_category_en` was investigated.

The results show that `main_category_en` does not consistently represent a direct parent category for every full category association.

Examples:

- 2-in-1 Shampoos maps to several related classifications, including Shower gels, Shampoos + Shower gels and Shampoos + Conditioners.
- Accessories maps to several distinct product types, including Baby wipes, Personal lubricants, Male condoms and Razor blades.
- Some category associations have seemingly unrelated main-category assignments.

**Findings:**

1. Main-category assignments vary in consistency.
2. The taxonomy contains different levels of classification granularity.
3. Some records may contain classification noise.

**Decision:**

No category values will be removed or reassigned based solely on this assessment. Further analysis of mapping concentration will be undertaken before establishing an analytical category hierarchy.

#### Category Mapping Concentration

The dominant main-category assignment was calculated for each of the 50 most frequent unprefixed categories.

The results show relatively low concentration across several broad categories.

Examples:

| Category | Total products | Dominant main category | Dominant share |
|---|---:|---|---:|
| Face | 1,350 | Facial creams | 9.48% |
| Perfumes | 462 | Eau de toilette | 12.77% |
| Makeup | 979 | Nail polishes | 13.79% |
| Hygiene | 4,560 | Shower gels | 15.13% |
| Hair | 2,566 | Shampoos | 29.62% |
| Soaps | 970 | Soaps | 44.54% |

**Finding:**

The dominant main-category assignment accounts for a relatively small proportion of products in many broad categories.

This suggests that `main_category_en` should not automatically be interpreted as a consistent parent category for `categories_en`.

**Decision:**

Both source fields will be retained. A separate analytical category hierarchy may be developed for reporting, while preserving the original classifications for traceability.

#### Detailed Category Mapping Investigation

Detailed mappings were examined for the Face, Hair, Body, Hygiene, Makeup and Perfumes categories.

The investigation identified 1,008 category-to-main-category combinations across the six selected categories.

The Face category alone contained 184 distinct main-category assignments.

Examples of observed values included:

- Relevant product classifications, such as Facial creams, Face masks, Lip balms and Cleansers.
- Language-specific values, including Dutch and Ukrainian classifications.
- Untranslated or inconsistent labels.
- Potentially unrelated classifications.

**Findings:**

The source taxonomy contains substantial variation in naming conventions, language representation and classification granularity.

The presence of numerous main-category assignments does not automatically indicate incorrect data. However, it limits the reliability of using `main_category_en` as a standardised product hierarchy.

**Decision:**

Original category fields will be retained. Further assessment of mapping concentration and language representation will inform the development of a separate analytical category hierarchy.

#### Category Mapping Fragmentation and Language Assessment

The relationship between broad categories and `main_category_en` was examined for six frequently occurring categories.

| Category | Products mapped | Distinct main categories | Top-five share |
|---|---:|---:|---:|
| Body | 1,136 | 130 | 64.70% |
| Face | 1,350 | 184 | 36.52% |
| Hair | 2,566 | 211 | 52.77% |
| Hygiene | 4,560 | 308 | 54.71% |
| Makeup | 979 | 129 | 39.84% |
| Perfumes | 462 | 46 | 53.46% |

**Findings:**

- Hygiene and Hair have the highest numbers of distinct main-category assignments.
- Face and Makeup have relatively low top-five mapping concentration.
- Body has the highest top-five concentration among the six categories.
- The source main-category field contains multiple language-prefixed values.

The language assessment identified 701 distinct values without an extracted language prefix, followed by French (289), German (61), Dutch (48) and Spanish (45).

These figures represent distinct category values, not product counts.

**Decision:**

The original category fields will be preserved. A separate analytical category and subcategory structure will be developed for consistent reporting. Source classifications will not be overwritten or automatically corrected.

#### Main Category Completeness and Dataset Scope

The `main_category_en` field contains 49,240 missing values out of 81,661 products, representing approximately 60.30% missingness.

Among the populated values, broad classifications such as open-beauty-facts and cosmetic-products occur frequently, alongside specific product categories such as Shampoos.

The distribution also contains multilingual classifications and categories relating to personal hygiene, oral care and other product types.

**Findings:**

- Main-category information is unavailable for a substantial proportion of products.
- Broad platform classifications coexist with specific product categories.
- The dataset includes a wider range of products than the intended clean beauty market scope.

**Decision:**

`main_category_en` will not be used as the sole basis for defining project scope. Product scope will be assessed using available category, product-name and ingredient information.

Products will not be classified as clean beauty solely because they belong to a beauty or personal-care category.

#### Relationship Between Full Categories and Main Categories

A cross-tabulation was performed to assess the availability of `categories_en` and `main_category_en`.

| Availability | Product count |
|---|---:|
| Both fields populated | 32,421 |
| Full category only | 3 |
| Main category only | 0 |
| Neither field populated | 49,237 |
| Total | 81,661 |

**Findings:**

- All products with a populated `main_category_en` also have a populated `categories_en` value.
- Three products have full category information but no main category.
- 49,237 products have neither category field populated.
- The main-category field does not provide additional category coverage beyond the full category field.

**Decision:**

`categories_en` will serve as the primary source for product-category analysis. `main_category_en` will be retained as a supplementary source classification. Missing categories will not be inferred from `main_category_en`.

#### Product Name Availability Among Uncategorised Products

A total of 49,237 products have no recorded `categories_en` value.

Product-name availability was assessed for these records.

| Metric | Count |
|---|---:|
| Uncategorised products | 49,237 |
| Products with names | 27,438 |
| Products without names | 21,799 |

Approximately 55.73% of uncategorised products have a recorded product name, while 44.27% have no product name.

**Finding:**

The absence of category information does not necessarily mean that a product cannot be identified. More than half of the uncategorised records contain product names that may support further classification.

**Decision:**

Product names will be investigated as a supplementary source for product identification and analytical scope assessment. No categories will be assigned automatically at this stage.

#### Product Name and Ingredient Availability Among Uncategorised Products

Among the 49,237 products without category information:

| Field | Availability | Approximate records available |
|---|---:|---:|
| Product name | 55.73% | 27,438 |
| Ingredients text | 19.25% | 9,478 |

**Finding:**

Product names are considerably more available than ingredient information among uncategorised products.

**Implication:**

Product names may provide a useful starting point for identifying uncategorised products. Ingredient information can provide additional evidence where available.

**Decision:**

Neither field will be used independently to assign product categories without further validation. The overlap between product-name and ingredient availability will be assessed before developing a classification approach.

#### Product Name and Ingredient Availability Overlap

The availability of `product_name` and `ingredients_text` was examined among the 49,237 products without category information.

| Information profile | Product count | Percentage |
|---|---:|---:|
| Both available | 8,668 | 17.60% |
| Product name only | 18,770 | 38.12% |
| Ingredients only | 812 | 1.65% |
| Neither available | 20,987 | 42.62% |
| Total | 49,237 | 100% |

**Findings:**

- 8,668 products have both product names and ingredient information.
- 18,770 products have names but no ingredient information.
- 812 products have ingredient information but no product names.
- 20,987 products have neither field populated.

**Implications:**

The absence of category information does not affect all products equally. Some uncategorised records retain useful descriptive information, while others have very limited analytical value.

**Decision:**

Uncategorised products will remain in the main dataset. Their suitability for individual analyses will depend on the information required for each analytical task. No records will be removed solely because their category information is missing.

#### Sample Assessment of Uncategorised Product Names

A random sample of 30 products without category information was examined.

The sample contained recognisable products from several product groups, including:

- Skin care
- Hair care
- Body care
- Fragrance
- Sun care
- Makeup
- Oral care
- Personal hygiene

Potentially out-of-scope products were also identified, including pharmaceutical and antiseptic products.

The sample contained multiple languages, including English, French, German, Spanish and Arabic.

**Findings:**

- Missing category information does not necessarily indicate that a product is outside the project scope.
- Product names can provide useful supplementary classification evidence.
- Product names may be multilingual, ambiguous or incomplete.
- Ingredient information is not consistently available alongside product names.

**Decision:**

Uncategorised products will not automatically be excluded. A supplementary classification process will be investigated using product names, ingredient information and existing source classifications.

No product classifications were assigned during this sample assessment.

#### Product Name Word-Frequency Assessment

Word-frequency analysis was performed on the 27,438 uncategorised products with available product names.

Frequent terms included:

| Word | Frequency |
|---|---:|
| shampoo | 1,432 |
| gel | 1,268 |
| body | 899 |
| cream | 781 |
| lotion | 602 |
| wash | 600 |
| conditioner | 496 |
| hair | 486 |
| soap | 425 |
| deodorant | 395 |
| serum | 331 |
| face | 331 |

The analysis also identified multilingual variations, including French terms such as crème, douche, lait, savon and huile.

**Findings:**

- Product names contain recurring terms that may support supplementary product classification.
- Product-type words, product-form descriptions, brand names and descriptive attributes occur together.
- Multilingual product names introduce additional classification complexity.
- Individual keywords may be ambiguous and should not independently determine product classification.

**Decision:**

Product-name keyword analysis will be investigated further. No product categories will be assigned solely from the initial word-frequency results.

#### Product Name Keyword Analysis

A keyword-based investigation was conducted on the 27,438 uncategorised products with available product names.

Frequently occurring terms included:

| Keyword | Products matched |
|---|---:|
| Gel | 1,924 |
| Shampoo | 1,682 |
| Oil | 871 |
| Cream | 814 |
| Lotion | 696 |
| Crème | 649 |
| Spray | 587 |
| Douche | 525 |
| Conditioner | 497 |
| Soap | 429 |
| Deodorant | 403 |
| Serum | 349 |

**Findings:**

- Product names contain useful indicators for supplementary product classification.
- Several terms describe product types, while others describe product forms or attributes.
- Multilingual terminology, particularly French, is present.
- Individual products may match multiple keywords.

**Limitation:**

Initial keyword counts are non-exclusive and do not represent mutually exclusive product categories.

**Decision:**

Keyword matching will be refined using word boundaries. Keyword overlaps will be investigated before developing classification rules. No product classifications have been assigned at this stage.

## Quantity and Product Quantity Assessment

The `quantity` and `product_quantity` fields were assessed to determine their completeness, consistency and suitability for product-size analysis.

The `quantity` field contained 47,336 missing records (57.97%), while `product_quantity` contained 53,218 missing records (65.17%).

Both fields were populated for 28,442 products (34.83%). A further 5,883 products had `quantity` populated but no corresponding `product_quantity`. Only one product had `product_quantity` populated while `quantity` was missing.

Comparison of the two fields identified 24,480 numerical matches and 3,962 mismatches among records where both fields were populated. Further investigation showed that some differences were attributable to unit conversions, including litres to millilitres, kilograms to grams and ounces to grams. Other records contained count-based quantities, multiple measurements or ambiguous descriptions.

The fields were therefore retained separately without overwriting or imputing source values. Their interpretation should account for unit differences and incomplete coverage.
