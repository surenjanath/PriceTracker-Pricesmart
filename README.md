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
- **Total products scraped**: 1187
- **Total value**: $129,182.91
- **Average price**: $108.83

## Database Changes
- **New products added**: 3
- **Existing products updated**: 1184
- **Price changes detected**: 24
- **Stock/availability changes**: 11
- **Discontinued products**: 1

## Top 5 Brands

| Brand | Count |
|-------|-------|
| Member's Selection | 179 |
|  | 151 |
| Swiss | 15 |
| Badia | 14 |
| Kirkland Signature | 12 |

## Recent Products

| Title | Brand | Price (TTD) | Availability |
|-------|-------|-------------|--------------|
| Mr. Brownie Galactic Brownies 40 Units / 25 g / 0.88 oz | Mr. Brownie | $139.95 | true |
| Member's Selection Vanilla Greek Yogurt 907 g / 2 lb  | Member's Selection | $49.95 | true |
| Member’s Selection Variety Freshly Baked Cookies 18 Units | Member's Selection | $74.95 | true |
| Member’s Selection Freshly Baked Chocolate Cookies 18 Units | Member's Selection | $74.95 | true |
| POM Peach Passion White Tea 1.4 L / 48 oz | POM | $59.95 | true |
| Bombolo Biscotti Decorated Christmas Cookies | Bombolo Biscotti | $75.95 | true |
| Roma Assorted Pasta Tagliatelle, Angel Hair, and Jumbo Shells 3 Units / 250 g | Roma | $29.95 | true |
| Rainbow Organic Lentils 2.27 kg / 5 lb | Rainbow | $21.95 | true |
| Rainbow Red Beans Organic Legumes 2.27 kg / 5 lb | Rainbow | $52.95 | true |
| Nongshim Shin Ramyun Korean Spicy Instant Noodle Soup 8 Units / 120 g / 4.23 oz | Nongshim | $74.95 | true |

# PriceSmart Price Analysis Report

## Price Change Summary (Last 30 Days)
- **Total price changes**: 1116
- **Price increases**: 508
- **Price decreases**: 565
- **Average increase**: 8.3%
- **Average decrease**: -6.1%

## Recent Price Changes

| Product | Old Price | New Price | Change | % Change | Type |
|---------|-----------|-----------|--------|----------|------|
| Karibbean Flavours Assorted Baking Essences 3 Units / 150 mL / 5.07 oz | $0.00 | $22.95 | $+22.95 | +100.0% | New |
| Karibbean Flavours Pineapple and Sorrel Ham Glaze 2 Units / 359 mL / 12 oz | $0.00 | $28.95 | $+28.95 | +100.0% | New |
| Par Excellence Jasmine White Rice 10 kg / 352.74 oz | $124.70 | $189.95 | $+65.25 | +52.3% | Increase |
| Gatorade Zero Sports Drink Assorted Flavors 12 Units / 500 mL / 16.91 oz | $0.00 | $96.95 | $+96.95 | +100.0% | New |
| Frozen Bone-In Goat Carcass Case | $1223.13 | $998.32 | $-224.81 | -18.4% | Decrease |
| Frozen Lamb Shoulder Case | $1286.84 | $1274.44 | $-12.40 | -1.0% | Decrease |
| Frozen Sliced Turkey Drumsticks | $140.86 | $140.66 | $-0.20 | -0.1% | Decrease |
| Frozen Beef Feet | $97.94 | $97.04 | $-0.90 | -0.9% | Decrease |
| Frozen Skinless Boneless Beef Shoulder Clod Steaks Tray | $118.42 | $118.60 | $+0.18 | +0.2% | Increase |
| Member's Selection Frozen Skinless Boneless Beef Shoulder Clod Roast Tray Pack | $151.47 | $151.12 | $-0.35 | -0.2% | Decrease |
| Fresh Chicken Mixed Parts Tray | $79.32 | $79.42 | $+0.10 | +0.1% | Increase |
| Member's Selection Frozen Bone-In Lamb Shoulder Round Tray | $135.34 | $135.73 | $+0.39 | +0.3% | Increase |
| Fresh Ground Chicken Meat Bag | $307.66 | $308.14 | $+0.48 | +0.2% | Increase |
| Member's Selection Chilled Boneless Beef Eye of Round Roast, Tray | $219.10 | $221.76 | $+2.66 | +1.2% | Increase |
| Member's Selection Frozen Bone-In Pork Shoulder Picnic Stew, Tray | $63.15 | $63.44 | $+0.29 | +0.5% | Increase |

## Biggest Price Increases (All Time)

