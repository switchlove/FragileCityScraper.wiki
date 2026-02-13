# Database Setup

The scraper supports both **Turso Cloud** (recommended for production) and **local SQLite** (good for development).

## Local SQLite

### Configuration

Create or edit `.env`:
```bash
TURSO_DATABASE_URL=file:fragile-city.db
```

### Advantages

✅ No internet connection required  
✅ Zero external dependencies  
✅ No account signup needed  
✅ Perfect for testing and development  

### Disadvantages

❌ Database file only accessible locally  
❌ No built-in backups  
❌ Limited to single machine  

### File Location

The database is created as `fragile-city.db` in the project root.

**Backup:**
```bash
cp fragile-city.db backups/fragile-city-$(date +%Y%m%d).db
```

**Reset:**
```bash
rm fragile-city.db
npm start  # Creates fresh database
```

## Turso Cloud

### Why Turso?

✅ SQLite compatibility (same queries work)  
✅ Edge-replicated globally  
✅ Free tier: 500 databases, 1 billion row reads/month  
✅ Automatic backups  
✅ Access from anywhere  
✅ Built-in point-in-time recovery  

### Setup Steps

#### 1. Install Turso CLI

**Linux/macOS:**
```bash
curl -sSfL https://get.tur.so/install.sh | bash
```

**Windows:**
```powershell
powershell -c "irm https://get.tur.so/install.ps1 | iex"
```

#### 2. Sign Up

```bash
turso auth signup
```

This opens your browser for authentication.

#### 3. Create Database

```bash
turso db create fragile-city
```

**Output:**
```
Created database fragile-city in 2.3 seconds.
Database URL: libsql://fragile-city-yourname.turso.io
```

#### 4. Get Credentials

```bash
turso db show fragile-city
```

**Output:**
```
Name:           fragile-city
URL:            libsql://fragile-city-yourname.turso.io
ID:             ...
Version:        ...
Locations:      sjc
Size:           8.2 kB
```

#### 5. Create Auth Token

```bash
turso db tokens create fragile-city
```

**Output:**
```
eyJhbGciOiJFZERTQSIsInR5cCI6IkpXVCJ9...
```

⚠️ **Save this token** - it won't be shown again!

#### 6. Configure Environment

Edit `.env`:
```bash
TURSO_DATABASE_URL=libsql://fragile-city-yourname.turso.io
TURSO_AUTH_TOKEN=eyJhbGciOiJFZERTQSIsInR5cCI6IkpXVCJ9...
```

### Turso CLI Commands

**List databases:**
```bash
turso db list
```

**Access database shell:**
```bash
turso db shell fragile-city
```

**Show database stats:**
```bash
turso db show fragile-city
```

**Delete database:**
```bash
turso db destroy fragile-city
```

**View recent operations:**
```bash
turso db inspect fragile-city
```

### Locations (Replication)

By default, databases are created in the nearest region. Add replicas:

```bash
turso db replicate fragile-city lhr  # London
turso db replicate fragile-city syd  # Sydney
turso db replicate fragile-city gru  # São Paulo
```

View available locations:
```bash
turso db locations
```

### Backups

**Create manual backup:**
```bash
turso db dump fragile-city > backup-$(date +%Y%m%d).sql
```

**Point-in-time recovery** (Pro plan):
```bash
turso db restore fragile-city --timestamp "2026-02-13T12:00:00Z"
```

## Switching Between Databases

### SQLite → Turso

1. Create Turso database
2. Update `.env` with Turso credentials
3. Run scraper once to populate Turso
4. (Optional) Import SQLite data:

```bash
# Dump SQLite data
sqlite3 fragile-city.db .dump > export.sql

# Import to Turso
turso db shell fragile-city < export.sql
```

### Turso → SQLite

1. Export from Turso:
   ```bash
   turso db dump fragile-city > export.sql
   ```

2. Import to SQLite:
   ```bash
   sqlite3 fragile-city.db < export.sql
   ```

3. Update `.env`:
   ```bash
   TURSO_DATABASE_URL=file:fragile-city.db
   ```

## Querying the Database

### Using Turso Shell

```bash
turso db shell fragile-city
```

```sql
-- Show tables
.tables

-- Count scrape runs
SELECT COUNT(*) FROM scrape_runs;

-- Latest cities
SELECT name, citizens, pollution 
FROM cities 
WHERE scrape_run_id = (SELECT id FROM scrape_runs ORDER BY scraped_at DESC LIMIT 1)
ORDER BY citizens DESC 
LIMIT 10;
```

### Using SQLite CLI

```bash
sqlite3 fragile-city.db
```

```sql
-- Same queries as above
```

### Using Node.js

```bash
node lib/query.js --query "SELECT * FROM scrape_runs LIMIT 5"
```

## Database Size

**Expected growth:**
- ~100 KB per scrape run
- ~20 cities × 75 buildings = ~1,500 rows per scrape
- Daily (24 scrapes): ~2.4 MB/day
- Monthly: ~72 MB/month
- Yearly: ~900 MB/year

**Turso Free Tier:**
- 9 GB storage
- 1 billion row reads/month
- 25 million row writes/month

This is **more than enough** for hourly scraping for years.

## Data Retention

### Automatic Cleanup (Optional)

Add to your cron job to keep last 30 days only:

```sql
DELETE FROM scrape_runs 
WHERE scraped_at < datetime('now', '-30 days');
```

**⚠️ Warning:** This uses cascade delete - all related data will be deleted too.

### Archive Old Data

```bash
# Export data older than 30 days
node lib/query.js --query "
  SELECT * FROM scrape_runs 
  WHERE scraped_at < datetime('now', '-30 days')
" > archive.json

# Then delete
```

## Performance Tips

### Indexes

The scraper creates these indexes automatically:
- `idx_cities_scrape_run` - Fast filtering by scrape run
- `idx_cities_name` - Fast city name lookups
- `idx_city_details_scrape_run` - Fast detail queries
- `idx_city_details_name` - Fast city detail lookups
- `idx_scrape_runs_scraped_at` - Fast time-based queries

### Query Optimization

**❌ Slow:**
```sql
SELECT * FROM city_details WHERE json_extract(buildings, '$.huts') > 10;
```

**✅ Fast:**
```sql
-- Add a computed column (one-time setup)
ALTER TABLE city_details ADD COLUMN hut_count INTEGER;
UPDATE city_details SET hut_count = json_extract(buildings, '$.huts');
CREATE INDEX idx_hut_count ON city_details(hut_count);

-- Then query
SELECT * FROM city_details WHERE hut_count > 10;
```

## Troubleshooting

### "Failed to connect to Turso"

1. Check internet connection
2. Verify credentials:
   ```bash
   turso db show fragile-city
   ```
3. Regenerate token:
   ```bash
   turso db tokens create fragile-city
   ```

### "Database locked" (SQLite)

Another process is accessing the database. Close other connections or use WAL mode:

```sql
PRAGMA journal_mode=WAL;
```

### Token Expired

Turso tokens don't expire, but if you revoke one:

```bash
# List tokens
turso db tokens list fragile-city

# Create new token
turso db tokens create fragile-city
```

## Next Steps

- **[Database Schema](Database-Schema)** - Tables and structure
- **[Query Examples](Query-Examples)** - Analytics queries
- **[Scheduled Execution](Scheduled-Execution)** - Automate scraping
