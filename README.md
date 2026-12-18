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
- **Total value**: $144,613.27
- **Average price**: $120.51

## Database Changes
- **New products added**: 11
- **Existing products updated**: 1189
- **Price changes detected**: 50
- **Stock/availability changes**: 20
- **Discontinued products**: 7

## Top 5 Brands

| Brand | Count |
|-------|-------|
| Member's Selection | 178 |
|  | 158 |
| Swiss | 15 |
| Badia | 14 |
| Kirkland Signature | 12 |

## Recent Products

| Title | Brand | Price (TTD) | Availability |
|-------|-------|-------------|--------------|
| Mr. Brownie Galactic Brownies 40 Units / 25 g / 0.88 oz | Mr. Brownie | $139.95 | true |
| Natnatural Artisan Cranberry & Walnut Toasts and Date & Almond Toasts 2 Units / 160 g / 5.64 oz | Natnatural | $79.95 | true |
| Terra Delyssa Extra Virgin Olive Oil 750 mL / 25.4 oz | Terra Delyssa | $58.95 | true |
| POM Peach Passion White Tea 1.4 L / 48 oz | POM | $59.95 | true |
| Country Crock Plant Butter with Olive Oil 8 Units / 113.4 g / 4 oz | Country Crock | $99.95 | true |
| Sol-ti Organic Functional Turmeric Shot 12 Units / 59 g / 2.1 oz  | Sol–ti | $299.95 | true |
| Member's Selection Freshly Baked Carrot Cake with Cream Cheese-Flavored Frosting 12 to 16 Slices | Member's Selection | $139.95 | true |
| Karibbean Flavours Assorted Baking Essences 3 Units / 150 mL / 5.07 oz | Karibbean Flavours | $22.95 | true |
| Karibbean Flavours Pineapple and Sorrel Ham Glaze 2 Units / 359 mL / 12 oz | Karibbean Flavours | $28.95 | true |
| Fine Choice Fresh Chicken Thighs | Fine Choice | $77.92 | true |

# PriceSmart Price Analysis Report

## Price Change Summary (Last 30 Days)
- **Total price changes**: 1251
- **Price increases**: 610
- **Price decreases**: 592
- **Average increase**: 11.1%
- **Average decrease**: -6.2%

## Recent Price Changes

| Product | Old Price | New Price | Change | % Change | Type |
|---------|-----------|-----------|--------|----------|------|
| Fresh Chicken Wings | $0.00 | $77.67 | $+77.67 | +100.0% | New |
| Frozen Boneless Pork Butt Case | $0.00 | $1455.45 | $+1455.45 | +100.0% | New |
| Frozen Beef Tails Case | $0.00 | $2634.15 | $+2634.15 | +100.0% | New |
| Basilur Winter Festival Black Tea in Collectible Christmas Tin / 75 g / 2.65 oz | $0.00 | $89.95 | $+89.95 | +100.0% | New |
| Basilur Festive Delight Black Tea in Collectible Christmas Tin / 75 g / 2.65 oz | $0.00 | $89.95 | $+89.95 | +100.0% | New |
| Rainbow Dry Pigeon Peas 2.2 kg | $0.00 | $54.95 | $+54.95 | +100.0% | New |
| Fresh Beef Eye of Round Case | $0.00 | $3958.20 | $+3958.20 | +100.0% | New |
| Frozen Bone-In Goat Carcass Case | $1223.13 | $1848.75 | $+625.62 | +51.1% | Increase |
| Frozen Bone-In Pork Loin Case | $0.00 | $2398.55 | $+2398.55 | +100.0% | New |
| Frozen Pork Belly Skin On Case | $1234.61 | $1260.35 | $+25.74 | +2.1% | Increase |
| Frozen Bone-In Smoked Pork Loin, Vacuum Packaged, Whole Piece | $76.61 | $76.96 | $+0.35 | +0.5% | Increase |
| Philadelphia Cream Cheese 2 Units / 453 g / 16 oz | $79.70 | $114.95 | $+35.25 | +44.2% | Increase |
| Frozen Bone-In Pork Shoulder Case | $0.00 | $1213.65 | $+1213.65 | +100.0% | New |
| Frozen Sliced Turkey Wings, Bag | $158.55 | $159.00 | $+0.45 | +0.3% | Increase |
| Fresh Beef Ribeye Steak Vacuum Packed | $3450.31 | $3319.60 | $-130.71 | -3.8% | Decrease |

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
| Nature's Pride Red Beans 1.8 kg / 4 lb | Nature's Pride | $59.95 | 2026-12-17 |
| Creamery Novelties Neapolitan Ice Cream 3.78 L / 127.8 oz | Creamery Novelties | $49.95 | 2026-12-17 |
| Marbella Cuban-Style Sushi Roll 10 Units | Marbella | $58.95 | 2026-12-17 |
| Perrier Natural Sparkling Mineral Water 6 Units / 1 L | Perrier | $108.70 | 2026-12-17 |
| Fresh Seedless Red Grapes 907 g / 2 lb |  | $79.95 | 2026-12-17 |
| Karibbean Flavours Triple Refined Iodized Salt 1.2 kg | Karibbean Flavours | $10.70 | 2026-12-17 |
| Member's Selection Extra Virgin Olive Oil 8 Units / 750 mL / 25.3 oz | Member's Selection | $419.95 | 2026-12-17 |
| Dulcinea Cherry Plums 907 g / 2 lb | Dulcinea | $96.95 | 2026-12-16 |
| Carapelli Oro Verde Italian Extra Virgin Olive Oil 1 L / 33.8 oz | Carapelli | $109.95 | 2026-12-16 |
| Weetabix Wheat Cereal 2 Units / 215 g / 7.6 oz | Weetabix | $44.95 | 2026-12-16 |

## New Products Added Today

| Product | Brand | Price | Category |
|---------|-------|-------|----------|
| Fresh Chicken Wings |  | $77.67 | G10D03 |
| Frozen Boneless Pork Butt Case |  | $1455.45 | G10D03 |
| Frozen Beef Tails Case |  | $2634.15 | G10D03 |
| Basilur Winter Festival Black Tea in Collectible Christmas Tin / 75 g / 2.65 oz | Basilur | $89.95 | G10D03 |
| Basilur Festive Delight Black Tea in Collectible Christmas Tin / 75 g / 2.65 oz | Basilur | $89.95 | G10D03 |
| Rainbow Dry Pigeon Peas 2.2 kg | Rainbow | $54.95 | G10D03 |
| Fresh Beef Eye of Round Case |  | $3958.20 | G10D03 |
| Frozen Bone-In Pork Loin Case |  | $2398.55 | G10D03 |
| Frozen Bone-In Pork Shoulder Case |  | $1213.65 | G10D03 |
| Member's Selection Frozen Bone-In Pork Leg Case |  | $704.25 | G10D03 |
| Frozen Bone In Baby Back Ribs Vacuum Packaged Case |  | $1385.10 | G10D03 |
