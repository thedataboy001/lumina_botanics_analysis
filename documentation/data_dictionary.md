# Data Dictionary

## 1. Dataset Overview

The dataset used for the Lumina Botanics Clean Beauty Market & Ingredient Intelligence project was obtained from Open Beauty Facts.

Following the initial structural assessment and exclusion of eight anomalous records, the working dataset contained:

| Attribute | Description |
|---|---|
| Source | Open Beauty Facts |
| Records | 81,661 |
| Original columns | 191 |
| Remaining columns | 136 |
| Completely empty columns removed | 55 |
| Duplicate product codes | 0 |
| Missing product codes | 0 |

The dataset contains product identification, brand, category, ingredient, packaging, geographical, product-label and other attributes.

The data dictionary describes the fields available in the working dataset and their intended analytical relevance.

## 2. Column Classification

Columns are being classified using three categories:

| Classification | Definition |
|---|---|
| Retain | Fields that directly support the project's analytical objectives or product identification. |
| Investigate | Fields with potential analytical value that require further examination of their definitions, completeness or recorded values. |
| Exclude | Fields that do not provide meaningful information for the project's current analytical objectives. |

A field classified as Retain does not necessarily mean it will be used directly in a dashboard. Some fields are retained for data identification, traceability or transformation purposes.

## 3. Column Definitions by Analytical Group

### 3.1 Product Identification and General Information

These fields provide information for identifying individual products, understanding their characteristics and maintaining links to the original source records.

| Column | Data type | Description | Initial classification |
|---|---|---|---|
| `code` | Object | Unique product barcode or identifier. | Retain |
| `product_name` | Object | Recorded name of the product. | Retain |
| `abbreviated_product_name` | Object | Shortened version of the product name. | Investigate |
| `generic_name` | Object | Generic description or product type. | Retain |
| `quantity` | Object | Original textual description of the product quantity, potentially including units. See section 7. | Retain |
| `product_quantity` | Float64 | Numeric product quantity where available. See section 7. | Retain |
| `url` | Object | URL linking to the product's Open Beauty Facts record. | Retain |
| `image_url` | Object | URL of the product image. | Retain |
| `image_small_url` | Object | URL of a smaller product image. | Investigate |
| `created_t` | Object | Timestamp representing when the product record was created. | Retain |
| `created_datetime` | Float64 | Numeric timestamp associated with product creation. | Investigate |
| `last_modified_t` | Object | Timestamp of the last recorded product modification. | Retain |
| `last_modified_datetime` | Float64 | Numeric timestamp associated with the last modification. | Investigate |
| `last_updated_t` | Object | Timestamp of the last recorded update. | Retain |
| `last_updated_datetime` | Object | Datetime representation of the last update. | Investigate |
| `last_image_t` | Object | Timestamp of the last recorded image update. | Investigate |
| `last_image_datetime` | Float64 | Numeric timestamp associated with the last image update. | Investigate |

### 3.2 Brand and Product Classification

These fields support brand benchmarking, product categorisation and comparisons across product segments.

| Column | Data type | Description | Initial classification |
|---|---|---|---|
| `brands_en` | Object | Brand names in English. | Retain |
| `brands_tags` | Object | Standardised or normalised brand identifiers. | Retain |
| `categories_en` | Object | Product categories represented in English. | Retain |
| `categories_tags` | Object | Standardised product category identifiers. | Retain |
| `main_category` | Object | Primary product category recorded for the product. | Retain |
| `main_category_en` | Object | Primary product category represented in English. | Retain |

### 3.3 Ingredient and Product Composition

These fields are central to the ingredient intelligence component of the project. They provide textual ingredient information, standardised ingredient identifiers, additive information and other composition-related attributes.

| Column | Data type | Description | Initial classification |
|---|---|---|---|
| `ingredients_text` | Object | Recorded ingredient declaration or ingredient list. | Retain |
| `ingredients_tags` | Object | Standardised ingredient identifiers derived from ingredient information. | Retain |
| `ingredients_analysis_tags` | Object | Ingredient analysis or classification tags. | Retain |

Additive, allergen and trace fields are documented in section 3.9.

### 3.4 Product Labels and Origins

These fields may support the assessment of sustainability-related product claims and product origins. Packaging fields are documented in section 3.8.

| Column | Data type | Description | Initial classification |
|---|---|---|---|
| `labels_en` | Object | Product labels and claims represented in English. | Retain |
| `labels_tags` | Object | Standardised product label identifiers. | Retain |
| `origins_en` | Object | Recorded product or ingredient origin information in English. | Investigate |
| `origins_tags` | Object | Standardised origin identifiers. | Investigate |
| `manufacturing_places_tags` | Object | Standardised identifiers for recorded manufacturing locations. | Investigate |

