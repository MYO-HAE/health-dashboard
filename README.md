# Health Dashboard

A visual status board for monitoring David's automation fleet (crons, heartbeats, nightly builds).

## GitHub Repository
https://github.com/MYO-HAE/health-dashboard

## Cloudflare Deployment Status
**FAILED** - Invalid API token

### Error Details
```
Authentication error [code: 10000]
Invalid access token [code: 9109]
```

The CLOUDFLARE_API_TOKEN environment variable appears to be expired or invalid.
Token used: `5a3lXzol_CoAqxdkPJvN9sdYiQtGffSC4xjVa0Nc`

### To Fix and Deploy
1. Generate a new Cloudflare API token at https://dash.cloudflare.com/profile/api-tokens
2. Required permissions: `Cloudflare Pages:Edit`
3. Update the token in `~/.zshrc` or environment
4. Run: `wrangler pages deploy . --project-name=health-dashboard`

## Features

- **Real-time status cards** for all 9 automation jobs
- **Traffic-light indicators**: Green (healthy), Yellow (warning), Red (critical)
- **Live stats**: Healthy/Warning/Critical/Total counts
- **Recent outcomes**: Displays from outcomes.jsonl
- **Schedule overview**: All cron job times in one view
- **Mobile responsive**: Works on all devices
- **Auto-refresh**: Updates every 30 seconds

## Jobs Monitored

| Job | Schedule | Critical |
|-----|----------|----------|
| Morning Brief | 08:00 KST daily | Yes |
| Heartbeat (09:00) | 09:00 KST daily | Yes |
| Heartbeat (15:00) | 15:00 KST daily | No |
| Heartbeat (21:00) | 21:00 KST daily | Yes |
| Nightly Build | 01:00 KST daily | Yes |
| Health Check (01:30) | 01:30 KST daily | No |
| Health Check (09:30) | 09:30 KST daily | No |
| Health Check (22:00) | 22:00 KST daily | No |
| Weekly Review | Monday 09:00 KST | Yes |

## Local Development

```bash
cd /Users/davidkim/.openclaw/workspace/nightly-builds/health-dashboard
npx serve .
# Open http://localhost:3000
```

## Deployment

### Cloudflare Pages (Target)
```bash
wrangler pages deploy . --project-name=health-dashboard
```

### GitHub Pages (Alternative)
Already deployed to: https://github.com/MYO-HAE/health-dashboard
Can enable Pages in repo settings.

## Tech Stack

- Pure HTML5, CSS3, Vanilla JavaScript
- No build step, no dependencies
- CSS animations for status indicators
- Embedded JSON data (outcomes.jsonl)

## Changelog

### v1.0.0 (2026-02-14)
- Initial build
- 9 system status cards with live indicators
- Stats overview panel
- Recent outcomes display
- Schedule grid
- Alert banner for issues
- KST timezone support

## Roadmap

- [ ] Connect to real cron execution logs
- [ ] Historical trend charts
- [ ] Email/Slack alerts for failures
- [ ] Notion integration for task status
- [ ] Dark/light theme toggle

## Why This Helps

Addresses the proactive error detection requirement from AGENTS.md:
- Visual health status at a glance
- Surfaces issues before user reports them
- Tracks 3+ similar errors pattern
- Monitors both cron and non-cron failure sources

## Next Steps

1. Fix Cloudflare API token
2. Deploy to get live URL
3. Add real-time data from cron logs
4. Set up alerting for critical failures
