# 💰 FinCal – Financial Calendar

A self-contained personal finance calendar app. No installation, no server, no dependencies — just open `index.html` in any browser.

## Features

- **Monthly calendar view** with a running balance that rolls over day to day
- **Income & expense tracking** — add transactions to any date
- **Recurring transactions** — daily, weekly, or monthly repeats
- **Starting balance** — set your account balance as a baseline
- **Dark mode** toggle
- **Export / Import** — back up and restore your data as a `.txt` file
- **Persistent storage** — data saves automatically in your browser via localStorage

## Usage

1. Open `index.html` in any modern browser
2. Set your starting balance in ⚙ Settings
3. Click any day on the calendar to add income or expenses
4. Use Settings → Export to back up your data

## Data Format

Exported backups are plain JSON saved as `.txt`:

```json
{
  "startingBalance": 1000.00,
  "transactions": [
    {
      "id": "abc123",
      "name": "Salary",
      "amount": 3000,
      "type": "income",
      "date": "2026-03-01",
      "recurring": "monthly"
    }
  ]
}
```
