# Usage

## Running the Scraper

### One-Time Manual Scrape

```bash
npm start
```

Or directly:
```bash
node index.js
```

**Expected output:**
```
Scraping city list...
  Found 20 active cities

Scraping wars...
  Found 5 active wars

Scraping individual city pages (5 concurrent)...
  Scraping: Laodicea...
  Scraping: Helltown...
  Scraping: Atlantica...
  ...

Saving to database...
  ✓ Database schema initialized
  ✓ Scrape run saved (ID: 1)
  ✓ Global stats saved
  ✓ 20 cities saved
  ✓ 5 wars saved
  ✓ 20 city details saved

=== Scrape Complete ===
Total cities: 20
Total wars: 5
City details scraped: 20
Duration: 6.5s
Database: Turso Cloud
```

### With Logging

```bash
./run-scraper.sh
```

This creates a timestamped log file in `logs/scrape-YYYYMMDD-HHMM.log`.

View logs:
```bash
# Latest log
ls -lt logs/ | head -5

# Follow live
tail -f logs/scrape-*.log
```

## Querying Data

### Pre-Built Examples

```bash
npm run query
```

Or:
```bash
node lib/query.js
```

**Shows:**
1. Latest scrape runs
2. Global statistics
3. City growth history
4. Latest vs previous comparison
5. Top polluters
6. Building inventory
7. Active wars
8. Performance stats

### Custom SQL Queries

```bash
node lib/query.js --query "YOUR_SQL_HERE"
```

**Examples:**

#### Top 10 Most Populated Cities
```bash
node lib/query.js --query "
  SELECT name, citizens, pollution 
  FROM cities 
  WHERE scrape_run_id = (SELECT id FROM scrape_runs ORDER BY scraped_at DESC LIMIT 1)
  ORDER BY citizens DESC 
  LIMIT 10
"
```

#### City Growth Over Time
```bash
node lib/query.js --query "
  SELECT 
    DATE(sr.scraped_at) as date,
    cd.name,
    cd.citizens
  FROM city_details cd
  JOIN scrape_runs sr ON cd.scrape_run_id = sr.id
  WHERE cd.name = 'Arabica'
  ORDER BY sr.scraped_at DESC
  LIMIT 20
"
```

#### Buildings in a City (JSON extraction)
```bash
node lib/query.js --query "
  SELECT 
    name,
    json_extract(buildings, '$.huts') as huts,
    json_extract(buildings, '$.high_rises') as high_rises,
    json_extract(buildings, '$.megablocks') as megablocks
  FROM city_details
  WHERE name = 'Laodicea'
  AND scrape_run_id = (SELECT id FROM scrape_runs ORDER BY scraped_at DESC LIMIT 1)
"
```

#### Average Pollution Trend
```bash
node lib/query.js --query "
  SELECT 
    DATE(sr.scraped_at) as date,
    AVG(c.pollution) as avg_pollution,
    SUM(c.citizens) as total_population
  FROM cities c
  JOIN scrape_runs sr ON c.scrape_run_id = sr.id
  GROUP BY DATE(sr.scraped_at)
  ORDER BY date DESC
  LIMIT 30
"
```

## Using as a Module

You can import the scraper in your own Node.js code:

```javascript
const FragileCityScraper = require('./index.js');

async function customScrape() {
    const scraper = new FragileCityScraper({
        concurrency: 5,
        enableDatabase: true
    });

    // Scrape just the city list
    const cityList = await scraper.scrapeCityList();
    console.log(`Found ${cityList.cities.length} cities`);

    // Scrape a specific city
    const cityData = await scraper.scrapeCity('Helltown');
    console.log(`Helltown has ${cityData.citizens} citizens`);

    // Full scrape
    const results = await scraper.runFullScrape();
    console.log('Scrape complete!');
}

customScrape();
```

## Data Output

### JSON Files (Backup)

Located in `data/`:

**`cities.json`** - City list and global stats
```json
{
  "globalStats": {
    "year": 22756,
    "day": 162,
    "totalCities": 2147,
    "activeCities": 20,
    "totalCitizens": 1624285,
    "totalPollution": 0,
    "dailyPollution": -71541
  },
  "cities": [
    {
      "name": "Laodicea",
      "url": "/city/Laodicea",
      "pollution": 0,
      "citizens": 176405,
      "emailVerified": true,
      "isPatron": false,
      "hasContributed": false
    }
  ],
  "metadata": { ... }
}
```

**`wars.json`** - Active wars
```json
{
  "wars": [
    {
      "attacker": "LicaLand",
      "defender": "Pacifists",
      "attackerUrl": "/city/LicaLand",
      "defenderUrl": "/city/Pacifists",
      "missiles": 35,
      "attackerActive": false,
      "defenderActive": false,
      "bothActive": false
    }
  ],
  "metadata": { ... }
}
```

**`city_details.json`** - Full city data
```json
{
  "cities": [
    {
      "name": "Arabica",
      "region": "South America",
      "year": 22756,
      "day": 162,
      "season": "Summer",
      "citizens": 3857,
      "stats": {
        "pollution": { "current": 784, "max": 1000 },
        "housing": { "current": 98, "max": 100 }
      },
      "resources": {
        "food": { "current": 1234, "max": 5000 }
      },
      "buildings": {
        "huts": 41,
        "bike_lanes": 12,
        "high_rises": 10
      }
    }
  ],
  "metadata": { ... }
}
```

### Database Tables

See **[Database Schema](Database-Schema)** for complete structure.

## Next Steps

- **[Query Examples](Query-Examples)** - More analytics queries
- **[Scheduled Execution](Scheduled-Execution)** - Automate with cron
- **[Scraper API](Scraper-API)** - Module usage details
