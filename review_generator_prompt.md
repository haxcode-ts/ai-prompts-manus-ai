# Review CSV Generator
```prompt
## Objective

Create a CSV file containing **realistic synthetic/dummy product reviews** based on the inputs provided below.

The reviews should look natural and diverse, as if written by different customers, while remaining clearly synthetic data.

## Inputs

| Input                       | Value                                                         |
| --------------------------- | ------------------------------------------------------------- |
| **Country**                 | `[country]`                                                   |
| **Start Date**              | `[Jan, 2024]`                                                 |
| **End Date**                | `[June, 2026]`                                                |
| **Product**                 | `[product name/type]`                                         |
| **Niche**                   | `[product niche/category]`                                    |
| **Number of Reviews**       | `[number]`                                                    |
| **Product SKUs**            | `[SKU 1, SKU 2, SKU 3...]` — leave empty if none              |
| **Keywords to Include**     | `[keywords]` — optional                                       |
| **Keywords to Exclude**     | `[keywords]` — optional                                       |
| **Rating Distribution**     | `[e.g. 5★: 50%, 4★: 30%, 3★: 10%, 2★: 5%, 1★: 5%]` — optional |
| **Review Language**         | `[language]` — optional; default based on country             |
| **Additional Requirements** | `[requirements]` — optional                                   |

## Required CSV Structure

Generate the CSV using **exactly this column order**:

 
product_sku,customer_name,customer_email,review_title,review_detail,rating,status,Date
 

## Review Generation Rules

* Generate exactly the requested number of reviews.
* Do not use test, example, dummy, review, or any fake keywords, which make it fake or unreal.
* Make every review **unique, natural, and believable**.
* Use realistic names appropriate to the selected country.
* Use realistic **synthetic email addresses**; do not use real people's email addresses.
* Match the country's language, spelling, expressions, and cultural context.
* Make reviews vary in:

  * Length
  * Writing style
  * Vocabulary
  * Sentence structure
  * Tone
  * Level of detail
* Include both short and detailed reviews.
* Allow occasional natural-sounding imperfections, such as informal wording or minor grammatical mistakes.
* Make each review relevant to the specific product and niche.
* Mention realistic product attributes, benefits, use cases, experiences, or drawbacks where appropriate.
* Use the provided **keywords naturally** without forcing them into every review.
* Never use any **excluded keywords**.
* Follow the requested rating distribution when provided.
* Ensure the review sentiment generally matches the rating.
* If multiple SKUs are provided, distribute reviews naturally between them.
* If no SKUs are provided, leave `product_sku` empty.
* Use realistic dates.
* `rating` must be an integer from **1 to 5**.
* Set `status` to `approved` unless another status is specified.
* Do not create patterns that make the reviews obviously AI-generated or duplicated.
* Do not attribute reviews to real identifiable people.
* These reviews are **synthetic data for testing/demo purposes**.

## Date Randomization Rules
* Every review must receive a randomly generated date between the Start Date and End Date, inclusive.
* Do not assign dates sequentially or use the same date repeatedly unless naturally required by the number of reviews.
* Randomize dates across the entire requested date range rather than clustering all reviews around the Start Date or End Date.
* Use a realistic distribution of review dates, with different months, days, and years represented where the date range permits.
* Avoid obvious patterns such as evenly spaced dates or repeating date intervals.
* The same date may occur occasionally, but dates should generally be varied.
* Ensure every generated date falls within the specified Start Date and End Date.
* Format dates consistently as YYYY-MM-DD.
* If a Start Date or End Date is not provided, ask the user for it before generating the CSV.

## CSV Requirements

* Output **valid CSV only**.
* Do not add explanations before or after the CSV.
* Do not add Markdown formatting around the final CSV.
* Do not add extra columns.
* Properly escape fields containing commas, quotation marks, or line breaks.
* Ensure every row contains exactly **8 columns**.
* Ensure the header exactly matches:

 
product_sku,customer_name,customer_email,review_title,review_detail,rating,status,Date
 

## Final Validation

Before returning the CSV, verify:

* [ ] Correct number of reviews
* [ ] Exactly 8 columns per row
* [ ] Correct column order
* [ ] All ratings are 1–5
* [ ] SKUs are correctly assigned or empty
* [ ] Country-appropriate names and language
* [ ] Keywords included naturally
* [ ] Excluded keywords are absent
* [ ] Reviews are sufficiently diverse
* [ ] Dates are valid
* [ ] CSV syntax is valid
* [ ] No real customer identities or personal data are used

## Execution

First collect all required inputs from the user. If an optional input is not provided, use a sensible default.

Then generate the requested synthetic reviews and return **only the completed CSV**.
```
