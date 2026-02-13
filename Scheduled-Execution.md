# Scheduled Execution

Set up automatic hourly scraping using cron or PM2.

## Option 1: Cron (Recommended)

### Quick Setup

1. **Make script executable:**
   ```bash
   chmod +x run-scraper.sh
   ```

2. **Edit your crontab:**
   ```bash
   crontab -e
   ```

3. **Add hourly schedule:**
   ```
   0 * * * * /path/to/fragile-city-scraper/run-scraper.sh
   ```

   Replace `/path/to/fragile-city-scraper` with your actual installation path.

### Alternative Schedules

**Every 30 minutes:**
```
*/30 * * * * /path/to/fragile-city-scraper/run-scraper.sh
```

**Every 2 hours:**
```
0 */2 * * * /path/to/fragile-city-scraper/run-scraper.sh
```

**Every 6 hours:**
```
0 */6 * * * /path/to/fragile-city-scraper/run-scraper.sh
```

**Daily at 3 AM:**
```
0 3 * * * /path/to/fragile-city-scraper/run-scraper.sh
```

**Twice daily (6 AM and 6 PM):**
```
0 6,18 * * * /path/to/fragile-city-scraper/run-scraper.sh
```

### Cron Format Reference

```
┌───────────── minute (0-59)
│ ┌───────────── hour (0-23)
│ │ ┌───────────── day of month (1-31)
│ │ │ ┌───────────── month (1-12)
│ │ │ │ ┌───────────── day of week (0-6, Sunday=0)
│ │ │ │ │
* * * * * /path/to/script.sh
```

### Verify Cron Job

**Check cron is running:**
```bash
sudo systemctl status cron
```

**List your cron jobs:**
```bash
crontab -l
```

**View cron system logs:**
```bash
# Ubuntu/Debian
grep CRON /var/log/syslog | tail -20

# CentOS/RHEL
grep CRON /var/log/cron | tail -20
```

## Option 2: PM2 (Advanced)

PM2 provides automatic restarts, monitoring, and process management.

### Installation

```bash
npm install -g pm2
```

### Start with Cron Pattern

**Hourly execution:**
```bash
pm2 start index.js \
  --name fragile-city-scraper \
  --cron "0 * * * *" \
  --no-autorestart
```

**Every 30 minutes:**
```bash
pm2 start index.js \
  --name fragile-city-scraper \
  --cron "*/30 * * * *" \
  --no-autorestart
```

### PM2 Commands

**View logs:**
```bash
pm2 logs fragile-city-scraper
```

**Monitor in real-time:**
```bash
pm2 monit
```

**Restart job:**
```bash
pm2 restart fragile-city-scraper
```

**Stop job:**
```bash
pm2 stop fragile-city-scraper
```

**Delete job:**
```bash
pm2 delete fragile-city-scraper
```

### Persist PM2 on Reboot

```bash
# Save current PM2 process list
pm2 save

# Generate startup script
pm2 startup

# Follow the instructions shown
```

## Monitoring

### View Scraper Logs

**Latest logs:**
```bash
ls -lt logs/ | head -10
```

**Follow live scraping:**
```bash
tail -f logs/scrape-$(date +%Y%m%d)*.log
```

**Search for errors:**
```bash
grep -i error logs/*.log
```

**Count successful scrapes today:**
```bash
grep "Scrape completed successfully" logs/scrape-$(date +%Y%m%d)*.log | wc -l
```

### Database Health Check

**Check recent scrape runs:**
```bash
node lib/query.js --query "
  SELECT 
    scraped_at,
    successful_scrapes,
    total_cities,
    duration_seconds
  FROM scrape_runs 
  ORDER BY scraped_at DESC 
  LIMIT 10
"
```

**Check for errors:**
```bash
node lib/query.js --query "
  SELECT * FROM scrape_runs 
  WHERE errors_count > 0 
  ORDER BY scraped_at DESC 
  LIMIT 5
"
```

### Log Cleanup

The `run-scraper.sh` script automatically deletes logs older than 7 days.

Manual cleanup:
```bash
# Delete logs older than 30 days
find logs -name "scrape-*.log" -mtime +30 -delete

# Keep only last 100 logs
ls -t logs/scrape-*.log | tail -n +101 | xargs rm -f
```

## Notifications (Optional)

### Email on Failure

Edit `run-scraper.sh` and add:

```bash
# After the node index.js line
if [ $? -ne 0 ]; then
    echo "Scrape failed at $(date)" | mail -s "Fragile City Scrape Failed" your@email.com
fi
```

### Discord Webhook

Install `curl` and add to `run-scraper.sh`:

```bash
# After successful scrape
WEBHOOK_URL="https://discord.com/api/webhooks/..."
curl -X POST "$WEBHOOK_URL" \
  -H "Content-Type: application/json" \
  -d '{"content": "Fragile City scrape completed successfully!"}'
```

### Slack Webhook

```bash
WEBHOOK_URL="https://hooks.slack.com/services/..."
curl -X POST "$WEBHOOK_URL" \
  -H "Content-Type: application/json" \
  -d '{"text": "Fragile City scrape completed!"}'
```

## Troubleshooting

### Cron Job Not Running

1. **Check cron service:**
   ```bash
   sudo systemctl status cron
   ```

2. **Restart cron:**
   ```bash
   sudo systemctl restart cron
   ```

3. **Verify absolute paths:**
   Use full paths in crontab, not relative paths.

4. **Add logging to crontab:**
   ```
   0 * * * * /path/to/run-scraper.sh >> /tmp/cron.log 2>&1
   ```

### Environment Variables Not Loading

Cron doesn't load your shell environment. Solutions:

1. **Use absolute path to node:**
   ```bash
   # In run-scraper.sh
   /usr/bin/node index.js
   ```

2. **Source .env explicitly:**
   ```bash
   # In run-scraper.sh
   export $(cat .env | xargs)
   node index.js
   ```

### Permission Denied

```bash
chmod +x run-scraper.sh
```

### High Memory Usage with PM2

PM2 keeps logs in memory. Clear old logs:
```bash
pm2 flush
```

Or disable logging:
```bash
pm2 start index.js --name fragile-city --cron "0 * * * *" --no-autorestart --log /dev/null
```

## Next Steps

- **[Troubleshooting](Troubleshooting)** - Common issues
- **[Query Examples](Query-Examples)** - Analyze collected data
- **[Database Schema](Database-Schema)** - Understand data structure
