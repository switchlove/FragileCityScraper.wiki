# Scraper API

Using the FragileCityScraper class programmatically in your own Node.js code.

## Installation

```javascript
const FragileCityScraper = require('./index.js');
```

## Constructor

```javascript
new FragileCityScraper(options)
```

### Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `maxRetries` | Number | `3` | Maximum retry attempts for failed requests |
| `retryDelay` | Number | `1000` | Initial retry delay in milliseconds (exponential backoff) |
| `concurrency` | Number | `5` | Number of parallel requests |
| `requestDelay` | Number | `100` | Delay between request batches (ms) |
| `enableDatabase` | Boolean | `true` | Enable database storage |

### Examples

**Default configuration:**
```javascript
const scraper = new FragileCityScraper();
```

**Custom configuration:**
```javascript
const scraper = new FragileCityScraper({
    maxRetries: 5,
    retryDelay: 2000,
    concurrency: 10,
    requestDelay: 200,
    enableDatabase: true
});
```

**JSON-only mode (no database):**
```javascript
const scraper = new FragileCityScraper({
    enableDatabase: false
});
```

## Methods

### `scrapeCityList()`

Scrape the homepage for global stats and active city list.

**Returns:** `Promise<Object>`

```javascript
const data = await scraper.scrapeCityList();
```

**Response structure:**
```javascript
{
  globalStats: {
    year: 22756,
    day: 162,
    totalCities: 2147,
    activeCities: 20,
    totalCitizens: 1624285,
    totalPollution: 0,
    dailyPollution: -71541
  },
  cities: [
    {
      name: "Laodicea",
      url: "/city/Laodicea",
      pollution: 0,
      citizens: 176405,
      emailVerified: true,
      isPatron: false,
      hasContributed: false
    },
    // ... more cities
  ]
}
```

---

### `scrapeWars()`

Scrape active wars from the wars page.

**Returns:** `Promise<Array>`

```javascript
const wars = await scraper.scrapeWars();
```

**Response structure:**
```javascript
[
  {
    attacker: "LicaLand",
    defender: "Pacifists",
    attackerUrl: "/city/LicaLand",
    defenderUrl: "/city/Pacifists",
    missiles: 35
  },
  // ... more wars
]
```

---

### `scrapeCity(cityName)`

Scrape detailed information for a specific city.

**Parameters:**
- `cityName` (String) - Name of the city to scrape

**Returns:** `Promise<Object>`

```javascript
const cityData = await scraper.scrapeCity('Arabica');
```

**Response structure:**
```javascript
{
  name: "Arabica",
  region: "South America",
  year: 22756,
  day: 162,
  season: "Summer",
  citizens: 3857,
  stats: {
    pollution: { current: 784, max: 1000 },
    housing: { current: 98, max: 100 },
    jobs: { current: 2547, max: 3857 },
    energy: { current: 100, max: 100 },
    money: { current: 1234567, max: 99999999 },
    happiness: { current: 85, max: 100 },
    education: { current: 45, max: 100 },
    wellness: { current: 76, max: 100 },
    safety: { current: 92, max: 100 },
    crime: { current: 3, max: 100 },
    disorder: { current: 8, max: 100 },
    noise: { current: 15, max: 100 },
    economy: { current: 5678, max: 9999 },
    commerce: { current: 4321, max: 9999 },
    fame: { current: 123, max: 999 }
  },
  jobLevels: [
    { level: 0, employed: 856, tax: 0 },
    { level: 1, employed: 1234, tax: 5 },
    { level: 2, employed: 987, tax: 10 },
    { level: 3, employed: 345, tax: 15 },
    { level: 4, employed: 98, tax: 20 },
    { level: 5, employed: 27, tax: 25 }
  ],
  resources: {
    food: { current: 12345, max: 50000 },
    sulfur: { current: 234, max: 1000 },
    uranium: { current: 45, max: 500 },
    // ... 24 more resources
  },
  buildings: {
    huts: 41,
    bike_lanes: 12,
    high_rises: 10,
    megablocks: 7,
    // ... 69 more building types
  }
}
```

---

### `runFullScrape()`

Run complete scrape: city list, wars, and all city details. Automatically saves to JSON files and database.

**Returns:** `Promise<Object>`

```javascript
const results = await scraper.runFullScrape();
```

**Response structure:**
```javascript
{
  cities: { /* scrapeCityList() result */ },
  wars: [ /* scrapeWars() result */ ],
  cityDetails: [ /* array of scrapeCity() results */ ],
  metadata: {
    scrapedAt: "2026-02-13T12:00:00.000Z",
    version: "1.0.0",
    duration: "6.5s",
    errors: []
  }
}
```

---

### `saveToFile(data, filename)`

Save data to JSON file in `data/` directory.

**Parameters:**
- `data` (Object) - Data to save
- `filename` (String) - Output filename

**Returns:** `Promise<void>`

```javascript
await scraper.saveToFile({ hello: "world" }, 'test.json');
// Saves to: data/test.json
```

---

## Complete Examples

### Example 1: Basic City Lookup

