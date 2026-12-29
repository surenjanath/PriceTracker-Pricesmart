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
- **Total value**: $149,601.01
- **Average price**: $124.67

## Database Changes
- **New products added**: 0
- **Existing products updated**: 1200
- **Price changes detected**: 23
- **Stock/availability changes**: 25
- **Discontinued products**: 3

## Top 5 Brands

| Brand | Count |
|-------|-------|
| Member's Selection | 179 |
|  | 163 |
| Swiss | 15 |
| Badia | 14 |
| Kirkland Signature | 12 |

## Recent Products

| Title | Brand | Price (TTD) | Availability |
|-------|-------|-------------|--------------|
| Member's Selection Frozen Boneless Salmon Portions with Skin 680 g / 1.5 lb | Member's Selection | $177.95 | true |
| Breakstone's Cottage Cheese 680 g / 1.5 lb | Breakstone's | $49.95 | true |
| Member's Selection Tuna in Water 6 Units / 136 g / 6 oz | Member's Selection | $65.95 | true |
| Member's Selection Cold Extracted Extra Virgin Olive Oil 2 L | Member's Selection | $149.95 | true |
| Rastelli’s Ribeye Steak 2 Units / 225 g / 8 oz | Rastelli's | $124.95 | true |
| Fresh Eggs 30 Units |  | $59.95 | true |
| Member's Selection Shredded Mozzarella Cheese 2 Units / 680 g / 1.5 lb | Member's Selection | $96.95 | true |
| Cherry 453 g / 1 lb |  | $84.95 | true |
| McCain Supercrisps Fries 2 kg / 4.4 lb | McCain | $69.95 | true |
| Member's Selection Sparkling Fruit-Flavored Water Zero Sugar 24 Units / 503 mL / 17 oz | Member's Selection | $156.95 | true |

# PriceSmart Price Analysis Report

## Price Change Summary (Last 30 Days)
- **Total price changes**: 1177
- **Price increases**: 593
- **Price decreases**: 542
- **Average increase**: 12.4%
- **Average decrease**: -7.1%

## Recent Price Changes

| Product | Old Price | New Price | Change | % Change | Type |
|---------|-----------|-----------|--------|----------|------|
| Bauducco Chocolate-Covered Ginger Cookies 340 g / 12 oz | $49.70 | $24.70 | $-25.00 | -50.3% | Decrease |
| Stahl Meyer Whole Smoked Frozen Turkey Thigh | $72.83 | $72.95 | $+0.12 | +0.2% | Increase |
| Basilur Winter Festival Black Tea in Collectible Christmas Tin / 75 g / 2.65 oz | $89.95 | $59.70 | $-30.25 | -33.6% | Decrease |
| Chilled Boneless Beef Eye of Round Steak Tray Pack | $186.50 | $186.77 | $+0.27 | +0.1% | Increase |
| Green pepper | $49.05 | $45.62 | $-3.43 | -7.0% | Decrease |
| Frozen Skinless Boneless Beef Shoulder Clod Steaks Tray | $118.98 | $118.79 | $-0.19 | -0.2% | Decrease |
| Member's Selection Frozen Bone-In Lamb Stew Bag | $98.21 | $98.35 | $+0.14 | +0.1% | Increase |
| Frozen Imported Pork Leg Slices | $93.42 | $84.26 | $-9.16 | -9.8% | Decrease |
| Papaya | $35.98 | $35.89 | $-0.09 | -0.3% | Decrease |
| Charles Chocolates Jordan Almonds 1 kg  | $76.95 | $49.70 | $-27.25 | -35.4% | Decrease |
| Suzy's Rum Raisin Cheesecake with Caramel and Walnuts 12 Slices | $148.70 | $131.70 | $-17.00 | -11.4% | Decrease |
| Iceberg Lettuce Unit | $24.95 | $26.95 | $+2.00 | +8.0% | Increase |
| Member’s Selection Canola Oil 2 Units / 2.84 L / 96 oz | $194.95 | $189.95 | $-5.00 | -2.6% | Decrease |
| Member's Selection Frozen Skin On Boneless Trout Fillet Vacuum Packaged Bag | $199.32 | $198.90 | $-0.42 | -0.2% | Decrease |
| Basilur Festive Delight Black Tea in Collectible Christmas Tin / 75 g / 2.65 oz | $89.95 | $59.70 | $-30.25 | -33.6% | Decrease |

## Biggest Price Increases (All Time)

