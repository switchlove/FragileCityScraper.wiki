# Query Examples

Practical SQL queries for analyzing Fragile City data.

## Running Queries

### Using the Query Script

```bash
node lib/query.js --query "YOUR_SQL_HERE"
```

### Using Database Shell

**Turso:**
```bash
turso db shell fragile-city
```

**SQLite:**
```bash
sqlite3 fragile-city.db
```

## City Analytics

### Top Cities by Population

```sql
SELECT 
  name, 
  citizens, 
  pollution,
  ROUND(pollution * 1.0 / citizens, 2) as pollution_per_capita
FROM cities 
WHERE scrape_run_id = (SELECT id FROM scrape_runs ORDER BY scraped_at DESC LIMIT 1)
ORDER BY citizens DESC 
LIMIT 20;
```

### Top Polluters

```sql
SELECT 
  name, 
  pollution,
  citizens,
  json_extract(buildings, '$.carbon_capture_plants') as carbon_capture
FROM city_details cd
WHERE scrape_run_id = (SELECT id FROM scrape_runs ORDER BY scraped_at DESC LIMIT 1)
  AND pollution > 0
ORDER BY pollution DESC 
LIMIT 10;
```

### Cleanest Cities

```sql
SELECT 
  name,
  citizens,
  pollution,
  json_extract(stats, '$.pollution.current') as pollution_stat
FROM city_details
WHERE scrape_run_id = (SELECT id FROM scrape_runs ORDER BY scraped_at DESC LIMIT 1)
ORDER BY pollution ASC
LIMIT 10;
```

### Ghost Towns (Low Population)

```sql
SELECT 
  name,
  citizens,
  region,
  year,
  day
FROM city_details
WHERE scrape_run_id = (SELECT id FROM scrape_runs ORDER BY scraped_at DESC LIMIT 1)
  AND citizens < 100
ORDER BY citizens ASC;
```

## Growth Analysis

### City Population Over Time

```sql
SELECT 
  DATE(sr.scraped_at) as date,
  cd.citizens,
  cd.year as game_year,
  cd.day as game_day
FROM city_details cd
JOIN scrape_runs sr ON cd.scrape_run_id = sr.id
WHERE cd.name = 'Arabica'
ORDER BY sr.scraped_at DESC
LIMIT 30;
```

### Population Change (Last Two Scrapes)

```sql
WITH latest AS (
  SELECT id FROM scrape_runs ORDER BY scraped_at DESC LIMIT 1
),
previous AS (
  SELECT id FROM scrape_runs ORDER BY scraped_at DESC LIMIT 1 OFFSET 1
)
SELECT 
  l.name,
  l.citizens as current_pop,
  p.citizens as previous_pop,
  l.citizens - p.citizens as change,
  ROUND((l.citizens - p.citizens) * 100.0 / p.citizens, 2) as percent_change
FROM cities l
LEFT JOIN cities p ON l.name = p.name AND p.scrape_run_id = (SELECT id FROM previous)
WHERE l.scrape_run_id = (SELECT id FROM latest)
  AND p.citizens IS NOT NULL
ORDER BY change DESC
LIMIT 15;
```

### Fastest Growing Cities (Last 24 Hours)

```sql
WITH day_ago AS (
  SELECT id FROM scrape_runs 
  WHERE scraped_at < datetime('now', '-1 day')
  ORDER BY scraped_at DESC 
  LIMIT 1
),
latest AS (
  SELECT id FROM scrape_runs ORDER BY scraped_at DESC LIMIT 1
)
SELECT 
  l.name,
  l.citizens - d.citizens as growth_24h,
  ROUND((l.citizens - d.citizens) * 100.0 / d.citizens, 2) as growth_percent
FROM cities l
JOIN cities d ON l.name = d.name
WHERE l.scrape_run_id = (SELECT id FROM latest)
  AND d.scrape_run_id = (SELECT id FROM day_ago)
ORDER BY growth_24h DESC
LIMIT 10;
```

## Building Analysis

### Most Common Buildings

```sql
SELECT 
  key as building_name,
  SUM(CAST(value AS INTEGER)) as total_count,
  AVG(CAST(value AS INTEGER)) as avg_per_city,
  COUNT(*) as cities_with_building
FROM city_details,
  json_each(buildings)
WHERE scrape_run_id = (SELECT id FROM scrape_runs ORDER BY scraped_at DESC LIMIT 1)
  AND CAST(value AS INTEGER) > 0
GROUP BY key
ORDER BY total_count DESC
LIMIT 20;
```

