# FAQ

Frequently asked questions about the Fragile City Scraper.

## General Questions

### What is fragile.city?

[Fragile City](https://fragile.city/) is an MMO browser game about urban design and civilization collapse. Players build and manage cities while dealing with pollution, resource scarcity, and potential warfare with other cities.

### Why scrape Fragile City?

Common use cases:
- Track your city's growth over time
- Analyze successful city-building strategies
- Monitor pollution trends
- Study resource management patterns
- Track wars and conflicts
- Compare cities and regions
- Create visualizations and dashboards

### Is scraping allowed?

The scraper is designed to be respectful:
- Uses polite delays between requests
- Supports rate limiting
- Only scrapes public data
- Doesn't overload the server

However, always check the game's terms of service and use responsibly.

## Setup & Installation

### Do I need a server to run this?

No, it runs on any computer with Node.js. However, for **hourly automated scraping**, you'll want:
- A VPS/cloud server, OR
- A Raspberry Pi, OR
- A computer that stays on 24/7

### Can I run this on Windows?

Yes! All features work on Windows, macOS, and Linux. For Windows:
- Use PowerShell or Command Prompt
- Cron jobs: Use Task Scheduler instead
- Script execution: Run `node index.js` directly

### What are the system requirements?

**Minimum:**
- Node.js v14+
- 256 MB RAM
- 100 MB disk space
- Internet connection

**Recommended for hourly scraping:**
- Node.js v18+
- 512 MB RAM
- 1 GB disk space (for database growth)
- Stable internet connection

### Do I need to pay for Turso?

No! Turso's free tier includes:
- 500 databases
- 9 GB storage per database
- 1 billion row reads/month
- 25 million row writes/month

This is **more than enough** for years of hourly scraping.

## Database Questions

### Should I use Turso or SQLite?

**Use Turso Cloud if:**
- ✅ You want cloud backup
- ✅ You'll query from multiple devices
- ✅ You want geographic replication
- ✅ You want automatic backups

**Use local SQLite if:**
- ✅ You prefer local-only data
- ✅ You don't need remote access
- ✅ You're just testing
- ✅ You have unreliable internet

You can switch between them anytime!

### Can I use a different database?

The code is designed for SQLite/libSQL (Turso). To use PostgreSQL/MySQL:
1. Replace `@libsql/client` with your DB driver
2. Update `lib/database.js` with new SQL syntax
3. Update connection logic

### How much data will this generate?

**Per scrape run:**
- ~83 KB in database
- ~127 KB in JSON files

**Hourly scraping:**
- ~2 MB/day
- ~60 MB/month  
- ~720 MB/year

**Storage is cheap**, and old data can be archived/deleted.

### Can I import old data?

Yes! If you have JSON files from previous runs:

```javascript
// Manually insert old scrapes
const scraper = new FragileCityScraper();
const oldData = require('./old-data.json');

// Process and insert into database
// (You'll need to write custom import logic)
```

## Scraping Questions

### How long does a scrape take?

**Default settings (concurrency: 5):** 5-7 seconds

**Factors:**
- Number of active cities (~20-30 usually)
- Internet speed
- Server response time
- Concurrency setting

### Can I scrape specific cities only?

Yes! Use the API:

```javascript
const scraper = new FragileCityScraper({ enableDatabase: false });

const cities = ['Arabica', 'Laodicea', 'Helltown'];
for (const name of cities) {
    const data = await scraper.scrapeCity(name);
    console.log(data);
}
```

### What if a city is deleted?

The scraper handles this gracefully:
- City won't appear in homepage list
- Attempting to scrape returns 404
- Historical data remains in database
- No errors thrown

### Does this work if the website changes?

If fragile.city updates its HTML structure, the scraper may break. When this happens:
1. Create a GitHub issue
2. Update the parser code in `index.js`
3. Adjust selectors (e.g., `.city-name` → `.new-city-class`)

## Scheduling Questions

### What's the best scrape frequency?

**Recommended:** Hourly

**Considerations:**
- **More frequent** (every 30 min): More data, higher load
- **Less frequent** (daily): Misses intraday changes
- **Hourly**: Good balance for tracking trends

### Can I scrape on-demand instead of scheduled?

Yes! Just run:
```bash
node index.js
```

No cron job needed. Great for:
- One-time analysis
- Testing
- Manual backups

### How do I stop the cron job?

```bash
# Edit crontab
crontab -e

# Delete or comment out the line
# 0 * * * * /path/to/run-scraper.sh

# Or remove all jobs
crontab -r
```

## Query Questions

### How do I query JSON fields?

SQLite/libSQL supports JSON functions:

```sql
-- Extract a value
SELECT 
  name,
  json_extract(buildings, '$.huts') as hut_count
FROM city_details;

-- Filter by JSON value
WHERE json_extract(stats, '$.happiness.current') > 80;

-- Aggregate JSON values
SELECT AVG(CAST(json_extract(stats, '$.pollution.current') AS REAL))
FROM city_details;
```

### Can I export data to Excel?

Yes! Export to CSV:

```bash
sqlite3 fragile-city.db <<EOF
.mode csv
.output export.csv
SELECT * FROM cities;
.output stdout
EOF
```

Then open `export.csv` in Excel.

### How do I create graphs/visualizations?

Options:

1. **Export to CSV → Excel/Google Sheets**
2. **Use a visualization library:**
   ```javascript
   // With Chart.js, D3.js, etc.
   const data = await db.query('SELECT ...');
   renderChart(data);
   ```
3. **Use Grafana + SQLite plugin**
4. **Use Metabase or other BI tools**

### Can I access the database from other languages?

Yes! SQLite is supported by virtually all languages:

**Python:**
```python
import sqlite3
conn = sqlite3.connect('fragile-city.db')
df = pd.read_sql('SELECT * FROM cities', conn)
```

**PHP:**
```php
$db = new SQLite3('fragile-city.db');
$results = $db->query('SELECT * FROM cities');
```

**Go:**
```go
db, _ := sql.Open("sqlite3", "fragile-city.db")
```

## Data Questions

### Why are some buildings 0?

Buildings with count of 0 are included to show:
- What the city **doesn't** have
- Complete inventory for comparisons
- Track when buildings are demolished

### What does "bothActive" mean in wars?

A war is "bothActive" when:
- Both attacker and defender cities appear on the active cities list
- If one city is deleted/inactive, `bothActive = false`

### Why do job levels have different tax rates?

In Fragile City:
- Level 0 (uneducated): 0% tax
- Level 1 (primary): 5% tax
- Level 2 (secondary): 10% tax
- Level 3 (bachelor): 15% tax
- Level 4 (master): 20% tax
- Level 5 (doctorate): 25% tax

Higher education = higher tax revenue.

### What's the difference between global and city pollution?

- **Global pollution**: Sum across all cities in the game
- **City pollution**: Individual city's pollution level
- **Daily pollution**: Net change (negative = cleanup)

## Performance Questions

### The scraper is using too much memory

**Solutions:**

1. Reduce concurrency:
   ```javascript
   const scraper = new FragileCityScraper({ concurrency: 2 });
   ```

2. Disable database for testing:
   ```javascript
   const scraper = new FragileCityScraper({ enableDatabase: false });
   ```

3. If using PM2, flush logs:
   ```bash
   pm2 flush
   ```

### Can I make it faster?

Yes! Increase concurrency:

```javascript
const scraper = new FragileCityScraper({ 
    concurrency: 10,    // More parallel requests
    requestDelay: 50    // Shorter delays
});
```

**⚠️ Warning:** Be respectful of the server. High concurrency may trigger rate limits.

### Why does it retry failed requests?

Network issues happen! The scraper uses exponential backoff:
- Attempt 1: Immediate
- Attempt 2: Wait 1 second
- Attempt 3: Wait 2 seconds
- Attempt 4: Wait 4 seconds

This handles temporary network glitches gracefully.

## Troubleshooting

### The scraper suddenly stopped working

**Common causes:**

1. **Website HTML changed**
   - Check if fragile.city updated
   - Look for error messages in logs
   - Update parser code

2. **Network issue**
   - Check internet connection
   - Try: `curl https://fragile.city`

3. **Disk full**
   - Check: `df -h`
   - Clean up old logs

4. **Database locked**
   - Close other processes accessing DB
   - Use: `PRAGMA journal_mode=WAL;`

See **[Troubleshooting](Troubleshooting)** for detailed solutions.

### Where do I report bugs?

Create a GitHub issue with:
- Error message
- Node version (`node --version`)
- Operating system
- Steps to reproduce

### How do I contribute?

Contributions welcome!

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## Advanced Usage

### Can I use this with Docker?

Yes! Create a `Dockerfile`:

```dockerfile
FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
CMD ["node", "index.js"]
```

### Can I scrape multiple games?

The code is specific to fragile.city, but the pattern works for any website:
1. Update `BASE_URL`
2. Adjust scraping selectors
3. Modify database schema

### Can I set up alerts?

Yes! Add to `run-scraper.sh`:

```bash
# Alert if pollution spikes
POLLUTION=$(node lib/query.js --query "SELECT AVG(pollution) FROM cities")
if [ "$POLLUTION" -gt 1000 ]; then
    echo "High pollution alert!" | mail -s "Alert" you@email.com
fi
```

### Can I create a web dashboard?

Absolutely! Example stack:
- **Backend**: Node.js + Express
- **Database**: Your Turso/SQLite DB
- **Frontend**: React/Vue with Chart.js
- **Host**: Vercel, Netlify, or any hosting

## Legal & Ethics

### Is this against the game's rules?

This scraper:
- ✅ Only accesses public data
- ✅ Doesn't log in or impersonate users
- ✅ Doesn't modify game state
- ✅ Uses respectful rate limiting

However, always check the game's ToS.

### Can I share the data?

You can share insights and aggregated statistics. Be thoughtful about:
- Player privacy
- Competitive advantage
- Game balance

### Should I publish my database publicly?

Consider:
- **Aggregated stats**: Usually fine
- **Individual city details**: May reveal strategies
- **Real-time data**: Could enable unfair advantages

When in doubt, share insights rather than raw data.

## Next Steps

- **[Installation](Installation)** - Get started
- **[Usage](Usage)** - Run your first scrape
- **[Query Examples](Query-Examples)** - Analyze data
- **[Troubleshooting](Troubleshooting)** - Fix issues
