# Database Schema

The database consists of 5 tables tracking all scraped data with historical records.

## Tables Overview

```
scrape_runs (metadata for each run)
    ├── global_stats (game-wide statistics)
    ├── cities (city list)
    ├── city_details (detailed city data with JSON)
    └── wars (active conflicts)
```

## Table Definitions

### `scrape_runs`

Metadata for each scrape execution.

| Column | Type | Description |
|--------|------|-------------|
| `id` | INTEGER | Primary key (auto-increment) |
| `scraped_at` | TEXT | ISO 8601 timestamp |
| `version` | TEXT | Scraper version |
| `duration_seconds` | REAL | Total scrape duration |
| `total_cities` | INTEGER | Cities attempted |
| `successful_scrapes` | INTEGER | Successfully scraped |
| `failed_scrapes` | INTEGER | Failed scrapes |
| `concurrency` | INTEGER | Parallel request count |
| `errors_count` | INTEGER | Number of errors |
| `warnings_count` | INTEGER | Number of warnings |

**Example:**
```sql
SELECT * FROM scrape_runs ORDER BY scraped_at DESC LIMIT 1;
```

```
id: 42
scraped_at: 2026-02-13T12:00:00Z
version: 1.0.0
duration_seconds: 6.5
total_cities: 20
successful_scrapes: 20
failed_scrapes: 0
concurrency: 5
errors_count: 0
warnings_count: 0
```

---

### `global_stats`

Game-wide statistics per scrape run.

| Column | Type | Description |
|--------|------|-------------|
| `id` | INTEGER | Primary key |
| `scrape_run_id` | INTEGER | Foreign key to `scrape_runs` |
| `year` | INTEGER | Game year |
| `day` | INTEGER | Game day of year |
| `total_cities` | INTEGER | Total cities in game |
| `active_cities` | INTEGER | Active cities (on homepage) |
| `total_citizens` | INTEGER | Sum of all citizens |
| `total_pollution` | INTEGER | Global pollution level |
| `daily_pollution` | INTEGER | Daily pollution change |

**Example:**
```sql
SELECT * FROM global_stats 
WHERE scrape_run_id = (SELECT id FROM scrape_runs ORDER BY scraped_at DESC LIMIT 1);
```

```
year: 22756
day: 162
total_cities: 2147
active_cities: 20
total_citizens: 1624285
total_pollution: 0
daily_pollution: -71541
```

---

### `cities`

City list data from the homepage.

| Column | Type | Description |
|--------|------|-------------|
| `id` | INTEGER | Primary key |
| `scrape_run_id` | INTEGER | Foreign key to `scrape_runs` |
| `name` | TEXT | City name |
| `url` | TEXT | City URL path |
| `pollution` | INTEGER | City pollution level |
| `citizens` | INTEGER | Population |
| `email_verified` | INTEGER | Email verified (1/0) |
| `is_patron` | INTEGER | Patron status (1/0) |
| `has_contributed` | INTEGER | Has contributed (1/0) |

**Indexes:**
- `idx_cities_scrape_run` on `scrape_run_id`
- `idx_cities_name` on `name`

**Example:**
```sql
SELECT name, citizens, pollution 
FROM cities 
WHERE scrape_run_id = (SELECT id FROM scrape_runs ORDER BY scraped_at DESC LIMIT 1)
ORDER BY citizens DESC 
LIMIT 5;
```

---

### `city_details`

Detailed city information with JSON columns for stats, resources, and buildings.

| Column | Type | Description |
|--------|------|-------------|
| `id` | INTEGER | Primary key |
| `scrape_run_id` | INTEGER | Foreign key to `scrape_runs` |
| `name` | TEXT | City name |
| `region` | TEXT | Geographic region |
| `year` | INTEGER | City's current year |
| `day` | INTEGER | City's day of year |
| `season` | TEXT | Current season |
| `citizens` | INTEGER | Population |
| `stats` | TEXT | JSON: city statistics |
| `resources` | TEXT | JSON: resources inventory |
| `buildings` | TEXT | JSON: building counts |

**Indexes:**
- `idx_city_details_scrape_run` on `scrape_run_id`
- `idx_city_details_name` on `name`

#### JSON Structure

**`stats` column:**
```json
{
  "pollution": {"current": 784, "max": 1000},
  "housing": {"current": 98, "max": 100},
  "jobs": {"current": 2547, "max": 3857},
  "energy": {"current": 100, "max": 100},
  "money": {"current": 1234567, "max": 99999999},
  "happiness": {"current": 85, "max": 100},
  "education": {"current": 45, "max": 100},
  "wellness": {"current": 76, "max": 100},
  "safety": {"current": 92, "max": 100},
  "crime": {"current": 3, "max": 100},
  "disorder": {"current": 8, "max": 100},
  "noise": {"current": 15, "max": 100},
  "economy": {"current": 5678, "max": 9999},
  "commerce": {"current": 4321, "max": 9999},
  "fame": {"current": 123, "max": 999}
}
```