### Buildings in a Specific City

```sql
SELECT 
  key as building,
  value as count
FROM city_details,
  json_each(buildings)
WHERE name = 'Arabica'
  AND scrape_run_id = (SELECT id FROM scrape_runs ORDER BY scraped_at DESC LIMIT 1)
  AND CAST(value AS INTEGER) > 0
ORDER BY CAST(value AS INTEGER) DESC;
```

### Cities with Most Carbon Capture

```sql
SELECT 
  name,
  citizens,
  json_extract(buildings, '$.carbon_capture_plants') as carbon_plants,
  json_extract(stats, '$.pollution.current') as pollution
FROM city_details
WHERE scrape_run_id = (SELECT id FROM scrape_runs ORDER BY scraped_at DESC LIMIT 1)
  AND json_extract(buildings, '$.carbon_capture_plants') > 0
ORDER BY CAST(json_extract(buildings, '$.carbon_capture_plants') AS INTEGER) DESC
LIMIT 10;
```

### Building Diversity (Unique Building Types)

```sql
SELECT 
  name,
  citizens,
  (SELECT COUNT(*) 
   FROM json_each(cd.buildings) 
   WHERE CAST(value AS INTEGER) > 0) as unique_buildings
FROM city_details cd
WHERE scrape_run_id = (SELECT id FROM scrape_runs ORDER BY scraped_at DESC LIMIT 1)
ORDER BY unique_buildings DESC
LIMIT 15;
```

## Resource Analysis

### Cities with Most Food

```sql
SELECT 
  name,
  citizens,
  json_extract(resources, '$.food.current') as food,
  json_extract(resources, '$.food.max') as food_capacity,
  ROUND(
    CAST(json_extract(resources, '$.food.current') AS REAL) * 100.0 / 
    CAST(json_extract(resources, '$.food.max') AS REAL), 
    1
  ) as food_percent
FROM city_details
WHERE scrape_run_id = (SELECT id FROM scrape_runs ORDER BY scraped_at DESC LIMIT 1)
ORDER BY CAST(json_extract(resources, '$.food.current') AS INTEGER) DESC
LIMIT 10;
```

### Resource Shortage Detection

```sql
SELECT 
  name,
  key as resource,
  CAST(json_extract(value, '$.current') AS INTEGER) as current,
  CAST(json_extract(value, '$.max') AS INTEGER) as max,
  ROUND(
    CAST(json_extract(value, '$.current') AS REAL) * 100.0 / 
    CAST(json_extract(value, '$.max') AS REAL),
    1
  ) as percent_full
FROM city_details,
  json_each(resources)
WHERE scrape_run_id = (SELECT id FROM scrape_runs ORDER BY scraped_at DESC LIMIT 1)
  AND CAST(json_extract(value, '$.current') AS REAL) * 100.0 / 
      CAST(json_extract(value, '$.max') AS REAL) < 20
ORDER BY percent_full ASC
LIMIT 20;
```

## Happiness & Quality of Life

### Happiest Cities

```sql
SELECT 
  name,
  citizens,
  json_extract(stats, '$.happiness.current') as happiness,
  json_extract(stats, '$.wellness.current') as wellness,
  json_extract(stats, '$.safety.current') as safety,
  json_extract(stats, '$.crime.current') as crime
FROM city_details
WHERE scrape_run_id = (SELECT id FROM scrape_runs ORDER BY scraped_at DESC LIMIT 1)
ORDER BY CAST(json_extract(stats, '$.happiness.current') AS INTEGER) DESC
LIMIT 10;
```

### Cities with High Crime

```sql
SELECT 
  name,
  citizens,
  json_extract(stats, '$.crime.current') as crime,
  json_extract(stats, '$.safety.current') as safety,
  json_extract(stats, '$.disorder.current') as disorder
FROM city_details
WHERE scrape_run_id = (SELECT id FROM scrape_runs ORDER BY scraped_at DESC LIMIT 1)
  AND CAST(json_extract(stats, '$.crime.current') AS INTEGER) > 50
ORDER BY CAST(json_extract(stats, '$.crime.current') AS INTEGER) DESC;
```

## War Analysis

### Active Wars

