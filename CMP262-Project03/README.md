# CMP 262 — Project 3: Web-Scraped Data Analysis

**Instructor: Prof. Amjed Hedhli | Due: Module 10 | Total: 100 points**

## Objective
Build a web scraping pipeline: collect information from at least **five distinct pages on one website**, combine the records into a pandas DataFrame, check and clean the data, and answer **at least four questions** using Python. Use **Seaborn** to visualize the answers to at least two of those questions.

Assignment 9 introduced HTML, Beautiful Soup, and planning. This project carries out a complete collection and analysis. You may reuse your Assignment 9 website plan if it meets these requirements.

## Getting Started
1. Open [the starter repository](https://github.com/ahedhli12/Project_3_Web-Scraped-Data-Analysis).
2. Select **Use this template → Create a new repository** if available; otherwise select **Fork**.
3. Choose your personal GitHub account. Name your repository **LastName-FirstName-CMP262-Project03-Web-Scraping** and set it to **Public**.
4. Clone **your own repository**, then open the entire folder in Visual Studio Code.
5. Install the recommended Python and Jupyter extensions if needed.
6. Open **WebScrapingProject.ipynb** and select your Python kernel.
7. Run its import cell. **If the imports work, no installation is needed.** If a package is missing, follow the optional installation directions in notebook Section 2.
8. Read [Student-Handout.md](Student-Handout.md), then complete every notebook TODO.
9. Complete **AI-Use-Report.md**, even if you did not use AI.
10. Replace the **Student Project Summary** at the end of this README with your own project details.

**Important:** Work in your own repository. Keep the starter instructions and supporting files.

## Requirements
### 1. Choose and document your source
- Choose one website with public HTML data suitable for your questions.
- Identify at least five **different data pages**. Reloading the same page five times does not count. Pagination pages or individual item pages may count if each contributes records.
- In the notebook, record the website name, five exact URLs, collection date, fields, and four research questions.
- Review the site's robots.txt and terms/scraping policy. Record the checked URLs, date, relevant rules, and decision. A missing robots.txt is not automatic permission.
- Use a source you can access appropriately. If blocked or prohibited, choose another source. Do not bypass restrictions or collect private information.

### 2. Build the scraping pipeline
- Use **requests** to retrieve pages and **Beautiful Soup** to find and extract the HTML data.
- Inspect one page first. Explain the tags/classes/IDs you use; selectors depend on your actual website.
- Use a loop to collect records from at least five pages, with a pause between requests and a timeout.
- Track which pages succeeded and how many records each contributed. Retain a **source_url** for each record.
- Save **data/raw_data.csv** and **data/page_log.csv**. The log must show at least five successfully scraped pages with records. Report failures honestly and replace failed pages if necessary.
- A downloaded ready-made CSV or the small handout example does not fulfill the scraping requirement.

### Saving directions
The notebook includes commented, runnable saving cells: **Section 5** saves the raw data and page log, **Section 6** explains reloading your CSV, and **Section 7** saves a separate cleaned copy.

### 3. Explore and clean
- Display the dataset's size, columns, data types, missing values, and duplicate checks.
- Convert numeric or date text as needed. Explain how you handle missing values, duplicate records, and inconsistent text.
- Do not delete valid repeated observations automatically. Decide what identifies a duplicate in your dataset.
- If no cleaning is needed, show the checks and explain why.
- Save **cleaned-data/cleaned_data.csv** without a pandas index.

### 4. Answer four questions
For **each** question, include:
1. A Markdown question and explanation of your approach.
2. Python calculations with visible, clearly labeled output.
3. A short Markdown conclusion using the actual result.

At least **two different questions** must also have a **Seaborn plot**. Every required plot must have:
- A title stating the conclusion, such as “Category A has the highest average price,” supported by your results.
- Clear axis labels and units where relevant.
- Data labels or useful numeric annotations, plus readable styling.
- A saved PNG in **charts/**. Save at least **two plots**.

Matplotlib may format or save Seaborn figures, but the required plots must be created with Seaborn. Do not use hard-coded answers or unsupported claims.

### 5. Explain and verify
- Use Markdown headings to organize the notebook and explain your work.
- Comment Python code so the reader understands the important steps.
- End with an overall conclusion, limitations, and source acknowledgment.
- Update the README summary and complete the AI-use report.
- Restart the kernel, select **Run All**, fix errors, and save the notebook **with outputs**. Requests may fetch the website again; use your saved CSVs while developing analysis to avoid unnecessary traffic. The final notebook must retain a working collection pipeline.

## Repository Files
| File or folder | Purpose |
|---|---|
| `WebScrapingProject.ipynb` | Student notebook: source plan, collection, cleaning, analysis, and conclusions |
| `README.md` | Instructions, file guide, and your completed project summary |
| `Student-Handout.md` | Simple explanations and small examples |
| `RUBRIC.md` | 100-point rubric based on the supplied project rubric |
| `AI-Use-Report.md` | Your AI-use reflection |
| `requirements.txt` | Python packages needed for the project |
| `data/` | Raw scraped CSV and page collection log |
| `cleaned-data/` | Cleaned CSV used for analysis |
| `charts/` | At least two saved Seaborn plots |
| `.github/` | Friendly tutoring instructions for Copilot |
| `.vscode/` | Editor settings and recommended extensions |

The empty folders contain `.gitkeep` files so GitHub retains them. Add your own CSVs and PNGs; placeholders are not completed work.

## Rubric — 100 Points
| Criterion | Points |
|---|---:|
| Project repository located on GitHub | 10 |
| Repository contains required files | 10 |
| Analysis demonstrates acquired skills | 40 |
| Study conclusions are clearly stated | 10 |
| Plot design strategies considered | 10 |
| Analysis is organized | 10 |
| Analysis is documented | 10 |
| **Total** | **100** |

See [RUBRIC.md](RUBRIC.md) for what each category checks.

## Saving and Submitting
Your repository must contain the completed notebook with outputs, updated README, AI-use report, raw CSV, page log, cleaned CSV, and at least two chart PNGs. Keep all starter support files.

```bash
git status
git add .
git commit -m "Complete Project 3 web-scraped data analysis"
git push
```

Open GitHub and confirm the latest files and notebook outputs appear. **Submit your public GitHub repository link in Blackboard Ultra by Module 10.** Uploading to GitHub alone does not count as submitting the project.

## Student Project Summary
Complete this section without removing the assignment instructions above.

- **Student name:** Omkar Namjoshi

- **Project title and website:** *What Drives Listed Book Prices? A Category-and-Rating Analysis of books.toscrape.com* — data collected from **Books to Scrape** (https://books.toscrape.com), the public web-scraping sandbox published at https://toscrape.com.

- **What I collected and when:** On **2026-12-08** I collected **303 book listings** from **19 distinct page URLs** covering **10 categories** (Travel, Mystery, Historical Fiction, Classics, Poetry, Childrens, Food and Drink, Romance, Young Adult, Fantasy). For each category I requested the index page plus every pagination page needed to cover all of its books, so coverage is complete within each category — the notebook verifies this in code by comparing each category's own "N results" count against the records actually collected (all ten matched). Seven fields were captured per listing: `title`, `category`, `price_text`, `rating_text`, `availability_text`, `book_url` and `source_url`. All 19 pages returned HTTP 200 and contributed records; there were **no failures and no missing values**. Collection used `requests` + Beautiful Soup with a descriptive `User-Agent`, a 20-second timeout and a 1-second pause between requests. I checked https://books.toscrape.com/robots.txt on 2026-12-08 — it returns **HTTP 404**, so no `Disallow` rule is published — and then relied on the operator's own statement at https://toscrape.com that this host is a scraping sandbox built for learners; Section 2 of the notebook records both checks in full.

- **My four questions:**
  1. Which of the collected book categories has the highest average listed price, and how large is the gap between the most and least expensive category?
  2. Do higher-rated books cost more — is there a relationship between a book's star rating (1–5) and its listed price?
  3. How are listed prices distributed — median, spread and range — and what share of books is listed under £20?
  4. Which category has the largest share of well-rated books (4–5 stars), and how does that compare with the sample overall?

- **Main findings:**
  1. **Category barely moves price.** Average price runs from **£39.79 (Travel, n=11)** to **£31.41 (Food and Drink, n=30)** — a spread of only **£8.38**. The top two are **£0.20** apart, and mean and median disagree about the leader (Fantasy's median of £43.58 is the highest), so the honest result is a narrow £31–£40 band rather than a clear winner.
  2. **Star rating does not predict price.** Mean price by rating spans only **£32.88–£36.31** against a **£14.40** standard deviation, the **Pearson correlation is r = −0.016**, and the pattern is not monotonic — 5-star books are the *cheapest* group.
  3. **Prices are near-uniform.** Mean **£34.97** and median **£35.01** sit 4 pence apart, the IQR is **£23.82** across a £10.00–£59.99 range, and the five £10 bands hold 57 / 69 / 59 / 56 / 62 books — no peak anywhere. **18.8%** of listings are under £20 and **58.4%** are £30 or more.
  4. **Rating shares differ far more than prices do.** The well-rated (4–5★) share runs from **63.2% (Poetry, 12 of 19)** down to **21.1% (Classics, 4 of 19)** against **39.6%** overall — a 42-point spread — and average rating ranks the categories in the same order.

  Taken together, price on this site is effectively independent of category, of rating, and of any central tendency. **Important limitation:** the site states that its prices and ratings were randomly assigned and have no real meaning, so these are correct descriptions of the collected sample but are **not** findings about real books. My 10 categories are also 10 of the site's 50, so nothing here generalises to the whole catalogue.

- **My output files:** I kept the filenames the starter expects and added one extra chart.
  | File | Contents |
  |---|---|
  | `data/raw_data.csv` | 303 rows × 7 columns, exactly as scraped (prices still `£45.17`, ratings still `Two`) |
  | `data/page_log.csv` | One row per requested page: `source_url`, `status`, `http_status`, `records_extracted`, `error` — 19 rows, all `success` |
  | `cleaned-data/cleaned_data.csv` | 303 rows × 10 columns: the seven raw fields plus `price_gbp` (float), `rating_stars` (int 1–5) and `in_stock` (bool). The `well_rated` flag is derived in Section 11 for Question 4 and is not part of the saved file. |
  | `charts/question1.png` | Q1 — Seaborn bar plot, mean price by category |
  | `charts/question2.png` | Q2 — Seaborn bar plot with 95% confidence intervals, mean price by star rating |
  | `charts/question3.png` | Q3 — Seaborn histogram of the price distribution (**a third plot**; only two are required) |

  Question 4 is answered with a labelled summary table rather than a chart, because its result is a ten-row ranking with two measures per row.

- **How to run my notebook:**
  1. Open this repository folder in VS Code (not a parent folder) — the notebook uses relative paths such as `data/raw_data.csv`.
  2. Select a Python 3.11+ kernel and run the import cell in Section 2. If anything is missing, run `%pip install -r requirements.txt` in a temporary cell and restart the kernel.
  3. **Restart Kernel → Run All.** The whole notebook takes about **40 seconds**, most of it the deliberate 1-second pause between the 19 requests. It re-scrapes the live site and rewrites all three CSVs and all three PNGs.
  4. **Site-specific notes and limitations.** The notebook needs an internet connection, since Section 4 fetches live pages. If books.toscrape.com is unreachable, the loop records the failure in `page_log.csv` and the later cells will stop at the "No records collected" check in Section 5 — rerun when the site is reachable, or set `raw_df = pd.read_csv("data/raw_data.csv")` in Section 6 to work from the saved copy without re-scraping. If the site ever changes its markup, the selectors documented in Section 2 (`article.product_pod`, `p.price_color`, the `star-rating` class, `h3 a[title]`) would need reinspecting. Prices are shown in pounds sterling and the ratings come from the card's CSS class, not its text. **No credentials, API keys or logins of any kind are needed or used** — every page is public.
