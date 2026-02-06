# Roz Tech Lead Dashboard

Web dashboard for managing all leads in one place.

## Quick Start

```bash
cd dashboard
node server.js
```

Open http://localhost:3000 in your browser.

## Features

- ✅ View all 560+ leads in sortable table
- ✅ Filter by category (fitness, restaurant, salon, etc.)
- ✅ Filter by status (new, contacted, sent, replied)
- ✅ Search by business name
- ✅ Export to CSV
- ✅ Real-time stats (total, with email, sent, pending)
- ✅ Mobile responsive

## API Endpoint

`GET /api/leads` - Returns all leads as JSON

## Screenshots

- Header with stats cards
- Filter bar with search and dropdowns
- Leads table with status badges
- Pagination for large datasets

## Development

To add real data:
1. Make sure `../leads.json` exists
2. Dashboard will auto-load from API
3. Or replace sample data in index.html with your actual data

## Deployment

For production deployment:
```bash
# Option 1: Deploy to Vercel
vercel --prod

# Option 2: Deploy to Netlify
drag and drop dashboard folder

# Option 3: Keep running locally
pm2 start server.js --name "lead-dashboard"
```