| Product | Old Price | New Price | % Increase |
|---------|-----------|-----------|------------|
| Hunt's Diced Tomatoes 8 Units / 411 g / 14.25 oz | $104.95 | $1999.00 | +1804.7% |
| Fresh Beef Ribeye Steak Vacuum Packed | $246.08 | $2434.41 | +889.3% |
| Member's Selection Premium Carved Cooked Ham with Natural Juices 2 Units / 340 g / 12 oz  | $9.70 | $69.95 | +621.1% |
| Belgioioso Fresh Mozzarella Cheese Pearls 2 Units / 225 g / 8 oz | $9.70 | $57.95 | +497.4% |
| Belgioioso Fresh Mozzarella Cheese Pearls 2 Units / 225 g / 8 oz | $9.70 | $57.95 | +497.4% |
| Pillsbury Cookie Dough Mix 1.3 kg / 3 lb | $19.70 | $109.95 | +458.1% |
| Garcia Chicken & Pork Smoked Sausage 680 g / 1.5 lb | $9.70 | $44.95 | +363.4% |
| Tropical Frying Cheese 907 g / 32 oz | $19.70 | $89.95 | +356.6% |
| Belgioioso Fresh Mozzarella Snack Cheese 18 Units / 28 g / 1 oz | $19.70 | $89.95 | +356.6% |
| Belgioioso Fresh Mozzarella Snack Cheese 18 Units / 28 g / 1 oz | $19.70 | $89.95 | +356.6% |

## Biggest Price Decreases (All Time)

| Product | Old Price | New Price | % Decrease |
|---------|-----------|-----------|------------|
| Hunt's Diced Tomatoes 8 Units / 411 g / 14.25 oz | $1999.00 | $104.95 | -94.7% |
| Quantum Energy Bars Cookie Dough Flavor with Chocolate Chips and Peanut Butter with Dark Chocolate 16 Units / 48 g / 1.7 oz | $79.70 | $10.70 | -86.6% |
| Member's Selection Premium Carved Cooked Ham with Natural Juices 2 Units / 340 g / 12 oz  | $69.95 | $9.70 | -86.1% |
| Belgioioso Fresh Mozzarella Cheese Pearls 2 Units / 225 g / 8 oz | $57.95 | $9.70 | -83.3% |
| Garcia Chicken & Pork Smoked Sausage 680 g / 1.5 lb | $44.95 | $9.70 | -78.4% |
| Tropical Frying Cheese 907 g / 32 oz | $89.95 | $19.70 | -78.1% |
| Belgioioso Fresh Mozzarella Snack Cheese 18 Units / 28 g / 1 oz | $89.95 | $19.70 | -78.1% |
| Belgioioso Fresh Mozzarella Snack Cheese 18 Units / 28 g / 1 oz | $89.95 | $19.70 | -78.1% |
| Belgioioso Fresh Mozzarella Cheese Pearls 2 Units / 225 g / 8 oz | $59.95 | $14.70 | -75.5% |
| Flavorite Cassatta Ice Cream 2.3 L / 77.7 oz | $59.95 | $14.95 | -75.1% |

## Recently Discontinued Products

| Product | Brand | Last Known Price | Discontinued Date |
|---------|-------|------------------|-------------------|
| O' Tasty Vegetable and Pork Potsticker 907 g / 2 lb | O'tasty | $102.95 | 2026-12-05 |
| Frozen Lamb Leg Whole Vacuum Packed |  | $395.57 | 2026-12-04 |
| Corn Pops Sweet Crunchy Corn Cereal 935 g / 33 oz | Corn Pops | $70.95 | 2026-12-03 |
| Chung Chun Panko Style Bread Crumbs 900 g / 31.74 oz | Chung Chun | $47.95 | 2026-12-02 |
| Toppers Snacks Assorted Snacks Family Size Pack 30 Units | Toppers | $34.95 | 2026-12-02 |
| El Exquisito Sabor Traditional Tiramisu with Ladyfingers and Mascarpone | El Exquisito Sabor | $25.70 | 2026-12-02 |
| Nongshim Shin Ramyun Korean Spicy Flavor Instant Noodle Soup 4 Units / 120 g | Nongshim | $42.95 | 2026-11-29 |
| Small Red Potato 1.3 kg / 3 lb |  | $47.95 | 2026-11-28 |
| Pier 33 Coho Salmon Steak Frozen, Skin on 1 kg / 2.2 lb | Pier 33 | $219.95 | 2026-11-25 |
| Chosen Foods Pure Avocado Oil 750 mL / 25.4 oz | Chosen Foods | $169.95 | 2026-11-25 |

## New Products Added Today

| Product | Brand | Price | Category |
|---------|-------|-------|----------|
| Karibbean Flavours Assorted Baking Essences 3 Units / 150 mL / 5.07 oz | Karibbean Flavours | $22.95 | G10D03 |
| Karibbean Flavours Pineapple and Sorrel Ham Glaze 2 Units / 359 mL / 12 oz | Karibbean Flavours | $28.95 | G10D03 |
| Gatorade Zero Sports Drink Assorted Flavors 12 Units / 500 mL / 16.91 oz | Gatorade | $96.95 | G10D03 |
