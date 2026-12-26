# Expense tracker

A personal expense tracker in a single HTML file. It shows what is left to spend this week and this month, where the money went, and money lent and borrowed, all in rupees.

- Add, edit and delete expenses by category, note, date and payment method
- Weekly and monthly limits, with a "safe to spend today" amount
- Lent and borrowed money, kept separate from the limits
- Monthly breakdown by category, search, and CSV download
- View-only for everyone except the owner, who alone sees income, rent and loans
- Light and dark mode, for phone and desktop

## Running it

The page is built to run as a Claude artifact and uses the storage Claude provides there (`window.claude`). Opened as a plain file or hosted elsewhere, such as on GitHub Pages, it only shows a message that it can't open there.

## Your data

No expenses are stored in this repository. They live in the artifact's own database. That database's access rules, which are not part of this repository, are what stop other people from making changes. The limits in the code are example starting values, and you can change them on the Limits screen.
