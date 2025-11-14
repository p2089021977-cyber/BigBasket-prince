📄 README – BigBasket Dataset
📘 Overview

This dataset appears to contain scraped product information from BigBasket, an online grocery platform.
It includes multiple sheets, with the main and most structured sheet named “BigBasket”.

The dataset contains details such as:

Product names

Brand

Price and Discounted Price

Product Images

Quantity

Category and Subcategory

Variants of the same fields repeated for different entries

📂 File Structure
File: BigBasket prince.xlsx
Sheets Included:

BigBasket ✅ (Main sheet)

Sheet1

Sheet2

Sheet3

Sheet4

Sheet5

Only BigBasket sheet contains meaningful structured data.

📊 Columns in “BigBasket” Sheet

The sheet has 36 columns, grouped into repeated sections (possibly from merged outputs of multiple scrapes):

Main Columns:

ProductName

Brand

Price

DiscountPrice

Image_Url

Quantity

Category

SubCategory

Repeated Blocks:

.1 (ProductName.1, Brand.1, Price.1, …)

.2

.3

.4

These represent additional product variations or repeated scraping entries.

🧼 Data Notes

Some price columns contain negative values, likely due to incorrect scraping or calculation offsets.

Image URLs appear valid and hosted on BigBasket’s media server.

Category and SubCategory fields are consistent (e.g., Fruits & Vegetables → Potato, Onion & Tomato).

🛠 Recommended Cleaning Steps

Remove duplicate column blocks (*.1, *.2, etc.) unless needed.

Normalize price values.

Standardize brand and product names.

Validate image URLs.

Filter meaningful entries for analysis or model training.

📦 Potential Use Cases

Price comparison analysis

Grocery trend forecasting

Machine learning (classification, recommendation system)

Product catalog creation

Retail analytics
