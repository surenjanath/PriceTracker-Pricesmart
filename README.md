# PriceSmart Products Web Scraper

This is a Python web scraper designed to fetch product data from PriceSmart's API at [https://www.pricesmart.com](https://www.pricesmart.com) and store them in a SQLite database. It utilizes asyncio and aiohttp for asynchronous API calls and SQLAlchemy for database operations.

## About PriceSmart

PriceSmart is a membership-based warehouse club operator in the Caribbean and Central America. This scraper focuses on extracting product information from their Trinidad and Tobago (TT) store, including groceries, electronics, household items, and more.

## MOBILE APP -- > see our [Launch App](https://surenjanath.github.io/PriceTracker-Pricesmart/)

## Features

- **API-Based Scraping**: Uses PriceSmart's internal API for reliable data extraction
- **Asynchronous Processing**: Efficient fetching using asyncio and aiohttp
- **Rate Limiting**: Implements proper rate limiting (1 request per 2 seconds) to be respectful
- **JSON Response Parsing**: Robust JSON parsing for structured data extraction
- **SQLite Database Storage**: Structured storage of product data using SQLAlchemy ORM
- **Error Handling**: Comprehensive error handling with retry logic and connection recovery
- **JSON Response Saving**: Saves raw JSON responses for debugging and verification
- **Data Analysis**: Generates comprehensive analysis reports including brand analysis and pricing statistics
- **Multi-Category Support**: Can scrape multiple product categories
- **Pagination Handling**: Automatically handles pagination to get all available products

## Requirements

- Python 3.7 or higher
- aiohttp
- pandas
- SQLAlchemy
- beautifulsoup4
- lxml
- html5lib

## Installation

1. Clone the repository or download the files
2. Install the required dependencies:
   ```bash
   pip install -r pricesmart_requirements.txt
   ```

## Usage

1. The scraper is pre-configured to scrape PriceSmart products from the Trinidad and Tobago store
2. Run the scraper:
   ```bash
   python pricesmart_scraper.py
   ```
3. The scraper will:
   - Fetch product data from PriceSmart's API with proper rate limiting
   - Parse the JSON responses and extract product information
   - Store results in the SQLite database
   - Generate analysis reports
   - Save JSON responses for debugging

## Configuration

### Categories
You can modify the `categories` list in the main section to scrape different product categories:

```python
categories = ['G10D03', 'G10D04', 'G10D05']  # Add more category codes
```

### Rate Limiting
The scraper implements a 2-second delay between requests to be respectful to the API:
- Built-in rate limiting ensures 1 request per 2 seconds
- Automatic delays between category processing

### Database Settings
- **Database Name**: `PriceSmart_Products_Database.db`
- **Location**: `Database/` folder
- Customize by modifying `Database_Name` and `Location` variables

## Data Structure

The scraper extracts the following data for each product:

- **pid**: Product ID
- **title**: Product title/name
- **price**: Base price
- **thumb_image**: Product thumbnail image URL
- **brand**: Product brand
- **slug**: URL slug
- **skuid**: SKU ID
- **currency**: Currency code (TTD)
- **fractionDigits**: Price decimal places
- **master_sku**: Master SKU reference
- **sold_by_weight_TT**: Whether sold by weight
- **weight_TT**: Weight value
- **weight_uom_description_TT**: Weight unit of measure
- **sign_price_TT**: Sign price
- **price_per_uom_TT**: Price per unit of measure
- **uom_description_TT**: Unit of measure description
- **availability_TT**: Product availability
- **price_TT**: Price in Trinidad and Tobago dollars
- **inventory_TT**: Inventory count
- **promoid_TT**: Promotion ID
- **category**: Product category

## Output Files

- **Database**: `Database/PriceSmart_Products_Database.db` - SQLite database with all scraped product data
- **HTML Reports**: `pricesmart_analysis_report.html` - Generated analysis report
- **Debug Files**: `response_{category}_{start}_{rows}.json` - Raw JSON responses for debugging

