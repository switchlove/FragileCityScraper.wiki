# Troubleshooting

Common issues and solutions.

## Installation Issues

### `npm install` fails with EACCES

**Error:**
```
npm ERR! code EACCES
npm ERR! syscall access
npm ERR! path /usr/local/lib/node_modules
```

**Solution:**
Don't use `sudo` with npm. Install locally or fix permissions:

```bash
mkdir ~/.npm-global
npm config set prefix '~/.npm-global'
echo 'export PATH=~/.npm-global/bin:$PATH' >> ~/.bashrc
source ~/.bashrc
```

### Node version too old

**Error:**
```
SyntaxError: Unexpected token ??
```

**Solution:**
Update Node.js to v14 or higher:

```bash
# Check version
node --version

# Install latest LTS
curl -fsSL https://deb.nodesource.com/setup_lts.x | sudo -E bash -
sudo apt-get install -y nodejs
```

### Cannot find module 'cheerio'

**Error:**
```
Error: Cannot find module 'cheerio'
```

**Solution:**
Dependencies not installed:

```bash
npm install
```

## Scraping Issues

### Connection timeout

**Error:**
```
Error: timeout of 30000ms exceeded
```

**Causes:**
- Slow internet connection
- fragile.city is down
- Network firewall blocking requests

**Solutions:**

1. **Check site is up:**
   ```bash
   curl -I https://fragile.city
   ```

2. **Increase timeout (edit index.js):**
   ```javascript
   async fetchWithRetry(url, options = {}, retryCount = 0) {
       const config = {
           timeout: 60000,  // Increase to 60 seconds
           ...options
       };
       // ...
   }
   ```

3. **Reduce concurrency:**
   ```javascript
   const scraper = new FragileCityScraper({ concurrency: 2 });
   ```

### 404 Not Found

**Error:**
```
Error: Request failed with status code 404
```

**Causes:**
- City name misspelled
- City no longer exists
- URL structure changed

**Solutions:**

1. **Check city name:**
   ```javascript
   const { cities } = await scraper.scrapeCityList();
   console.log(cities.map(c => c.name));
   ```

2. **Verify URL manually:**
   ```bash
   curl https://fragile.city/city/YourCityName
   ```

### Rate limiting / 429 errors

**Error:**
```
Error: Request failed with status code 429
```

**Solution:**
Slow down requests:

```javascript
const scraper = new FragileCityScraper({
    concurrency: 1,      // One at a time
    requestDelay: 1000   // 1 second between requests
});
```

### Parsing errors

**Error:**
```
Warning: Missing stat: pollution
Warning: Missing resource: food
```

**Causes:**
- Website HTML changed
- City page has unusual structure
- New game features added

**Solutions:**

1. **Check warnings (non-fatal):**
   These are logged but don't stop scraping.

2. **Update parser (create GitHub issue):**
   The scraper may need updates for new game features.

3. **Check raw HTML:**
   ```javascript
   const axios = require('axios');
   const response = await axios.get('https://fragile.city/city/CityName');
   console.log(response.data);
   ```

## Database Issues

### Cannot connect to Turso

**Error:**
```
Error: Failed to connect to Turso database
```

**Solutions:**

1. **Check credentials:**
   ```bash
   turso db show fragile-city
   ```

2. **Verify .env file:**
   ```bash
   cat .env
   ```
   Ensure both `TURSO_DATABASE_URL` and `TURSO_AUTH_TOKEN` are set.

3. **Test connection:**
   ```bash
   turso db shell fragile-city
   ```

4. **Regenerate token:**
   ```bash
   turso db tokens create fragile-city
   ```
   Update `.env` with new token.

### Database locked (SQLite)

**Error:**
```
Error: database is locked
```

**Causes:**
- Another process has database open
- Crashed process didn't release lock
- Concurrent writes to SQLite

**Solutions:**

1. **Find blocking process:**
   ```bash
   lsof fragile-city.db
   ```

2. **Use WAL mode:**
   ```bash
   sqlite3 fragile-city.db "PRAGMA journal_mode=WAL;"
   ```

3. **Close other connections:**
   ```bash
   # Kill all sqlite3 processes
   pkill sqlite3
   ```

### Out of disk space

**Error:**
```
Error: ENOSPC: no space left on device
```

**Solutions:**

1. **Check disk usage:**
   ```bash
   df -h
   ```

2. **Clean up old data:**
   ```bash
   # Remove old logs
   rm logs/scrape-2025*.log

   # Archive old database
   sqlite3 fragile-city.db <<EOF
   DELETE FROM scrape_runs WHERE scraped_at < datetime('now', '-60 days');
   VACUUM;
   EOF
   ```

## Cron Issues

### Cron job not running

**Check cron service:**
```bash
sudo systemctl status cron
```

**View cron logs:**
```bash
grep CRON /var/log/syslog | tail -20
```

**Test crontab syntax:**
```bash
crontab -l  # Should show your jobs
```

**Common mistakes:**

