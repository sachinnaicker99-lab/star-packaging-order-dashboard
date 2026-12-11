# Star Packaging orders (demo)

An order tracking prototype for Star Packaging. Orders move through a screen for each process:
Payment → Artwork & proof → Production → Quality check → Dispatch → Dispatched.

- **Orders (staff):** a board of every open order, plus one screen per process
- **Dashboard:** late orders, orders in each process, and the average time spent in each process
- **Place an order / Track order:** what clients would see

## Demo limits
This version saves orders in each person's own browser (localStorage). Changes made on one computer or phone are
not visible on another. Use "reset sample data" in the header to start again. Prices are sample prices.
A live version needs a shared database and staff logins.
