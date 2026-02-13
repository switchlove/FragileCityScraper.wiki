# Installation

## Requirements

- **Node.js** v14 or higher
- **npm** (comes with Node.js)
- **Git** (for cloning the repository)

## Step 1: Clone the Repository

```bash
git clone https://github.com/yourusername/fragile-city-scraper.git
cd fragile-city-scraper
```

## Step 2: Install Dependencies

```bash
npm install
```

This will install:
- `axios` - HTTP client for web requests
- `cheerio` - HTML parsing and DOM traversal
- `@libsql/client` - Turso/SQLite database client
- `dotenv` - Environment variable management

## Step 3: Configure Environment

Create a `.env` file in the project root:

```bash
cp .env.example .env
```

### For Local Development (SQLite)

Edit `.env` and set:
```
TURSO_DATABASE_URL=file:fragile-city.db
```

The database file will be created automatically on first run.

### For Production (Turso Cloud)

1. Sign up at [turso.tech](https://turso.tech)
2. Install Turso CLI:
   ```bash
   curl -sSfL https://get.tur.so/install.sh | bash
   ```
3. Create a database:
   ```bash
   turso db create fragile-city
   ```
4. Get your credentials:
   ```bash
   turso db show fragile-city
   ```
5. Update `.env`:
   ```
   TURSO_DATABASE_URL=libsql://your-database.turso.io
   TURSO_AUTH_TOKEN=your-token-here
   ```

## Step 4: Verify Installation

Test the scraper:

```bash
npm start
```

You should see:
- City list being scraped
- Wars data collected
- Individual cities scraped in parallel
- Data saved to `data/` directory
- Database initialization and save confirmation

## Directory Structure After Installation

```
fragile-city-scraper/
├── node_modules/         # Installed dependencies
├── lib/                  # Helper modules
├── data/                 # JSON backups (created on first run)
├── logs/                 # Scrape logs (created by run-scraper.sh)
├── .env                  # Your configuration (don't commit!)
├── .env.example          # Template
├── package.json          # Dependencies
└── fragile-city.db       # SQLite database (if using local)
```

## Troubleshooting

### `npm install` fails

**Solution**: Update Node.js to v14 or higher
```bash
node --version  # Check version
```

### Permission errors on `run-scraper.sh`

**Solution**: Make the script executable
```bash
chmod +x run-scraper.sh
```

### Cannot connect to Turso

**Solution**: Verify your credentials
```bash
turso db show fragile-city  # Re-fetch credentials
```

Check that `.env` has both `TURSO_DATABASE_URL` and `TURSO_AUTH_TOKEN` set.

## Next Steps

- **[Configuration](Configuration)** - Customize scraper settings
- **[Usage](Usage)** - Run your first scrape
- **[Database Setup](Database-Setup)** - Understand database options