1. **Relative paths in crontab**
   ❌ `0 * * * * ./run-scraper.sh`  
   ✅ `0 * * * * /path/to/fragile-city-scraper/run-scraper.sh`

2. **Script not executable**
   ```bash
   chmod +x run-scraper.sh
   ```

3. **Wrong shell environment**
   Add to crontab:
   ```
   SHELL=/bin/bash
   PATH=/usr/local/bin:/usr/bin:/bin
   ```

### Cron runs but scraper fails

**Add logging to crontab:**
```
0 * * * * /path/to/run-scraper.sh >> /tmp/cron-debug.log 2>&1
```

**Check the log:**
```bash
cat /tmp/cron-debug.log
```

**Common issues:**
- Environment variables not loaded
- Node not in PATH
- Wrong working directory

**Solution - explicit paths in run-scraper.sh:**
```bash
#!/bin/bash
export PATH=/usr/local/bin:/usr/bin:/bin
cd /path/to/fragile-city-scraper
/usr/bin/node index.js
```

### Permission denied

**Error in logs:**
```
Permission denied: ./run-scraper.sh
```

**Solution:**
```bash
chmod +x run-scraper.sh
```

## Performance Issues

### Scraping too slow

**Current:** 20+ seconds per run

**Solutions:**

1. **Increase concurrency:**
   ```javascript
   const scraper = new FragileCityScraper({ concurrency: 10 });
   ```

2. **Reduce delays:**
   ```javascript
   const scraper = new FragileCityScraper({ requestDelay: 50 });
   ```

3. **Disable database temporarily:**
   ```javascript
   const scraper = new FragileCityScraper({ enableDatabase: false });
   ```

### High memory usage

**Check usage:**
```bash
ps aux | grep node
```

**Solutions:**

1. **Reduce concurrency:**
   ```javascript
   const scraper = new FragileCityScraper({ concurrency: 2 });
   ```

2. **Process in smaller batches:**
   Edit `processBatch()` in index.js.

3. **Clear PM2 logs:**
   ```bash
   pm2 flush
   ```

### Database queries slow

**Check query:**
```sql
EXPLAIN QUERY PLAN 
SELECT * FROM cities WHERE name = 'Arabica';
```

**Solutions:**

1. **Use indexes:**
   ```sql
   CREATE INDEX idx_city_name ON cities(name);
   ```

2. **Limit results:**
   ```sql
   SELECT * FROM cities LIMIT 100;
   ```

3. **Use latest scrape filter:**
   ```sql
   WHERE scrape_run_id = (SELECT id FROM scrape_runs ORDER BY scraped_at DESC LIMIT 1)
   ```

## Data Issues

### Missing buildings/resources

**Symptoms:**
- Some buildings show as 0 when they shouldn't
- Resources missing from output

**Debug:**
```javascript
const city = await scraper.scrapeCity('CityName');
console.log('Buildings:', Object.keys(city.buildings).length);
console.log('Resources:', Object.keys(city.resources).length);
```

**Expected:**
- Buildings: 73-76 types
- Resources: 27 types

**If counts are low:**
Website HTML may have changed. Create a GitHub issue.

### Duplicate data in database

**Symptoms:**
- Multiple entries for same city in same scrape

**Check:**
```sql
SELECT scrape_run_id, name, COUNT(*) 
FROM cities 
GROUP BY scrape_run_id, name 
HAVING COUNT(*) > 1;
```

**Solution:**
```sql
-- Backup first!
DELETE FROM cities WHERE rowid NOT IN (
  SELECT MIN(rowid) FROM cities GROUP BY scrape_run_id, name
);
```

### JSON parse errors

**Error:**
```
SyntaxError: Unexpected token in JSON
```

**Causes:**
- Corrupted JSON file
- Incomplete write

**Solutions:**

1. **Delete and regenerate:**
   ```bash
   rm data/cities.json
   npm start
   ```

2. **Check database instead:**
   ```bash
   node lib/query.js
   ```

## Environment Issues

### .env not loaded

**Symptoms:**
- Uses local SQLite when Turso is configured
- Database connection fails

**Check:**
```javascript
console.log('DB URL:', process.env.TURSO_DATABASE_URL);
```

**Solutions:**

1. **Verify .env exists:**
   ```bash
   ls -la .env
   ```

2. **Check dotenv is required:**
   ```javascript
   require('dotenv').config();
   ```

3. **Load explicitly:**
   ```bash
   export $(cat .env | xargs)
   node index.js
   ```

## Getting Help

If issues persist:

1. **Check logs:**
   ```bash
   tail -100 logs/scrape-*.log
   ```

2. **Run with debug output:**
   ```bash
   NODE_DEBUG=* node index.js 2>&1 | tee debug.log
   ```

3. **Create GitHub issue:**
   - Include error message
   - Include Node version (`node --version`)
   - Include OS (`uname -a`)
   - Attach debug log

## Next Steps

- **[FAQ](FAQ)** - Frequently asked questions
- **[Usage](Usage)** - Basic usage guide
- **[Configuration](Configuration)** - Customize settings