## Analysis Features

The generated HTML report includes:

- **Basic Statistics**: Total products, total value, average price
- **Brand Analysis**: Top 5 brands by product count
- **Recent Products**: Sample of scraped products with details
- **Pricing Analysis**: Price distribution and trends

## Technical Details

### API Endpoint
- **URL**: `https://www.pricesmart.com/api/br_discovery/getProductsByKeyword`
- **Method**: POST
- **Content-Type**: application/json

### Request Structure
The scraper sends properly formatted JSON payloads including:
- Category codes
- Pagination parameters
- Authentication keys
- Request metadata

### Error Handling
- Retry logic for connection failures (3 attempts)
- Graceful handling of JSON parsing errors
- Comprehensive logging for debugging
- Rate limiting to prevent API overload

### Database Schema
- Uses SQLAlchemy ORM for data management
- Auto-incrementing primary key
- Automatic timestamp tracking for data freshness
- Unique ID generation for each record
- Duplicate detection and update logic

## Ethical Scraping

This scraper is designed to be respectful to PriceSmart's servers:

- **Rate Limiting**: 2-second delays between requests
- **Proper Headers**: Uses appropriate User-Agent and headers
- **Session Management**: Maintains proper session cookies
- **Error Recovery**: Graceful handling of temporary failures
- **Data Usage**: Intended for research and analysis purposes only

## Contributing

Contributions are welcome! If you find any bugs or have suggestions for improvement, please open an issue or submit a pull request.

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

## Acknowledgements

- This project was inspired by the need to analyze PriceSmart's product offerings and pricing
- Special thanks to the developers of aiohttp, pandas, SQLAlchemy, and other libraries
- Respectful API usage following best practices for data collection

## Disclaimer

This scraper is for educational and research purposes only. Please respect PriceSmart's terms of service and use the data responsibly. The scraper is designed to be respectful to their servers and should not be used for commercial purposes without proper authorization.

This project has recently gained unexpected attention. It was created for personal, educational purposes ONLY.

* **DO NOT ABUSE THIS SCRIPT:** Do not run it excessively or use it for commercial purposes.
* **RESPECT THE WEBSITE:** Scraping places a load on a website's servers. This script includes a 10-second delay between requests to be respectful. Please do not remove it.
* **USE AT YOUR OWN RISK:** The user is solely responsible for their use of this script. I (the author) am not responsible for any misuse, server overloads, IP bans, or any legal action that may result from its use. This project is provided as-is for educational demonstration.




## Analysis Results

<!--START_SECTION:analysis-->
{{analysis_placeholder}}
# PriceSmart Products Analysis Report

## Basic Analysis
- **Total products scraped**: 1200
- **Total value**: $148,059.76
- **Average price**: $123.38

## Database Changes
- **New products added**: 2
- **Existing products updated**: 1198
- **Price changes detected**: 31
- **Stock/availability changes**: 31
- **Discontinued products**: 3

## Top 5 Brands

| Brand | Count |
|-------|-------|
| Member's Selection | 178 |
|  | 157 |
| Swiss | 15 |
| Badia | 14 |
| Kirkland Signature | 12 |

## Recent Products