```sql
SELECT 
  attacker,
  defender,
  missiles,
  CASE WHEN both_active = 1 THEN 'ACTIVE' ELSE 'INACTIVE' END as status
FROM wars
WHERE scrape_run_id = (SELECT id FROM scrape_runs ORDER BY scraped_at DESC LIMIT 1)
ORDER BY missiles DESC;
```

### Cities Under Attack

```sql
SELECT 
  w.defender as city,
  COUNT(*) as times_attacked,
  SUM(w.missiles) as total_missiles,
  GROUP_CONCAT(w.attacker, ', ') as attackers
FROM wars w
WHERE scrape_run_id = (SELECT id FROM scrape_runs ORDER BY scraped_at DESC LIMIT 1)
GROUP BY w.defender
ORDER BY total_missiles DESC;
```

### Most Aggressive Cities

```sql
SELECT 
  w.attacker as city,
  COUNT(*) as wars_started,
  SUM(w.missiles) as total_missiles_sent
FROM wars w
WHERE scrape_run_id = (SELECT id FROM scrape_runs ORDER BY scraped_at DESC LIMIT 1)
GROUP BY w.attacker
ORDER BY total_missiles_sent DESC;
```

## Global Trends

### Pollution Trends Over Time

```sql
SELECT 
  DATE(sr.scraped_at) as date,
  gs.total_pollution,
  gs.daily_pollution,
  gs.total_citizens
FROM global_stats gs
JOIN scrape_runs sr ON gs.scrape_run_id = sr.id
ORDER BY sr.scraped_at DESC
LIMIT 30;
```

### Average City Statistics

```sql
SELECT 
  DATE(sr.scraped_at) as date,
  ROUND(AVG(c.citizens), 0) as avg_population,
  ROUND(AVG(c.pollution), 0) as avg_pollution,
  COUNT(*) as city_count,
  MAX(c.citizens) as largest_city
FROM cities c
JOIN scrape_runs sr ON c.scrape_run_id = sr.id
GROUP BY DATE(sr.scraped_at)
ORDER BY date DESC
LIMIT 30;
```

### Game Day Progress

```sql
SELECT 
  scraped_at,
  year,
  day,
  total_cities,
  active_cities,
  total_citizens
FROM global_stats gs
JOIN scrape_runs sr ON gs.scrape_run_id = sr.id
ORDER BY scraped_at DESC
LIMIT 10;
```

## Performance Analysis

### Scrape Performance Over Time

```sql
SELECT 
  DATE(scraped_at) as date,
  AVG(duration_seconds) as avg_duration,
  MIN(duration_seconds) as fastest,
  MAX(duration_seconds) as slowest,
  COUNT(*) as scrapes_per_day
FROM scrape_runs
GROUP BY DATE(scraped_at)
ORDER BY date DESC
LIMIT 30;
```

### Error Tracking

```sql
SELECT 
  scraped_at,
  errors_count,
  warnings_count,
  failed_scrapes,
  successful_scrapes
FROM scrape_runs
WHERE errors_count > 0 OR warnings_count > 0
ORDER BY scraped_at DESC
LIMIT 20;
```

## Regional Analysis

### Cities by Region

```sql
SELECT 
  region,
  COUNT(*) as city_count,
  SUM(citizens) as total_population,
  ROUND(AVG(citizens), 0) as avg_population
FROM city_details
WHERE scrape_run_id = (SELECT id FROM scrape_runs ORDER BY scraped_at DESC LIMIT 1)
  AND region IS NOT NULL
GROUP BY region
ORDER BY total_population DESC;
```

## Export Queries

### Export City List as CSV

```sql
.mode csv
.output cities_export.csv
SELECT 
  name,
  citizens,
  pollution,
  region,
  year,
  day
FROM city_details
WHERE scrape_run_id = (SELECT id FROM scrape_runs ORDER BY scraped_at DESC LIMIT 1)
ORDER BY citizens DESC;
.output stdout
```

### Export Time Series Data

```sql
.mode csv
.output growth_data.csv
SELECT 
  sr.scraped_at,
  cd.name,
  cd.citizens,
  cd.year,
  cd.day
FROM city_details cd
JOIN scrape_runs sr ON cd.scrape_run_id = sr.id
WHERE cd.name IN ('Arabica', 'Laodicea', 'Helltown')
ORDER BY cd.name, sr.scraped_at;
.output stdout
```

## Next Steps

- **[Database Schema](Database-Schema)** - Understand table structure
- **[Scraper API](Scraper-API)** - Use scraper programmatically
- **[Database Setup](Database-Setup)** - Configure your database
