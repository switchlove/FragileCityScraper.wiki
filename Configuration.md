# Configuration

## Environment Variables

All configuration is done via the `.env` file in the project root.

### Required Settings

#### `TURSO_DATABASE_URL`

The database connection URL.

**For local SQLite:**
```
TURSO_DATABASE_URL=file:fragile-city.db
```

**For Turso Cloud:**
```
TURSO_DATABASE_URL=libsql://your-database.turso.io
```

#### `TURSO_AUTH_TOKEN` (Turso Cloud only)

Your Turso authentication token.

```
TURSO_AUTH_TOKEN=eyJhbGciOiJFZERTQSIsInR5cCI6IkpXVCJ9...
```

Get this from:
```bash
turso db show fragile-city
```

## Scraper Options

You can customize the scraper behavior by editing `index.js`:

### Default Configuration

```javascript
const scraper = new FragileCityScraper({
    maxRetries: 3,        // Number of retry attempts
    retryDelay: 1000,     // Initial retry delay (ms)
    concurrency: 5,       // Parallel requests
    requestDelay: 100,    // Delay between batches (ms)
    enableDatabase: true  // Enable database storage
});
```

### Performance Tuning

#### Faster Scraping (Higher Load)

```javascript
const scraper = new FragileCityScraper({
    concurrency: 10,      // More parallel requests
    requestDelay: 50      // Shorter delays
});
```

**Pros**: Faster completion (~3-4 seconds)  
**Cons**: Higher server load, may trigger rate limits

#### Slower Scraping (Gentler)

```javascript
const scraper = new FragileCityScraper({
    concurrency: 2,       // Fewer parallel requests
    requestDelay: 500     // Longer delays
});
```

**Pros**: Lower server load, more respectful  
**Cons**: Slower completion (~15-20 seconds)

#### More Resilient (Unreliable Network)

```javascript
const scraper = new FragileCityScraper({
    maxRetries: 5,        // More retry attempts
    retryDelay: 2000      // Longer initial delay
});
```

Retry delays use exponential backoff: 2s → 4s → 8s → 16s → 32s

### JSON-Only Mode (No Database)

Disable database entirely:

```javascript
const scraper = new FragileCityScraper({
    enableDatabase: false
});
```

Data will only be saved to JSON files in `data/` directory.

## Output Configuration

### JSON File Locations

By default, JSON backups are saved to `data/`:
- `data/cities.json` - City list and global stats
- `data/wars.json` - Active wars
- `data/city_details.json` - Detailed city data

To change the directory, modify `saveToFile()` in `index.js`.

### Log File Locations

Logs from `run-scraper.sh` are saved to `logs/`:
- Format: `logs/scrape-YYYYMMDD-HHMM.log`
- Automatically cleaned up after 7 days

## Recommended Configurations

### Development / Testing

```bash
# .env
TURSO_DATABASE_URL=file:fragile-city.db
```

```javascript
// index.js
const scraper = new FragileCityScraper({
    concurrency: 3,
    enableDatabase: true
});
```

### Production (Hourly Tracking)

```bash
# .env
TURSO_DATABASE_URL=libsql://your-database.turso.io
TURSO_AUTH_TOKEN=your-token
```

```javascript
// index.js
const scraper = new FragileCityScraper({
    maxRetries: 5,
    concurrency: 5,
    enableDatabase: true
});
```

### JSON Archiving Only

```bash
# .env
# No database configuration needed
```

```javascript
// index.js
const scraper = new FragileCityScraper({
    concurrency: 5,
    enableDatabase: false
});
```

## Next Steps

- **[Usage](Usage)** - Run the scraper
- **[Database Setup](Database-Setup)** - Detailed database configuration
- **[Scheduled Execution](Scheduled-Execution)** - Automate with cron