| Title | Brand | Price (TTD) | Availability |
|-------|-------|-------------|--------------|
| Mr. Brownie Galactic Brownies 40 Units / 25 g / 0.88 oz | Mr. Brownie | $139.95 | true |
| Natnatural Artisan Cranberry & Walnut Toasts and Date & Almond Toasts 2 Units / 160 g / 5.64 oz | Natnatural | $79.95 | true |
| Terra Delyssa Extra Virgin Olive Oil 750 mL / 25.4 oz | Terra Delyssa | $58.95 | true |
| Country Crock Plant Butter with Olive Oil 8 Units / 113.4 g / 4 oz | Country Crock | $99.95 | true |
| POM Peach Passion White Tea 1.4 L / 48 oz | POM | $59.95 | true |
| Member's Selection Freshly Baked Carrot Cake with Cream Cheese-Flavored Frosting 12 to 16 Slices | Member's Selection | $139.95 | true |
| Karibbean Flavours Pineapple and Sorrel Ham Glaze 2 Units / 359 mL / 12 oz | Karibbean Flavours | $28.95 | true |
| Sol-ti Organic Functional Turmeric Shot 12 Units / 59 g / 2.1 oz  | Sol–ti | $299.95 | true |
| Karibbean Flavours Assorted Baking Essences 3 Units / 150 mL / 5.07 oz | Karibbean Flavours | $22.95 | true |
| Fine Choice Fresh Chicken Thighs | Fine Choice | $77.67 | true |

# PriceSmart Price Analysis Report

## Price Change Summary (Last 30 Days)
- **Total price changes**: 1181
- **Price increases**: 568
- **Price decreases**: 561
- **Average increase**: 11.1%
- **Average decrease**: -6.0%

## Recent Price Changes

| Product | Old Price | New Price | Change | % Change | Type |
|---------|-----------|-----------|--------|----------|------|
| Fresh Chicken Wings | $77.92 | $77.67 | $-0.25 | -0.3% | Decrease |
| Fresh Chicken Mixed Parts Tray | $78.92 | $78.62 | $-0.30 | -0.4% | Decrease |
| Fresh Chicken Thighs Boneless Tray | $90.67 | $90.80 | $+0.13 | +0.1% | Increase |
| Fresh Whole Chicken for Frying Bag | $291.46 | $291.29 | $-0.17 | -0.1% | Decrease |
| Frozen Lamb Breast  | $132.00 | $134.37 | $+2.37 | +1.8% | Increase |
| Frozen Sliced Turkey Wings, Bag | $159.46 | $160.60 | $+1.14 | +0.7% | Increase |
| Kahlua Coffee Temptations Praline-Style Chocolates 301 g / 10.06 oz | $0.00 | $134.95 | $+134.95 | +100.0% | New |
| Frozen Sliced Turkey Drumsticks | $121.38 | $122.24 | $+0.86 | +0.7% | Increase |
| Frozen Pork Belly Skin On Sliced Tray  | $92.17 | $91.94 | $-0.23 | -0.2% | Decrease |
| Member's Selection Ready-to-Eat Barbecue Flavored Chicken Wings | $160.96 | $161.25 | $+0.29 | +0.2% | Increase |
| Fresh Beef Striploin Steak Tray | $195.17 | $193.95 | $-1.22 | -0.6% | Decrease |
| Member's Selection Frozen Boneless Pork Loin Roast Tray | $95.31 | $95.20 | $-0.11 | -0.1% | Decrease |
| Frozen Imported Pork Leg Slices | $92.95 | $93.18 | $+0.23 | +0.2% | Increase |
| Fresh Ground Chicken Meat Bag | $311.74 | $311.98 | $+0.24 | +0.1% | Increase |
| Member's Selection Frozen Bone-In Lamb Shoulder Round Tray | $136.70 | $136.89 | $+0.19 | +0.1% | Increase |

## Biggest Price Increases (All Time)

| Product | Old Price | New Price | % Increase |
|---------|-----------|-----------|------------|
| Hunt's Diced Tomatoes 8 Units / 411 g / 14.25 oz | $104.95 | $1999.00 | +1804.7% |
| Fresh Beef Ribeye Steak Vacuum Packed | $246.08 | $2434.41 | +889.3% |
| Tropical Frying Cheese 907 g / 32 oz | $9.70 | $92.95 | +858.2% |
| Member's Selection Premium Carved Cooked Ham with Natural Juices 2 Units / 340 g / 12 oz  | $9.70 | $69.95 | +621.1% |
| Frozen Beef Feet | $97.28 | $599.00 | +515.7% |
| Belgioioso Fresh Mozzarella Cheese Pearls 2 Units / 225 g / 8 oz | $9.70 | $57.95 | +497.4% |
| Belgioioso Fresh Mozzarella Cheese Pearls 2 Units / 225 g / 8 oz | $9.70 | $57.95 | +497.4% |
| Pillsbury Cookie Dough Mix 1.3 kg / 3 lb | $19.70 | $109.95 | +458.1% |
| Garcia Chicken & Pork Smoked Sausage 680 g / 1.5 lb | $9.70 | $44.95 | +363.4% |
| Tropical Frying Cheese 907 g / 32 oz | $19.70 | $89.95 | +356.6% |

