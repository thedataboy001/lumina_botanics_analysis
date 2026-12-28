# Clean Beauty Market & Ingredient Intelligence

An end-to-end data analysis project that cleans, assesses and models the **Open Beauty Facts** product catalogue to support product strategy for **Lumina Botanics**, a fictional clean skincare and personal-care brand.

The project uses **Python (pandas)** for data understanding and cleaning, and **Power BI** for the analytical model and dashboard.

> **Project status:** Data understanding and cleaning are well advanced and fully documented. Category, brand, completeness, timestamp and quantity fields have been assessed. Ingredient, label, packaging and country analysis, and the Power BI dashboard, are in progress.

---

## 1. Business Context

Lumina Botanics is preparing to launch a new line of eco-conscious, hypoallergenic facial moisturisers and cleansers across Europe and North America. Before committing R&D budget, the Head of Product Development & Sustainability wants to understand:

- how competing brands formulate their products,
- which sustainability labels they use,
- and where gaps exist in the market.

Commercial market-intelligence feeds are expensive, so the analysis uses Open Beauty Facts, a free crowdsourced database of over 80,000 cosmetic and personal-care products.

## 2. Business Questions

| # | Theme | Question | Key fields |
|---|---|---|---|
| 1 | Market saturation & category gaps | Which skincare and personal-care categories have the most products, and which niches look underserved? | `categories_en`, `categories_tags`, `main_category_en` |
| 2 | Ingredient & allergen trends | Among facial skincare products, what are the most common base ingredients? How often do common irritants or controversial additives (parabens, sulfates, fragrance/parfum, silicones) appear across major brands? | `ingredients_text`, `ingredients_tags`, `brands_en` |
| 3 | Sustainability & packaging claims | What share of products carry eco-friendly or ethical labels (organic, cruelty-free, vegan)? Which packaging materials dominate, and how does this vary by country? | `labels_tags`, `packaging_tags`, `countries_tags` |
| 4 | Data completeness audit | Which attributes are most reliable, and how should missing data be handled when benchmarking competitors? | All fields, `completeness` |

## 3. Dataset