| Product | Old Price | New Price | % Increase |
|---------|-----------|-----------|------------|
| Hunt's Diced Tomatoes 8 Units / 411 g / 14.25 oz | $104.95 | $1999.00 | +1804.7% |
| Cultured Cravings Coconut Yogurt 12 Units / 150 g / 5.3 oz | $19.70 | $229.95 | +1067.3% |
| Fresh Beef Ribeye Steak Vacuum Packed | $246.08 | $2434.41 | +889.3% |
| Tropical Frying Cheese 907 g / 32 oz | $9.70 | $92.95 | +858.2% |
| Member's Selection Premium Carved Cooked Ham with Natural Juices 2 Units / 340 g / 12 oz  | $9.70 | $69.95 | +621.1% |
| Frozen Beef Feet | $97.28 | $599.00 | +515.7% |
| Belgioioso Fresh Mozzarella Cheese Pearls 2 Units / 225 g / 8 oz | $9.70 | $57.95 | +497.4% |
| Belgioioso Fresh Mozzarella Cheese Pearls 2 Units / 225 g / 8 oz | $9.70 | $57.95 | +497.4% |
| Pillsbury Cookie Dough Mix 1.3 kg / 3 lb | $19.70 | $109.95 | +458.1% |
| Garcia Chicken & Pork Smoked Sausage 680 g / 1.5 lb | $9.70 | $44.95 | +363.4% |

## Biggest Price Decreases (All Time)

| Product | Old Price | New Price | % Decrease |
|---------|-----------|-----------|------------|
| Hunt's Diced Tomatoes 8 Units / 411 g / 14.25 oz | $1999.00 | $104.95 | -94.7% |
| Cultured Cravings Coconut Yogurt 12 Units / 150 g / 5.3 oz | $229.95 | $19.70 | -91.4% |
| Tropical Frying Cheese 907 g / 32 oz | $92.95 | $9.70 | -89.6% |
| Quantum Energy Bars Cookie Dough Flavor with Chocolate Chips and Peanut Butter with Dark Chocolate 16 Units / 48 g / 1.7 oz | $79.70 | $10.70 | -86.6% |
| Member's Selection Premium Carved Cooked Ham with Natural Juices 2 Units / 340 g / 12 oz  | $69.95 | $9.70 | -86.1% |
| Belgioioso Fresh Mozzarella Cheese Pearls 2 Units / 225 g / 8 oz | $57.95 | $9.70 | -83.3% |
| Garcia Chicken & Pork Smoked Sausage 680 g / 1.5 lb | $44.95 | $9.70 | -78.4% |
| Tropical Frying Cheese 907 g / 32 oz | $89.95 | $19.70 | -78.1% |
| Belgioioso Fresh Mozzarella Snack Cheese 18 Units / 28 g / 1 oz | $89.95 | $19.70 | -78.1% |
| Belgioioso Fresh Mozzarella Snack Cheese 18 Units / 28 g / 1 oz | $89.95 | $19.70 | -78.1% |

## Recently Discontinued Products

| Product | Brand | Last Known Price | Discontinued Date |
|---------|-------|------------------|-------------------|
| Stauffers Snaps Crispy Pumpkin Flavor Cookies with Spices 397 g / 14 oz | Stauffers | $44.70 | 2026-12-28 |
| Dare Maple Leaf Cream Cookies 2 Units / 300 g / 10.5 oz | Dare | $64.95 | 2026-12-28 |
| Kawan Flaky Paratha 25 Units | Kawan | $99.95 | 2026-12-28 |
| Oreo Golden Vanilla Flavor Cookies 2 Units / 432 g | Oreo | $44.95 | 2026-12-27 |
| Club Social Cheese Flavor Crackers 3 Units / 216 g | Club Social | $44.95 | 2026-12-25 |
| Nature Valley Strawberry Wafer Bars with Oat Butter 20 Units 36 g / 1.3 oz | Nature Valley | $99.70 | 2026-12-24 |
| Dare Real Fruit Superfruit Gummies 18 Units / 55 g | Dare | $88.70 | 2026-12-23 |
| Sunberry Farms Organic Guava Nectar Juice - Gluten Free 3.78 L / 128 oz | Sunberry Farms | $88.95 | 2026-12-23 |
| Guapa Frozen Pigeons Peas 908 g / 2 lb | Guapa | $59.95 | 2026-12-23 |
| Nilo Coconut Water 12 Units / 320 mL / 10.82 oz | Nilo | $109.95 | 2026-12-23 |

## New Products Added Today
No new products added today.
