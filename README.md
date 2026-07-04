# EdTech Course Analytics: SQL + Python + Power BI

## Overview
An end-to-end data analytics project analyzing ~2,800 Coursera courses to answer 
9 business questions for a hypothetical EdTech startup evaluating its recorded 
lecture offerings. Built as a full pipeline extending a Power BI-only case study 
into a complete SQL + Python + Power BI workflow.

**Dataset:** [Online Courses Dataset](https://www.kaggle.com/datasets/khaledatef1/online-courses) 
(Kaggle) — originally ~10,000 rows spanning Coursera, Future Learn, Udacity, and 
Simplilearn.

## Tech Stack
- **Python (Pandas)** — data cleaning, regex-based text extraction, correlation analysis
- **SQL (SQLite)** — aggregations, CTEs, window functions
- **Power BI** — interactive dashboard, multi-page reporting

## Key Data Challenges & Decisions
1. **Multi-platform schema mismatch:** The source file combined 4 platforms into 
   one 45-column table, each populating a different subset of fields. Scoped 
   analysis to Coursera (2,814 rows) as the only platform with complete, 
   comparable fields for the required questions.
2. **Malformed CSV parsing:** MySQL's import wizard silently misaligned columns 
   on rows with unescaped commas/quotes in free-text fields (65-74% apparent 
   data loss). Resolved by parsing with Pandas (Python engine), which correctly 
   handled the malformed quoting — recovering the "missing" data, with only 6 
   genuinely unparseable rows (0.07%) dropped.
3. **Language-duplicate categories:** Category and sub-category fields contained 
   Spanish/Portuguese duplicates of English values (e.g., "Ciencia de Datos" = 
   "Data Science"). Manually mapped and merged 8 category-level and 4 
   sub-category-level duplicates.
4. **Inconsistent numeric formatting:** Ratings ("4.9stars"), views ("10,438" / 
   "108,885 reviews"), and duration ("Approximately 3 months to complete" / 
   "6 months at 10 hours a week" / "Approx. 23 hours to complete") required 
   custom regex parsing to standardize into usable numeric fields.
5. **Duration standardization assumption:** Per the brief, fixed-schedule courses 
   were converted at 60 hours/month; flexible-schedule courses (no stated pace) 
   were assigned a flat 200 hours. This is a stated assumption, not a fact in 
   the source data.
6. **Multi-instructor bias correction:** Naively ranking "top instructors" by 
   course rating over-counted instructors teaching multiple similar courses. 
   Corrected by exploding multi-instructor fields and ranking by each 
   individual's average rating across their own courses.

## Business Questions Answered
1. Course distribution by category and sub-category
2. Average views by category, sub-category, and language
3. Top 5 most common skills per category
4. Language distribution across the catalog
5. Language preference within the top 5 categories by viewership
6. Subtitle availability vs. viewership
7. Top 3 instructors per category/sub-category (by individual average rating)
8. Course duration vs. viewership correlation
9. Skill variety vs. viewership correlation

## Key Findings
- English represents 96.9% of all courses and dominates viewership even within 
  non-English-native regions' top categories.
- Data Science leads on average engagement (6,546 avg views) despite Business 
  having nearly 2x the course volume — supply and demand aren't aligned here.
- Course duration shows no meaningful correlation with viewership (r ≈ 0.06), 
  either overall or within any individual category.
- Subtitle count and skill variety show weak positive correlations with views 
  (r = 0.20 and r = 0.12 respectively) — likely reflecting that popular courses 
  attract more translation/tagging investment, rather than these factors 
  driving popularity.

## Limitations
- Analysis scoped to Coursera only (2,814 of ~10,000 total rows); findings may 
  not generalize to other platforms.
- ~29% of courses have no recorded skills data, understating true skill-variety 
  patterns.
- A small number of instructor names may have been incorrectly split during 
  multi-instructor parsing (e.g., suffixes like "Esq.").
- Some correlation subgroups (e.g., Health → Animal Health) are based on very 
  small sample sizes (n<10) and should not be treated as reliable trends.

## Files
- `notebook.ipynb` — full Python cleaning and analysis pipeline
- `dashboard.pbix` — Power BI dashboard (2 pages: Category Overview, Correlation Analysis)
- `coursera_final_for_powerbi.csv` — final cleaned dataset
