# 🗂 1P OS — One Person Company OS

> *The missing operating system for solopreneurs and freelancers.*

A single HTML file that gives you everything you need to run a one-person business — CRM, project board, invoice register, revenue runway calculator, and a daily task list. All in one beautiful, warm-editorial dashboard. Zero signup. Zero server. Everything in localStorage.

---

## What's Inside

### Dashboard
- **Revenue Runway** — how many months you can operate at current burn rate, color-coded (red < 6mo, amber < 12mo, green)
- **Smart alerts** — overdue invoices, runway warnings, clients past contact threshold
- **Revenue chart** — last 6 months of paid invoices as a bar chart
- **Contact due** — clients you haven't spoken to recently, with one-click log
- **Today's tasks** — a simple daily to-do list that resets each day

### Client Ledger (CRM)
- Track every client with status (Active / Prospect / Lead / Inactive)
- Last contact date with freshness indicator (green/amber/red dot)
- Monthly value, lifetime billed, email, industry, notes
- Click any client to see full detail + invoice history
- One-click "Log Contact Today" button

### Project Board
- Kanban-style: Lead → Proposal → Active → Complete
- Click any card to advance its status
- Deadline tracking with days-remaining and overdue warnings
- Client linkage and project value

### Invoice Register
- Full invoice list with status: Draft / Sent / Paid / Overdue
- Click the status chip to cycle through states
- Summary strip: collected, awaiting payment, overdue, total count
- Auto-generates invoice numbers

### Revenue Runway Calculator
The headline feature: takes your monthly burn (expenses), cash on hand, and active client MRR — shows exactly how many months you can operate without new revenue. Updates live as you add/pay invoices.

---

## Run It

```bash
open index.html
# or
python -m http.server 8080
```

Or deploy to GitHub Pages — it's a static file.

## Try It

Click **Settings → Load Demo Data** to see a populated dashboard with 4 clients, 5 projects, and 6 invoices.

## Export / Import

Settings tab → Export All Data (JSON) saves everything. Import restores it. Your data never leaves your machine.

## License

MIT — one file, open forever.