## Biggest Price Decreases (All Time)

| Product | Old Price | New Price | % Decrease |
|---------|-----------|-----------|------------|
| Hunt's Diced Tomatoes 8 Units / 411 g / 14.25 oz | $1999.00 | $104.95 | -94.7% |
| Tropical Frying Cheese 907 g / 32 oz | $92.95 | $9.70 | -89.6% |
| Quantum Energy Bars Cookie Dough Flavor with Chocolate Chips and Peanut Butter with Dark Chocolate 16 Units / 48 g / 1.7 oz | $79.70 | $10.70 | -86.6% |
| Member's Selection Premium Carved Cooked Ham with Natural Juices 2 Units / 340 g / 12 oz  | $69.95 | $9.70 | -86.1% |
| Belgioioso Fresh Mozzarella Cheese Pearls 2 Units / 225 g / 8 oz | $57.95 | $9.70 | -83.3% |
| Garcia Chicken & Pork Smoked Sausage 680 g / 1.5 lb | $44.95 | $9.70 | -78.4% |
| Tropical Frying Cheese 907 g / 32 oz | $89.95 | $19.70 | -78.1% |
| Belgioioso Fresh Mozzarella Snack Cheese 18 Units / 28 g / 1 oz | $89.95 | $19.70 | -78.1% |
| Belgioioso Fresh Mozzarella Snack Cheese 18 Units / 28 g / 1 oz | $89.95 | $19.70 | -78.1% |
| Belgioioso Fresh Mozzarella Cheese Pearls 2 Units / 225 g / 8 oz | $59.95 | $14.70 | -75.5% |

## Recently Discontinued Products

| Product | Brand | Last Known Price | Discontinued Date |
|---------|-------|------------------|-------------------|
| Donafe's Egg Free Carrot Cake 10 to 12 Slices | Donafe's | $134.95 | 2026-12-20 |
| Nature's Pride Pigeon Peas 1.8 kg / 4 lb | Nature's Pride | $43.95 | 2026-12-20 |
| Karibbean Flavours Geera Ground Roasted 475 g | Karibbean Flavours | $44.70 | 2026-12-20 |
| Ribena Blackcurrant Juice 12 Units / 250 mL | Ribena | $79.95 | 2026-12-19 |
| Marbella Asian Sushi Roll 10 Units | Marbella | $58.95 | 2026-12-19 |
| EVE Sardines in Soybean Oil 6 Units / 106 g | Eve | $46.95 | 2026-12-19 |
| LUSH Assorted Fruit Drink 24 Units / 200 mL | Lush | $59.95 | 2026-12-18 |
| Cherry Tomato 500 g / 1.1 lb |  | $32.95 | 2026-12-18 |
| Fresh Halloween Pumpkin |  | $119.95 | 2026-12-18 |
| Fresh Cantaloupe Melon |  | $64.95 | 2026-12-18 |

## New Products Added Today

| Product | Brand | Price | Category |
|---------|-------|-------|----------|
| Kahlua Coffee Temptations Praline-Style Chocolates 301 g / 10.06 oz | Kahlua | $134.95 | G10D03 |
| Oikos Pro Protein Yogurt Strawberry and Peach 12 Units / 207 mL / 7 oz | Oikos | $219.95 | G10D03 |
