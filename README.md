# Expenses

The first version of an expense dashboard page, started for a hackathon in January 2024.

> **Status: a design, not a working app.** The totals show placeholders, and the table and chart use sample data.

## What is here

- `index.html`: the dashboard with a sidebar, totals, a table and a line chart
- `studentDetails.html`: a page for one category
- `data.json`: sample data for the chart. Its field names come from an earlier student dashboard idea.

## Run it

The chart loads a JSON file, so the page needs a small local server:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000`. It needs a recent browser. Chart.js and the icons load from the internet.
