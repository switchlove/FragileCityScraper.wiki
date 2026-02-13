# Fragile City Scraper

Welcome to the Fragile City Scraper wiki! This tool automatically scrapes and tracks data from [fragile.city](https://fragile.city/), an MMO game about urban design and civilization collapse.

## 🎯 What Does This Do?

This scraper collects comprehensive data from Fragile City including:

- **Global Statistics** - Game year/day, total cities, population, pollution levels
- **City Lists** - All active cities with population and pollution data
- **Detailed City Data** - For each active city:
  - 15 city statistics (housing, jobs, energy, money, happiness, etc.)
  - 6 education/job levels with employment data
  - 27 resource types with current/max amounts
  - 73-76 building types with exact counts
- **Wars** - Active conflicts between cities with missile counts
- **Historical Tracking** - Database storage for trend analysis over time

## 🚀 Quick Links

### Getting Started
- **[Installation](Installation)** - Set up dependencies and environment
- **[Configuration](Configuration)** - Database setup (Turso or SQLite)
- **[Usage](Usage)** - Run the scraper and query data

### Automation
- **[Scheduled Execution](Scheduled-Execution)** - Set up hourly cron jobs
- **[Database Setup](Database-Setup)** - Configure Turso Cloud or local SQLite

### Reference
- **[Scraper API](Scraper-API)** - Using the scraper as a module
- **[Database Schema](Database-Schema)** - Tables and data structure
- **[Query Examples](Query-Examples)** - Analytics and data extraction

### Help
- **[Troubleshooting](Troubleshooting)** - Common issues and solutions
- **[FAQ](FAQ)** - Frequently asked questions

## 📊 Key Features

✅ **Parallel Processing** - Configurable concurrency (~3x faster)  
✅ **Automatic Retries** - Exponential backoff for network resilience  
✅ **Data Validation** - Quality checks with warnings  
✅ **Database Integration** - Turso Cloud or local SQLite  
✅ **JSON Backups** - Dual storage strategy  
✅ **Hourly Scheduling** - Automated tracking via cron  
✅ **Historical Analytics** - Track growth and trends over time  

## 📈 Example Use Cases

- Track city population growth over weeks/months
- Monitor pollution trends and cleanup efforts
- Analyze building strategies across cities
- Track war activity and outcomes
- Compare resource production between cities
- Study education level distributions

## 🏗️ Project Structure

```
fragile-city-scraper/
├── index.js              # Main scraper
├── lib/
│   ├── database.js       # Database integration
│   └── query.js          # Example queries
├── data/                 # JSON backups
├── logs/                 # Scrape logs
└── run-scraper.sh        # Cron wrapper
```

## 🔗 External Links

- **Game**: [fragile.city](https://fragile.city/)
- **Turso Database**: [turso.tech](https://turso.tech)
- **GitHub Repository**: [Your Repo Here]

---

**New to the project?** Start with [Installation](Installation) →