| Attribute | Value |
|---|---|
| Source | [Open Beauty Facts](https://world.openbeautyfacts.org/data) (crowdsourced) |
| Raw file | `data/raw/open_beauty_facts.csv` |
| Raw records | 81,669 |
| Raw columns | 191 |
| Working records | 81,661 (after separating 8 anomalous header-area records) |
| Working columns | 136 after removing 55 completely empty columns |
| Unique product codes | 81,661 (no duplicates, none missing) |

Open Beauty Facts shares its database structure with Open Food Facts, so it contains many food-oriented fields (for example nutrients per 100 g). These are almost entirely empty for beauty products and are documented but excluded from analysis.

## 4. Repository Structure

```
lumina_botanics_analysis/
├── README.md
├── Case Study Brief Clean Beauty Marke.txt   # Original business brief
├── data/
│   ├── raw/
│   │   └── open_beauty_facts.csv             # Untouched source extract
│   └── processed/
│       ├── open_beauty_cleaned_products.csv  # Full cleaned dataset (81,661 × 140)
│       ├── cleaned_products.csv              # Analytical subset (81,661 × 41)
│       ├── product_categories.csv            # Product–category bridge table (71,715 rows)
│       ├── metadata_records.csv              # The 8 anomalous records, kept for traceability
│       └── quantity_review.csv               # Quantity values that are missing or need review
├── notebooks/
│   ├── 01_data_understanding.ipynb           # Structural investigation of the raw file
│   └── data_cleaning.ipynb                   # Cleaning, validation and output generation
├── documentation/
│   ├── data_dictionary.md                    # Field definitions and classifications
│   ├── data_quality_report.md                # Detailed data quality investigations
│   ├── cleaning_log.md                       # Record of each cleaning operation
│   ├── project_charter.md                    # (to be completed)
│   ├── findings_and_insights.md              # (to be completed)
│   └── limitations.md                        # (to be completed)
└── powerbi/
    └── Clean Beauty Market & Ingredient Intelligence.pbix
```

## 5. Methodology

### 5.1 Data understanding (`01_data_understanding.ipynb`)

- Profiled the raw file's shape, data types and field counts per physical line.
- Found that the first eight records were structurally anomalous: four had 166 fields instead of 191 and looked misaligned, and four had values only in the `url` column.
- Confirmed that standard product records start at index 8.

### 5.2 Data cleaning and validation (`data_cleaning.ipynb`)

| Step | What was done |
|---|---|
| Structural cleaning | Separated the 8 anomalous records into `metadata_records.csv` instead of deleting them. |
| Duplicate checks | Checked for fully duplicated rows and duplicate product codes (none found). |
| Missing-value standardisation | Converted empty and whitespace-only strings to `NaN`. |
| Empty column removal | Removed 55 columns with 100% missing values; the raw file is kept unchanged. |
| Missingness assessment | Grouped all columns by level of missingness and assessed the key analytical attributes. |
| Completeness score validation | Confirmed that scores above 1.0 (up to 1.10) are valid on the source's scale and kept them. |
| Timestamp review | Paired the Unix and ISO timestamp fields and showed that `last_modified` and `last_updated` measure different things. |
| Brand consistency | Compared `brands_en` with `brands_tags`; 99.98% of brand associations match after Unicode-aware normalisation. |
| Category consistency | Compared the display and tag category fields, assessed language prefixes, and tested whether `main_category_en` works as a parent category. |
| Category bridge table | Split multi-value categories into a product–category table and removed 10 duplicate associations. |
| Uncategorised products | Measured how many uncategorised products have product names and ingredient lists, and explored product-name keywords as extra classification evidence. |
| Quantity assessment | Compared `quantity` with `product_quantity`, identified unit-conversion differences, and flagged records for review. |

Every operation is recorded in [`cleaning_log.md`](documentation/cleaning_log.md), and the supporting evidence is in [`data_quality_report.md`](documentation/data_quality_report.md).

### 5.3 Guiding principles

- **Preserve, don't overwrite.** Source values are never replaced. Standardised values go in new columns, and excluded records are kept in separate files.
- **No imputation.** Missing categories, brands or ingredients are never inferred.
- **Analysis-specific populations.** Each analysis uses the products that actually have the attributes it needs, instead of one heavily filtered dataset.
- **State the denominator.** Every percentage says whether it is based on the whole catalogue or only on products with the relevant information.

## 6. Key Data Quality Findings

### Attribute availability (81,661 products)

| Attribute | Available | Missing |
|---|---:|---:|
| Product name | 66.25% | 33.75% |
| Brand | 55.45% | 44.55% |
| Quantity | 42.03% | 57.97% |
| Categories | 39.71% | 60.29% |
| Ingredients text | ≈30% | ≈70% |

### Headline findings

- **Sparse data:** 149 of the original 191 columns are at least 90% missing.
- **Reliable identifiers:** product codes are complete and unique.
- **Brand fields are consistent:** the display and tag values agree for 99.98% of brand associations after normalisation. A placeholder value, `xx:null`, is treated as missing.
- **The category taxonomy is multilingual and mixes levels:** only 24.75% of category associations are language-prefixed, but they make up 56.05% of distinct category values. Categories range from platform labels (`open-beauty-facts`) to specific products (`Roll-on deodorants`).
- **`main_category_en` is not a reliable parent category:** for broad categories such as Face, Makeup and Perfumes, the most common main category covers less than 15% of products. `categories_en` is therefore the primary category source.
- **Uncategorised products aren't always unusable:** 55.73% of uncategorised products have a product name, and 17.60% have both a name and an ingredient list.
- **Quantity fields are hard to reconcile:** among products where both quantity fields are populated, 3,962 values differ because of unit conversions, count-based quantities or ambiguous descriptions.

## 7. Interpreting the Data

1. **Scan counts and popularity tags are not sales.** They reflect app usage, not market share or purchase volume.
2. **Labels are claims, not verified certifications.** For example, a `vegan` or `organic` tag records what was entered, not an audited status.
3. **Missing does not mean absent.** A missing ingredient or label usually means it wasn't recorded, not that the product lacks it.
4. **Category counts overlap.** A product can belong to several categories, so category totals add up to more than the number of products.
5. **Product codes are text.** They must stay as strings to keep leading zeros.
6. **Crowdsourced data is uneven.** Coverage varies by country, language and contributor activity.

## 8. Outputs

| File | Description | Intended use |
|---|---|---|
| `open_beauty_cleaned_products.csv` | Full cleaned dataset with standardised quantity columns | Traceability and further investigation |
| `cleaned_products.csv` | 41 columns selected for analysis | Main fact table for Power BI |
| `product_categories.csv` | One row per product–category pair (`code`, `category`) | Bridge table for many-to-many category analysis |
| `metadata_records.csv` | The 8 anomalous source records | Audit trail |
| `quantity_review.csv` | Products whose quantity is missing or needs review | Quantity standardisation work |

## 9. Tools

- **Python 3** in Jupyter notebooks
  - `pandas`, `numpy`, `matplotlib`
  - `re`, `unicodedata`, `csv`, `collections`, from the standard library
- **Power BI Desktop** for data modelling and dashboard design
- **Markdown** for project documentation

## 10. Reproducing the Analysis

1. Download the Open Beauty Facts CSV export from <https://world.openbeautyfacts.org/data> and save it as `data/raw/open_beauty_facts.csv`.
2. Install the dependencies:
   ```bash
   pip install pandas numpy matplotlib jupyter
   ```
3. Run `notebooks/01_data_understanding.ipynb`, then `notebooks/data_cleaning.ipynb`. The cleaning notebook writes all files in `data/processed/`.
4. Open `powerbi/Clean Beauty Market & Ingredient Intelligence.pbix` in Power BI Desktop and refresh the data source paths if needed.

> Open Beauty Facts is updated continuously. A newer export will give slightly different record counts from those reported here.

## 11. Documentation

| Document | Contents |
|---|---|
| [Data Dictionary](documentation/data_dictionary.md) | Definitions, data types and Retain / Investigate / Exclude classifications for each field group, plus detailed field profiles |
| [Data Quality Report](documentation/data_quality_report.md) | Investigations of record structure, missingness, completeness, brands, categories and quantities |
| [Cleaning Log](documentation/cleaning_log.md) | Record of each cleaning operation, with its reason and result |
| [Project Charter](documentation/project_charter.md) | *To be completed* |
| [Findings & Insights](documentation/findings_and_insights.md) | *To be completed* |
| [Limitations](documentation/limitations.md) | *To be completed* |

## 12. Next Steps

- [ ] Build an analytical category and subcategory hierarchy for reporting.
- [ ] Refine product-name keyword matching with word boundaries and multilingual terms.
- [ ] Parse `ingredients_text` and `ingredients_tags` and flag target ingredients (parabens, sulfates, fragrance/parfum, silicones).
- [ ] Standardise `labels_tags` into sustainability and ethical claim groups.
- [ ] Classify `packaging_tags` into material groups (plastic, glass, aluminium, paper/cardboard).
- [ ] Analyse labels and packaging by country using `countries_tags`.
- [ ] Complete the Power BI data model and dashboard.
- [ ] Write up findings, limitations and recommendations for Lumina Botanics.

## 13. Data Source & Licence

Product data comes from **Open Beauty Facts**, a collaborative open database. The database is available under the [Open Database License (ODbL)](https://opendatacommons.org/licenses/odbl/1-0/). Individual contents are under the Database Contents License, and product images are under Creative Commons Attribution-ShareAlike. Any reuse of the data should credit Open Beauty Facts and its contributors.

*Lumina Botanics is a fictional company created for this case study.*