Product labels should initially be interpreted as recorded claims or declarations. Their presence does not independently establish that a product has been certified or that a claim has been verified.

### 3.5 Geographical and Distribution Information

These fields provide information about product availability, declared countries, purchasing locations and retail distribution.

| Column | Data type | Description | Initial classification |
|---|---|---|---|
| `countries_en` | Object | Countries associated with a product, represented in English. | Retain |
| `countries_tags` | Object | Standardised country identifiers. | Retain |
| `purchase_places` | Object | Recorded locations where products are purchased. | Investigate |
| `stores` | Object | Recorded retail stores associated with products. | Investigate |
| `cities_tags` | Object | Standardised city identifiers associated with product records. | Investigate |
| `emb_codes_tags` | Object | Standardised identifiers associated with establishment or packaging codes. | Investigate |

### 3.6 Images and Supporting Product Information

These fields provide supporting information that may be useful for product verification, presentation and further investigation.

| Column | Data type | Description | Initial classification |
|---|---|---|---|
| `image_ingredients_url` | Object | URL of an image showing product ingredient information. | Retain |
| `image_ingredients_small_url` | Object | URL of a smaller ingredient image. | Investigate |
| `image_nutrition_url` | Object | URL of an image showing nutritional information. | Exclude |
| `image_nutrition_small_url` | Object | URL of a smaller nutritional information image. | Exclude |

### 3.7 Dataset Quality, Completeness and Popularity

These fields provide information about product record completeness, data quality, record status and platform engagement.

| Column | Data type | Description | Classification |
|---|---|---|---|
| `completeness` | Float64 | Recorded completeness score associated with a product record. | Retain |
| `data_quality_errors_tags` | Object | Standardised tags identifying data quality issues detected in product records. | Retain |
| `no_nutrition_data` | Object | Indicates whether the product packaging explicitly states that nutritional information is not provided. See section 7. | Retain and standardise after validation |
| `popularity_tags` | Object | Scan-based product popularity classifications, potentially including ranking thresholds and year-specific tags. | Retain |
| `unique_scans_n` | Float64 | Number of unique scans recorded for a product. | Retain |
| `states_en` | Object | Product record status information represented in English. | Retain |
| `states_tags` | Object | Standardised identifiers representing product record status. | Retain |
| `creator` | Object | Contributor or account responsible for creating a product record. | Investigate |
| `last_modified_by` | Object | Contributor or account responsible for the last recorded modification. | Investigate |
| `owner` | Object | Identifier associated with an organisation or owner in the source dataset. Its exact relationship to product ownership requires further investigation. | Investigate |
| `brand_owner` | Object | Recorded brand ownership or company information. | Exclude from primary analysis |

**Analytical considerations:**

- `completeness` may be used to investigate the relationship between product record quality and the availability of analytical attributes.
- `data_quality_errors_tags` can support the identification and classification of existing data quality issues.
- `popularity_tags` and `unique_scans_n` may support supplementary product engagement analysis.
- Scan counts should not be interpreted as sales, purchasing frequency or market share.
- Popularity classifications containing different years should be examined before making year-on-year comparisons.
- `no_nutrition_data` requires value standardisation because the observed records contain both `on`/`off` and `true`/`false` representations.

### 3.8 Packaging and Sustainability Information

These fields provide information about product packaging, materials and recycling instructions.

| Column | Data type | Description | Classification |
|---|---|---|---|
| `packaging_en` | Object | Packaging descriptions represented in English. | Retain |
| `packaging_tags` | Object | Standardised packaging identifiers and classifications. | Retain |
| `packaging_text` | Object | Free-text packaging descriptions, potentially including material information and recycling instructions. | Retain |
| `first_packaging_code_geo` | Object | Geographic information associated with the first packaging code. | Investigate |

**Analytical considerations:**

- `packaging_tags` can support the classification of packaging materials and types.
- `packaging_text` may contain additional information not captured by standardised tags.
- Free-text packaging descriptions will require cleaning and standardisation before aggregation.
- Recycling instructions and environmental claims should be distinguished from verified packaging characteristics.

### 3.9 Ingredient Additives and Allergen Information

These fields provide supplementary information about additives and substances identified in product records.