**`resources` column:**
```json
{
  "food": {"current": 12345, "max": 50000},
  "sulfur": {"current": 234, "max": 1000},
  "uranium": {"current": 45, "max": 500},
  "steel": {"current": 8765, "max": 20000},
  "wood": {"current": 3456, "max": 15000},
  "stone": {"current": 6789, "max": 25000},
  // ... 21 more resources
}
```

**`buildings` column:**
```json
{
  "huts": 41,
  "bike_lanes": 12,
  "high_rises": 10,
  "megablocks": 7,
  "doctor_offices": 10,
  "carbon_capture_plants": 6,
  "nature_preserves": 5,
  "transit_centers": 0,
  "bus_lines": 6,
  // ... 64 more building types
}
```

#### Querying JSON Data

**Extract single value:**
```sql
SELECT 
  name,
  json_extract(buildings, '$.huts') as huts,
  json_extract(stats, '$.pollution.current') as pollution
FROM city_details
WHERE name = 'Arabica';
```

**Filter by JSON value:**
```sql
SELECT name, citizens
FROM city_details
WHERE json_extract(buildings, '$.carbon_capture_plants') > 5;
```

**Aggregate JSON values:**
```sql
SELECT 
  AVG(CAST(json_extract(stats, '$.happiness.current') AS REAL)) as avg_happiness
FROM city_details
WHERE scrape_run_id = (SELECT id FROM scrape_runs ORDER BY scraped_at DESC LIMIT 1);
```

---

### `wars`

Active wars between cities.

| Column | Type | Description |
|--------|------|-------------|
| `id` | INTEGER | Primary key |
| `scrape_run_id` | INTEGER | Foreign key to `scrape_runs` |
| `attacker` | TEXT | Attacking city name |
| `defender` | TEXT | Defending city name |
| `attacker_url` | TEXT | Attacker city URL |
| `defender_url` | TEXT | Defender city URL |
| `missiles` | INTEGER | Missiles launched |
| `attacker_active` | INTEGER | Attacker is active (1/0) |
| `defender_active` | INTEGER | Defender is active (1/0) |
| `both_active` | INTEGER | Both cities active (1/0) |

**Example:**
```sql
SELECT attacker, defender, missiles, both_active
FROM wars
WHERE scrape_run_id = (SELECT id FROM scrape_runs ORDER BY scraped_at DESC LIMIT 1)
ORDER BY missiles DESC;
```

---

## Relationships

```
scrape_runs (1) ─┬─── (many) global_stats
                 ├─── (many) cities
                 ├─── (many) city_details
                 └─── (many) wars
```

All child tables have `scrape_run_id` foreign key to track which scrape they came from.

## Common Queries

### Latest Scrape Data

```sql
-- Get latest scrape run ID
SELECT id FROM scrape_runs ORDER BY scraped_at DESC LIMIT 1;

-- Use in subquery
SELECT * FROM cities 
WHERE scrape_run_id = (SELECT id FROM scrape_runs ORDER BY scraped_at DESC LIMIT 1);
```

### Time-Series Data

```sql
-- City growth over time
SELECT 
  sr.scraped_at,
  cd.citizens,
  cd.year,
  cd.day
FROM city_details cd
JOIN scrape_runs sr ON cd.scrape_run_id = sr.id
WHERE cd.name = 'Arabica'
ORDER BY sr.scraped_at;
```

### Comparing Scrapes

```sql
-- Population change between two scrapes
WITH latest AS (
  SELECT id FROM scrape_runs ORDER BY scraped_at DESC LIMIT 1
),
previous AS (
  SELECT id FROM scrape_runs ORDER BY scraped_at DESC LIMIT 1 OFFSET 1
)
SELECT 
  l.name,
  l.citizens - p.citizens as population_change
FROM cities l
JOIN cities p ON l.name = p.name
WHERE l.scrape_run_id = (SELECT id FROM latest)
  AND p.scrape_run_id = (SELECT id FROM previous)
ORDER BY population_change DESC;
```

### Aggregate Statistics

```sql
-- Average city size per scrape
SELECT 
  sr.scraped_at,
  AVG(c.citizens) as avg_population,
  MAX(c.citizens) as max_population,
  COUNT(*) as city_count
FROM cities c
JOIN scrape_runs sr ON c.scrape_run_id = sr.id
GROUP BY sr.id
ORDER BY sr.scraped_at DESC
LIMIT 10;
```

## Storage Estimates

**Per scrape run:**
- 1 row in `scrape_runs` (~200 bytes)
- 1 row in `global_stats` (~100 bytes)
- ~20 rows in `cities` (~2 KB)
- ~20 rows in `city_details` (~80 KB with JSON)
- ~5 rows in `wars` (~500 bytes)

**Total per scrape: ~83 KB**

**Hourly scraping:**
- Day: ~2 MB
- Month: ~60 MB
- Year: ~720 MB

## Next Steps

- **[Query Examples](Query-Examples)** - Analytics queries
- **[Database Setup](Database-Setup)** - Configuration guide
- **[Scraper API](Scraper-API)** - Module usage