```javascript
const FragileCityScraper = require('./index.js');

async function getCityInfo(cityName) {
    const scraper = new FragileCityScraper({
        enableDatabase: false  // Don't need DB for one-off lookup
    });

    try {
        const city = await scraper.scrapeCity(cityName);
        
        console.log(`\n${city.name} (${city.region})`);
        console.log(`Population: ${city.citizens.toLocaleString()}`);
        console.log(`Pollution: ${city.stats.pollution.current}`);
        console.log(`Happiness: ${city.stats.happiness.current}/100`);
        
        return city;
    } catch (error) {
        console.error(`Error scraping ${cityName}:`, error.message);
        return null;
    }
}

getCityInfo('Arabica');
```

### Example 2: Compare Multiple Cities

```javascript
const FragileCityScraper = require('./index.js');

async function compareCities(cityNames) {
    const scraper = new FragileCityScraper({
        concurrency: 3,
        enableDatabase: false
    });

    const cities = await Promise.all(
        cityNames.map(name => scraper.scrapeCity(name))
    );

    cities.sort((a, b) => b.citizens - a.citizens);

    console.log('\nCity Comparison:');
    cities.forEach((city, i) => {
        console.log(`${i + 1}. ${city.name}: ${city.citizens} citizens`);
    });

    return cities;
}

compareCities(['Arabica', 'Laodicea', 'Helltown']);
```

### Example 3: Custom Analysis

```javascript
const FragileCityScraper = require('./index.js');

async function analyzeUrbanPlanning() {
    const scraper = new FragileCityScraper();

    // Get city list
    const { cities } = await scraper.scrapeCityList();
    
    // Scrape top 5 cities by population
    const topCities = cities
        .sort((a, b) => b.citizens - a.citizens)
        .slice(0, 5);

    const details = await Promise.all(
        topCities.map(c => scraper.scrapeCity(c.name))
    );

    // Analyze building strategies
    const analysis = details.map(city => {
        const transitBuildings = 
            (city.buildings.bike_lanes || 0) + 
            (city.buildings.bus_lines || 0) +
            (city.buildings.bikeshare_stations || 0);

        return {
            name: city.name,
            population: city.citizens,
            pollution: city.stats.pollution.current,
            transitInfra: transitBuildings,
            carbonCapture: city.buildings.carbon_capture_plants || 0
        };
    });

    console.log('\nUrban Planning Analysis:');
    console.table(analysis);

    return analysis;
}

analyzeUrbanPlanning();
```

### Example 4: Track Specific Metric Over Time

```javascript
const FragileCityScraper = require('./index.js');

async function trackPollution(cityName, interval = 3600000) {
    const scraper = new FragileCityScraper();

    console.log(`Tracking pollution in ${cityName}...`);

    setInterval(async () => {
        try {
            const city = await scraper.scrapeCity(cityName);
            const timestamp = new Date().toISOString();
            
            console.log(`[${timestamp}] Pollution: ${city.stats.pollution.current}`);
            
            // Could save to custom database or file here
        } catch (error) {
            console.error('Scrape failed:', error.message);
        }
    }, interval);
}

// Track every hour
trackPollution('Arabica', 3600000);
```

### Example 5: Export to Custom Format

```javascript
const FragileCityScraper = require('./index.js');
const fs = require('fs').promises;

async function exportToCSV() {
    const scraper = new FragileCityScraper();
    const { cities } = await scraper.scrapeCityList();

    // CSV header
    let csv = 'Name,Citizens,Pollution,EmailVerified,IsPatron\n';

    // CSV rows
    cities.forEach(city => {
        csv += `"${city.name}",${city.citizens},${city.pollution},${city.emailVerified},${city.isPatron}\n`;
    });

    await fs.writeFile('cities.csv', csv);
    console.log('Exported to cities.csv');
}

exportToCSV();
```

### Example 6: Database Query Integration

```javascript
const FragileCityScraper = require('./index.js');
const FragileCityDatabase = require('./lib/database');

async function scrapeAndQuery() {
    const scraper = new FragileCityScraper();
    const db = new FragileCityDatabase({
        url: 'file:fragile-city.db'
    });

    // Run scrape
    await scraper.runFullScrape();

    // Query the new data
    const result = await db.client.execute(`
        SELECT name, citizens 
        FROM cities 
        WHERE scrape_run_id = (SELECT id FROM scrape_runs ORDER BY scraped_at DESC LIMIT 1)
        ORDER BY citizens DESC 
        LIMIT 5
    `);

    console.log('Top 5 Cities:');
    result.rows.forEach((row, i) => {
        console.log(`${i + 1}. ${row.name}: ${row.citizens}`);
    });

    await db.close();
}

scrapeAndQuery();
```

## Error Handling

All scraper methods can throw errors. Always use try-catch:

```javascript
const scraper = new FragileCityScraper();

try {
    const city = await scraper.scrapeCity('NonexistentCity');
} catch (error) {
    if (error.message.includes('404')) {
        console.log('City not found');
    } else if (error.message.includes('timeout')) {
        console.log('Request timed out');
    } else {
        console.error('Unexpected error:', error);
    }
}
```

## Rate Limiting

The scraper respects the server with:
- Configurable concurrency (parallel requests)
- Delays between batches
- Exponential backoff on retries

For large-scale scraping, use conservative settings:

```javascript
const scraper = new FragileCityScraper({
    concurrency: 2,      // Only 2 parallel requests
    requestDelay: 500,   // 500ms between batches
    maxRetries: 5
});
```

## Next Steps

- **[Usage](Usage)** - Command-line usage
- **[Query Examples](Query-Examples)** - Database queries
- **[Database Schema](Database-Schema)** - Data structure