| Column | Data type | Description | Classification |
|---|---|---|---|
| `additives_en` | Object | Additive descriptions represented in English. | Investigate |
| `additives_tags` | Object | Standardised additive identifiers, including recorded E-number classifications. | Investigate |
| `additives_n` | Float64 | Recorded number of additives associated with a product. | Investigate |
| `allergens_en` | Object | Allergen-related information represented in English. | Investigate |
| `allergens_tags` | Object | Standardised allergen-related identifiers. | Investigate |
| `traces_en` | Object | Recorded information about potential traces of other substances. | Investigate |
| `traces_tags` | Object | Standardised identifiers associated with trace information. | Investigate |

**Analytical considerations:**

- These fields should be assessed alongside `ingredients_text` and `ingredients_tags`.
- Additive and allergen classifications should not automatically be interpreted as equivalent to cosmetic ingredient classifications.
- The presence of a substance does not independently establish that a product is unsafe or unsuitable.
- Further investigation of the source definitions and actual product records is required before using these fields for cosmetic ingredient safety or suitability analysis.

### 3.10 Nutritional and Nutrient Composition Fields

The dataset contains a number of nutritional and nutrient composition measurements. These fields generally describe the quantity of a substance per 100g of product.

Examples include:

- `energy_100g`
- `energy-kcal_100g`
- `energy-kj_100g`
- `fat_100g`
- `saturated-fat_100g`
- `trans-fat_100g`
- `carbohydrates_100g`
- `carbohydrates-total_100g`
- `added-sugars_100g`
- `sugars_100g`
- `proteins_100g`
- `fiber_100g`
- `salt_100g`
- `sodium_100g`
- `alcohol_100g`
- `calcium_100g`
- `iron_100g`
- `magnesium_100g`
- `potassium_100g`
- `zinc_100g`
- `vitamin-a_100g`
- `vitamin-b1_100g`
- `vitamin-b2_100g`
- `vitamin-b6_100g`
- `vitamin-b9_100g`
- `vitamin-b12_100g`
- `vitamin-c_100g`
- `vitamin-d_100g`
- `vitamin-e_100g`
- `vitamin-k_100g`
- `vitamin-pp_100g`

The remaining fields include measurements for individual fatty acids, sugars, minerals, vitamins, fibre components and other nutritional substances.

These attributes are inherited from the broader food-product data structure and have extremely high missingness in the current dataset.

**Initial decision:** Investigate or exclude depending on relevance to the project's scope and the actual information available. They will not automatically be used as measures of cosmetic ingredient concentration.

## 4. Important Data Interpretation Notes

1. Product codes should be treated as text identifiers rather than numeric measurements to preserve their original format and leading zeros.
2. Fields ending in `_tags` generally contain standardised identifiers rather than user-friendly descriptions.
3. English-language fields such as `brands_en` and `categories_en` provide readable descriptions, while their corresponding tag fields may be more suitable for classification and grouping.
4. Some attributes contain multiple values within a single record. These may require splitting or separate bridge tables before analysis in Power BI.
5. Missing values do not necessarily indicate that a product lacks a particular ingredient, feature or certification. They may simply indicate that the information was not recorded.
6. Product scans and popularity indicators should not be treated as sales or market share.
7. Recorded product labels should not be interpreted as independently verified certification.
8. The completeness of each field should be considered when calculating analytical metrics. Findings should use the relevant available-data denominator.

## 5. Classification Status

The classifications in this document are preliminary and will be reviewed as the data cleaning process progresses.

Final decisions will be recorded alongside the reasons for retaining, investigating or excluding each field.

The data dictionary will be updated following further investigation of ambiguous fields and validation of their actual contents.

## 6. Additional Data Interpretation Notes

The investigation of the dataset's supporting attributes identified several considerations:

1. Popularity classifications are based on platform scan-related information and should not be used as a proxy for sales or market share.
2. Product completeness scores may provide an additional measure for evaluating the quality of product records.
3. Data quality error tags can help identify issues inherited from the source dataset.
4. Packaging information may exist in both standardised tags and free-text descriptions. These fields should be assessed together to avoid losing useful information.
5. The `no_nutrition_data` field contains inconsistent representations, including `on`, `off`, `true` and `false`. Its meaning and mapping require validation before transformation.
6. Additive and allergen fields require careful interpretation because the dataset includes records originating from a wider product information structure.

## 7. Detailed Field Profiles

### `no_nutrition_data`

**Data type:** Object (categorical/Boolean-like)

**Description:** Indicates whether the product packaging explicitly states that nutritional information is not provided.

