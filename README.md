# Fictional Bank Website for Chatbot Testing

A free, static, multi-page website for a **fictional bank**. It exists to test chatbots and to feed their knowledge bases: it is realistic, detailed, and easy to crawl.

> **Everything here is fictional.** The bank, its products, rates, fees, branches, phone numbers and emails are synthetic. Nothing on this site is real financial information or advice.

## Live site

| Page | URL |
|---|---|
| Home | https://abdulraafaykhan.github.io/knowledgebase-harbourline-console-bot/ |
| About | https://abdulraafaykhan.github.io/knowledgebase-harbourline-console-bot/about.html |
| Accounts and Fixed Deposits | https://abdulraafaykhan.github.io/knowledgebase-harbourline-console-bot/accounts.html |
| Cards and Digital Banking | https://abdulraafaykhan.github.io/knowledgebase-harbourline-console-bot/cards-digital.html |
| Loans | https://abdulraafaykhan.github.io/knowledgebase-harbourline-console-bot/loans.html |
| FAQs | https://abdulraafaykhan.github.io/knowledgebase-harbourline-console-bot/faqs.html |
| Contact | https://abdulraafaykhan.github.io/knowledgebase-harbourline-console-bot/contact.html |
| Notices | https://abdulraafaykhan.github.io/knowledgebase-harbourline-console-bot/notices.html |

## What is on the site

- **About:** history, mission, values, leadership and branch network.
- **Accounts and Fixed Deposits:** savings and current accounts, FD rates, KYC documents, inactive accounts and closure rules.
- **Cards and Digital Banking:** debit and credit cards, ATM fees, app and NetBanking, UPI limits, NEFT, RTGS, IMPS, lost-card steps and security tips.
- **Loans:** personal, home, auto and education loans with amounts, tenure, rates by credit score, fees, eligibility and how to apply.
- **FAQs:** 28 questions with short, direct answers.
- **Contact:** phone numbers, emails, branch hours, complaint levels and how to report fraud.
- **Notices:** dated announcements such as maintenance windows and rate changes.

## Screenshots

| Home | Accounts |
|---|---|
| ![Home page](screenshots/home.png) | ![Accounts page](screenshots/accounts.png) |

| Loans | FAQs |
|---|---|
| ![Loans page](screenshots/loans.png) | ![FAQs page](screenshots/faqs.png) |

## Crawl it, reuse it

The site is plain HTML5 and one CSS file. There is no login, no forms, and no JavaScript needed to read the content, so any crawler or scraper can read it directly.

- Every fact is real HTML text: `h1` to `h3`, paragraphs, lists and tables.
- Each FAQ is an `h3` question followed by a `p` answer.
- Links are relative, so you can host the pages anywhere.
- Each page has its own title and meta description.

Good for: RAG and knowledge-base ingestion tests, chatbot demos, scraper and crawler practice, search and embedding experiments, and HTML or CSS templates.

## Use the code

1. Download or clone this repository.
2. Open `website/index.html` in a browser, or upload the `website` folder to any static host.
3. Edit the text to suit your own test data.

Each page ends with a block marked `<!-- Chatbot widget -->`. Replace it with your own chatbot snippet, or delete it.

Free to copy, crawl and adapt for testing, learning and demos.

---

*Keywords: fictional bank website, dummy bank website, sample banking website, chatbot test website, chatbot knowledge base, RAG test data, synthetic data, static HTML website, web scraping practice.*
