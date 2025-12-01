![banner](https://lexis-solutions-apify.fra1.cdn.digitaloceanspaces.com/banners/companies-house-uk.png)

## What does Companies House UK Scraper do?

## 📊 Actor Stats

| Stat | Value |
|------|-------|
| **Version** | `0.0.7` |
| **Last Update** | Dec 1, 2025 |

---



## 💻 Integration Examples

This repository includes example code showing how to integrate the `companies-house-uk-scraper` actor into your projects.

You can find example implementations in the [`examples/`](./examples) folder:
- **TypeScript/JavaScript**: See [`examples/typescript/`](./examples/typescript) for a complete TypeScript example
- **Python**: See [`examples/python/`](./examples/python) for a complete Python example

Each example includes:
- Ready-to-use code templates
- Setup instructions
- Documentation links

---



Our Companies House UK Scraper allows you to easily **extract company information on one or more search terms from Companies House**. To get that data, just enter your search term - for example, company names or industry - and click the "Save & Start" button. You'll get data such as:

<p align="center">
  <img src="https://apify-image-uploads-prod.s3.us-east-1.amazonaws.com/Qmq46vcH6pghURUke/Btjtoj7M6yHdLNFKu-opengraph-image.jpg" alt="Companies House UK Scraper" style="height: 60px; margin-right: 15px;" /><a href="https://apify.com/lexis-solutions/companies-house-uk-scraper" target="_blank">
    <img src="https://img.shields.io/badge/Try%20it%20on-Apify-0066FF?style=for-the-badge&logo=data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iNDA4IiBoZWlnaHQ9IjQwOCIgdmlld0JveD0iMCAwIDQwOCA0MDgiIGZpbGw9Im5vbmUiIHhtbG5zPSJodHRwOi8vd3d3LnczLm9yZy8yMDAwL3N2ZyI+CjxnIGNsaXAtcGF0aD0idXJsKCNjbGlwMF8zNDFfNDE1NykiPgo8cGF0aCBkPSJNMjE4LjY5NSAxMDRIMzAwLjk3QzMwMi42NDMgMTA0IDMwNCAxMDUuMzU3IDMwNCAxMDcuMDNWMjMyLjc2NkMzMDQgMjM1Ljc3OCAzMDAuMDgzIDIzNi45NDUgMjk4LjQzNCAyMzQuNDI1TDIxNi4xNTkgMTA4LjY5QzIxNC44NDEgMTA2LjY3NCAyMTYuMjg3IDEwNCAyMTguNjk1IDEwNFoiIGZpbGw9IndoaXRlIi8+CjxwYXRoIGQ9Ik0xODkuMzA1IDEwNEgxMDcuMDNDMTA1LjM1NyAxMDQgMTA0IDEwNS4zNTcgMTA0IDEwNy4wM1YyMzIuNzY2QzEwNCAyMzUuNzc4IDEwNy45MTcgMjM2Ljk0NSAxMDkuNTY2IDIzNC40MjVMMTkxLjg0IDEwOC42OUMxOTMuMTU5IDEwNi42NzQgMTkxLjcxMyAxMDQgMTg5LjMwNSAxMDRaIiBmaWxsPSJ3aGl0ZSIvPgo8cGF0aCBkPSJNMjAyLjU5MSAyMDQuNjY4TDEwOS4xMjcgMjk4LjgzNUMxMDcuMjI5IDMwMC43NDcgMTA4LjU4MyAzMDQgMTExLjI3OCAzMDRIMjk2LjhDMjk5LjQ4MyAzMDQgMzAwLjg0MiAzMDAuNzcgMjk4Ljk2NyAyOTguODUyTDIwNi45MDggMjA0LjY4NUMyMDUuNzI2IDIwMy40NzUgMjAzLjc4MiAyMDMuNDY4IDIwMi41OTEgMjA0LjY2OFoiIGZpbGw9IndoaXRlIi8+CjwvZz4KPGRlZnM+CjxjbGlwUGF0aCBpZD0iY2xpcDBfMzQxXzQxNTciPgo8cmVjdCB3aWR0aD0iMjAwIiBoZWlnaHQ9IjIwMCIgZmlsbD0id2hpdGUiIHRyYW5zZm9ybT0idHJhbnNsYXRlKDEwNCAxMDQpIi8+CjwvY2xpcFBhdGg+CjwvZGVmcz4KPC9zdmc+Cg==&logoColor=white" alt="Try it on Apify" style="border-radius: 12px; height: 60px;" />
  </a>
</p>


- Company registration number
- Address
- Status (active, dissolved)
- Incorporation date
- URL to the company's page on Companies House
- And other data

## Why scrape Companies House?

In the UK, over 4.5 million limited companies are registered at Companies House, providing an invaluable source of information for **market research, competitive analysis, lead generation, decision-making, and risk mitigation**.

Our Companies House UK Scraper allows you to take advantage of this data and **extract company information quickly and easily** without having to download CSV files manually using the search function on the Companies House webpage.

## How to scrape Companies House

Companies House UK Scraper was designed to be easy to use even if you've never extracted data from the web before, so here are the few simple steps to get data from Companies House:

1. [Create](https://console.apify.com/sign-up) a free Apify account using your email.
2. Open [Companies House UK Scraper](https://apify.com/apify/companies-house-uk-scraper).
3. Add one or more search terms to the search terms input to get data from Companies House (for example, a company name, address, or company number).
4. Click "Start" and wait for the datasets to be extracted.
5. Download your data from the Dataset tab in .JSON, .XML, .CSV, .HTML, .Excel, or .RSS.

## Input examples

To get the data from Companies House, you need to prepare some input for the company database search. You can either use _startURLs_ or _query_ and _limit_ parameters to specify the search.

If you use _startURLs_, you need to provide a list of URLs where the scraper will start scraping. This can be either a single company or a search page.

```json
{
  "startURLs": [
    "https://find-and-update.company-information.service.gov.uk/company/15810250/",
    "https://find-and-update.company-information.service.gov.uk/search/?query=Granta&limit=5"
  ],
  "limit": 5
}
```

If you use _query_ and _limit_, you need to provide a search query and the maximum number of companies to scrape.

```json
{
  "query": ["Granta"],
  "limit": 5
}
```

## Output example

The results will be wrapped up into a dataset which you can find in the _Storage_ tab. Here's a snippet from the data you'd get if you enter "Granta" as the search term and click "Start". Note that the output is structured according to the web page and accessible via **Dataset Item view**. You can choose the format in which to download your data from Companies House: .JSON, .CSV, .Excel and more.

```json
{
  "url": "https://find-and-update.company-information.service.gov.uk/company/15810250/",
  "companyName": "ADDI TRADE LTD",
  "companyNumber": "15810250",
  "address": "5 Pear Grove, Liverpool, Merseyside, United Kingdom, L6 9HR",
  "companyStatus": "Active",
  "companyType": "Private limited Company",
  "companyCreationDate": "30 June 2024",
  "natureOfBusiness": [
    "62020 - Information technology consultancy activities",
    "73110 - Advertising agencies"
  ]
}
```

## Integrations and Companies House UK Scraper

Last but not least, Companies House UK Scraper can be connected with almost any cloud service or web app thanks to [integrations on the Apify platform](https://apify.com/integrations). You can integrate with Make, Zapier, Slack, Airbyte, GitHub, Google Sheets, Google Drive, [and more](https://docs.apify.com/integrations). Or you can use [webhooks](https://docs.apify.com/integrations/webhooks) to carry out an action whenever an event occurs, e.g. get a notification whenever Companies House UK Scraper successfully finishes a run.

## Using Companies House UK Scraper with the Apify API

The Apify API gives you programmatic access to the Apify platform. The API is organized around RESTful HTTP endpoints that enable you to manage, schedule, and run Apify actors, access datasets, monitor performance, fetch results, create and update versions, and more. To access the API using Node.js, use the apify-client NPM package. To access the API using Python, use the apify-client PyPI package.

Check out the [Apify API reference](https://docs.apify.com/api/v2) docs for full details or click on the [API tab](https://apify.com/apify/companies-house-uk-scraper/api) for code examples.

> Note on scraping data from Companies House
>
> Companies House UK Scraper is a web scraper that extracts data from the Companies House website. It is not an official source of data and should not be used for any official purposes. The data is provided for informational purposes only and may not be accurate or up-to-date. You are responsible for ensuring that your use of the data complies with all applicable laws and regulations.

## Need to scrape other business websites

- 👉 Scrape Redfin with [Redfin Scraper](https://apify.com/lexis-solutions/redfin-scraper)
- 👉 Scrape Hemnet with [Hemnet.se Scraper](https://apify.com/lexis-solutions/hemnet-se-scraper)
  

---

👀 p.s.

Got feedback or need an extension?

Lexis Solutions is a [certified Apify Partner](https://apify.com/partners/find). We can help you with custom solutions or data extraction projects.

Contact us on our [website](https://www.lexis.solutions/?ref=apify-profile), [Email](mailto:scraping@lexis.solutions), or [LinkedIn](https://www.linkedin.com/company/lexis-solutions).