**Observed values:**
- `on`: 3,384 records
- `off`: 148 records
- `true`: 36 records
- `false`: 591 records
- Missing: 77,502 records

**Initial classification:** Retain and standardise after validation.

**Cleaning considerations:** The dataset contains two apparent Boolean representations: `on`/`off` and `true`/`false`. These may be standardised into consistent categories after validation, while preserving the original values. Missing values must remain distinct from an explicit false value.

**Analytical relevance:** Limited relevance to the primary beauty market analysis. Retained for source-data interpretation and completeness assessment.

### `completeness`

**Data type:** Float

**Description:** A source-provided score intended to indicate how much product information has been completed in the database.

**Observed statistics:**
- Non-missing records: 74,983
- Missing records: 6,678
- Minimum: 0.05
- Mean: 0.3142
- Median: 0.30
- Maximum: 1.10

**Initial classification:** Retain.

**Cleaning considerations:** The observed maximum of 1.10 should not automatically be treated as an invalid value. Older Open Food Facts documentation describes a completeness scale extending to 1.10. The precise scoring logic should be verified against the relevant version of the source system.

**Additional investigation findings:**

A total of 27 records have completeness scores greater than 1.0. The observed values are 1.075, 1.0875 and 1.10.

A sample inspection showed that these records contain identifiable beauty and personal-care products, with several populated attributes, including product names, brands, categories, ingredients and product images.

These values are consistent with the documented Open Food Facts completeness scale, which can extend to 1.10.

**Final cleaning decision:** All observed completeness values will be retained without capping or modification. Values above 1.0 will not be treated as invalid outliers.

**Analytical relevance:** Useful for assessing the completeness of product records and understanding limitations in the dataset. It should not be confused with an independently calculated data quality score or a measure of product quality.

**Source references:**
- Open Food Facts data-field documentation: https://github.com/openfoodfacts/openfoodfacts-server/blob/main/html/data-fields.txt
- Open Food Facts technical discussion on completeness: https://github.com/openfoodfacts/openfoodfacts-server/issues/2325

### Timestamp Fields

The dataset contains timestamp fields in two representations:

- Unix timestamps stored as numeric values.
- ISO 8601 datetime strings containing UTC timezone information.

The following pairs have been identified:

| Numeric field | ISO datetime field | Description |
|---|---|---|
| `created_datetime` | `created_t` | Product record creation time |
| `last_modified_datetime` | `last_modified_t` | Last record modification time |
| `last_updated_datetime` | `last_updated_t` | Last recorded update time |
| `last_image_datetime` | `last_image_t` | Last product image update time |

**Initial classification:** Supporting and low-priority fields.

**Cleaning considerations:** Both representations will be retained in the cleaned source dataset. The ISO datetime fields are preferred for the analytical dataset because they are human-readable and contain UTC timezone information.

The numeric timestamp fields will only be excluded from the analytical dataset after confirming that they contain equivalent information.

The relationship between `last_modified_t` and `last_updated_t` also requires validation before any redundancy decision is made.

### Distinction Between Last Modified and Last Updated Timestamps

The investigation identified that `last_modified_t` and `last_updated_t` are not duplicate fields.

According to the Open Food Facts Product Metadata Schema:

- `last_modified_t` records when primary product information is modified.
- `last_updated_t` records when either primary or secondary product information is modified. Secondary information can include values generated or recalculated by automated processes.

**Investigation findings:**

| Relationship | Records |
|---|---:|
| Both timestamps match | 54,482 |
| Last updated is later | 27,177 |
| Last modified is later | 1 |
| Missing comparison | 1 |

The median time difference is zero days, while the mean difference is approximately 391.37 days. This indicates that a substantial number of records have matching timestamps, but some records have considerably later secondary updates.

**Classification:** Retain both fields as supporting analytical metadata.

**Cleaning decision:** Do not remove either field as redundant. The ISO datetime representations may be excluded from the analytical dataset after retaining the equivalent Unix timestamp fields, subject to the two identified timestamp conversion exceptions.

### Quantity Fields

| Column | Data type | Description | Analytical role | Data quality considerations |
|---|---|---|---|---|
| `quantity` | Object | Original product quantity description, potentially containing numerical values, measurement units and packaging information. | Product size and packaging analysis. | 57.97% missing. Contains inconsistent formatting, multiple measurement types and descriptions without explicit units. |
| `product_quantity` | Float64 | Source-provided numerical product quantity, apparently standardised through unit conversions. | Supporting numerical product-size analysis. | 65.17% missing. Contains zero values and cannot always be reconciled with the original quantity description. |
