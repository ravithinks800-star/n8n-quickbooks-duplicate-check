# n8n QuickBooks duplicate bill check: try the bug yourself

A duplicate check can run green and still miss a bill that is already in the books. This practice workflow shows how, and the one number that fixes it.

No QuickBooks login needed. It uses 6 made-up bills, and nothing is posted anywhere.

## Try it (about 2 minutes)

1. Download `1-practice-no-login.json` from this page.
2. In n8n, create a workflow, open the menu and choose **Import from File**. Pick the file.
3. Run it. The bill goes to **New bill: post it**, although it is already in the books. That's the bug, left in on purpose.
4. Open **Find bills (pretend QuickBooks)** and change `const limit = 1` to `100`.
5. Run it again. It goes to **Duplicate: stop**.

## Why it happens

Two suppliers can use the same invoice number. With a limit of 1, the workflow gets one of the two bills, sees a different supplier and decides the invoice is new.

## In the real QuickBooks node

- **Turn Return All off and set Limit to 100.** Then compare the vendor ID on every bill that comes back.
- **Return All with a filter can come back empty**, even when matching bills exist. The node counts every bill in the company without your filter. When fewer match, it asks for another page, gets no bills back and returns an empty list.

I tested this in n8n 2.41.6 with the real QuickBooks node and a simulated QuickBooks. If you see something different in another version, please open an issue.

## What this is not

It's a demo of one check on one sample invoice. It doesn't connect to QuickBooks, read your invoices or create bills. Numbers must match exactly: `1042` and `INV-1042` count as different.

## Want the full version?

[Approved invoices to QuickBooks bills](https://ravithink.gumroad.com/l/quickbooks-bills?ref=github-dup) reads approved invoices from a Google Sheet, checks for duplicates and creates the bills in QuickBooks Online. Paid, $10.

Free: [AI invoice extractor for n8n](https://github.com/ravithinks800-star/n8n-ai-invoice-extractor), which reads PDFs and images into Google Sheets with a local AI model.

## Use

Free for personal and client use. Please don't resell the file itself.
