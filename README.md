<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/images/banner-dark.svg">
  <img src=".github/images/banner-light.svg" alt="Spendello. Know where your money goes. Alone or as a family." width="100%">
</picture>

<br>

<img src=".github/images/coming-soon.svg" alt="Coming soon to Android" height="52">

**[Take the tour](#take-the-tour)** · **[Privacy](#your-money-stays-your-business)** · **[Questions](#questions)**

</div>

Spendello is a money manager for your phone. Write down what you spend and earn in a few taps, see where it goes, and keep a separate book for yourself, your family or a trip. It works without an account and without the internet.

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/images/tour-dark.gif">
  <img src=".github/images/tour-light.gif" alt="Moving through Spendello: the days of a month, the calendar, the statistics, the accounts and a new entry" width="340">
</picture>

<sub>All pictures on this page use invented data.</sub>

</div>

## Take the tour

Select a page to open it.

<details open>
<summary><b>Daily</b>: what did I spend, and what is left?</summary>
<br>

Every day as a card, with what is left this month and what is safe to spend until the month ends. The same page also has a calendar, a list of months, totals and notes.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/images/daily-dark.png">
  <img src=".github/images/daily-light.png" alt="Two phones: the list of entries by day under a purple card with the money left this month, and the month calendar with the total of each day" width="100%">
</picture>
</details>

<details>
<summary><b>New entry</b>: how fast is it?</summary>
<br>

Pick the account, the category and the amount. The pad at the bottom moves you from one to the next and can do sums. A note you used before brings its category back.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/images/entry-dark.png">
  <img src=".github/images/entry-light.png" alt="Two phones: the form for a new expense with the category picker, and with the amount pad" width="100%">
</picture>
</details>

<details>
<summary><b>Stats</b>: where does my money go?</summary>
<br>

A ring for the month, week or year, with every category below it. Open one to see its months and its entries.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/images/stats-dark.png">
  <img src=".github/images/stats-light.png" alt="Two phones: a ring of expenses by category, and the page of one category with its monthly line" width="100%">
</picture>
</details>

<details>
<summary><b>Accounts</b>: what do I own and owe?</summary>
<br>

Cash, bank accounts, cards and savings in one place, in any currency, with a line that shows how each balance moved.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/images/accounts-dark.png">
  <img src=".github/images/accounts-light.png" alt="Two phones: the list of accounts with the total, and the page of one account with its graph" width="100%">
</picture>
</details>

<details>
<summary><b>Budgets and bills</b>: will it last?</summary>
<br>

Set a budget for everything or for one category, and see how far you are. Bills show what is due next, and can remind you.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/images/budgets-dark.png">
  <img src=".github/images/budgets-light.png" alt="Two phones: budgets with progress bars, and the list of coming bills" width="100%">
</picture>
</details>

<details>
<summary><b>Books</b>: can I keep things apart?</summary>
<br>

One book for every day, one for the family, one for a trip. Each has its own accounts, categories and currency, and you can move money between them. A new entry can go into any book without opening it first. A book can stay private or be shared.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/images/books-dark.png">
  <img src=".github/images/books-light.png" alt="Two phones: the list of books, and a trip book in Japanese yen" width="100%">
</picture>
</details>

<details>
<summary><b>Colours</b>: can it look like mine?</summary>
<br>

Three sets of colours, each light and dark. Every main category can have its own icon and colour.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/images/colours-dark.png">
  <img src=".github/images/colours-light.png" alt="Three phones with the same page in violet and mint, tide and gold, and graphite and lime" width="100%">
</picture>
</details>

There is more: repeating entries, paying in instalments, credit card statements, tags, bookmarks, search, photos of receipts, a home-screen widget, reminders, and a lock with a passcode or your fingerprint.

## Your money stays your business

```mermaid
flowchart LR
  subgraph phone["Your phone"]
    private["Private books"]
    shared["Shared books"] --> lock["Encrypted"]
  end
  lock -. only shared books .-> cloud[("Server")]
  cloud -.-> family["Phones of the people you accept"]
```

**Private books never leave your phone**, unless you export or back them up yourself, or turn on the daily backup to your own Google Drive. That backup holds all your books and photos and is not encrypted, so anyone with access to that Google account can open it. In your Drive, the app can only see the files it made itself.

There are no ads and there is no tracking. To get exchange rates, the app sends a public rate service the codes of currencies, such as USD, and, for the combined totals of your books, the years it needs rates for. It never sends amounts or entries. You can switch the automatic updates off.

A shared book is encrypted on your phone before it is sent, and only the people in that book can read it. The server sees which accounts share a book, when, and how much data they send, but no names, amounts or notes. Photos stay on the phone that added them.

## Questions

<details>
<summary><b>When can I get it?</b></summary>
<br>

Spendello is being tested on Android phones and tablets now. Select **Watch**, then **Custom**, then **Releases** at the top of this page, and GitHub tells you when it is out. An iPhone version may follow.
</details>

<details>
<summary><b>Do I need an account?</b></summary>
<br>

No. You only sign in, with Google, if you want to share a book or back up to Google Drive.
</details>

<details>
<summary><b>Can I use more than one currency?</b></summary>
<br>

Yes. You choose a main currency when you first open the app, and every book can have its own. Entries in other currencies are converted and keep the original amount. The rates update by themselves once a day, or you set your own.
</details>

<details>
<summary><b>Can I bring my data, and take it out again?</b></summary>
<br>

Yes. Spendello reads CSV and tab-separated files, for example from another money app, and shows you everything before it is saved. It writes Excel, CSV and PDF files.
</details>

<details>
<summary><b>What if I lose my phone?</b></summary>
<br>

Private books are only on your phone, so turn on the daily backup to your Google Drive, or make a backup now and then and keep the file somewhere else. Shared books come back with your Google account and the recovery code you wrote down.
</details>

<details>
<summary><b>Who can see a shared book?</b></summary>
<br>

Only the people you accept. They see and can change everything in that book, old entries too. Your other books stay invisible to them.
</details>

Something else? [Ask here](https://github.com/arifnowfel/spendello/issues).

## Copyright

Copyright © 2026 Arif Ahmed Nowfel. All rights reserved. The source code is not public.
