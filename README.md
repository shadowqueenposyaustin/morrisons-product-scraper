# Morrisons Product Scraper
> A production-ready tool for extracting structured product data from the Morrisons online grocery store.
> It helps teams collect accurate pricing, product details, and category insights at scale for analysis and monitoring.


<p align="center">
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/scraper.png" alt="Bitbash Banner" width="100%"></a>
</p>
<p align="center">
  <a href="https://t.me/Bitbash333" target="_blank">
    <img src="https://img.shields.io/badge/Chat%20on-Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram">
  </a>&nbsp;
  <a href="https://wa.me/923249868488?text=Hi%20BitBash%2C%20I'm%20interested%20in%20automation." target="_blank">
    <img src="https://img.shields.io/badge/Chat-WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp">
  </a>&nbsp;
  <a href="mailto:sale@bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Email-sale@bitbash.dev-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail">
  </a>&nbsp;
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Visit-Website-007BFF?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Website">
  </a>
</p>




<p align="center" style="font-weight:600; margin-top:8px; margin-bottom:8px;">
  Created by Bitbash, built to showcase our approach to Scraping and Automation!<br>
  If you are looking for <strong>morrisons-product-scraper</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This project extracts detailed product information from the Morrisons grocery website, covering both category listings and individual product pages.
It solves the challenge of manually collecting large volumes of supermarket data by automating discovery, pagination, and data normalization.
It is built for analysts, e-commerce teams, and developers who need reliable UK grocery product datasets.

### Grocery Product Intelligence
- Supports category-level and single-product extraction
- Handles large catalogs with controlled limits
- Produces clean, structured, analytics-ready data
- Designed for stability under high-volume runs

## Features
| Feature | Description |
|----------|-------------|
| Category scraping | Collects products from full category pages with pagination handling |
| Product detail extraction | Retrieves rich product-level metadata and attributes |
| Item limits | Controls maximum products collected per category |
| Error handling | Automatically retries failed requests for stability |
| Scalable processing | Designed to handle small and large product catalogs |

---
## What Data This Scraper Extracts
| Field Name | Field Description |
|-------------|------------------|
| id | Unique product identifier |
| title | Product name as listed on the store |
| price.current | Current selling price |
| price.original | Original or base price |
| price.currency | Currency code |
| brand | Product brand or manufacturer |
| description | Full product description |
| imageUrl | Main product image URL |
| nutritionalInfo | Nutritional values and tables |
| ingredients | Listed ingredients |
| allergens | Declared allergen information |
| storage | Storage and handling instructions |
| category | Top-level product category |
| subcategory | Sub-level product category |

---
## Example Output

    [
          {
                "id": "112560029",
                "title": "Muller Corner Vanilla Yogurt with Chocolate Balls 124g",
                "price": {
                      "current": 0.85,
                      "original": 0.85,
                      "currency": "GBP"
                },
                "brand": "Muller",
                "description": "Vanilla Yogurt with Chocolate Balls",
                "imageUrl": "https://groceries.morrisons.com/productImages/112/112560029_0_640x640.jpg",
                "ingredients": "Milk, sugar, chocolate cereal crisps",
                "allergens": ["Milk"],
                "category": "Dairy & Eggs",
                "subcategory": "Yogurts"
          }
    ]

---
## Directory Structure Tree

    Morrisons Product Scraper/
    ├── src/
    │   ├── main.js
    │   ├── handlers/
    │   │   ├── categoryHandler.js
    │   │   └── productHandler.js
    │   ├── parsers/
    │   │   ├── productParser.js
    │   │   └── nutritionParser.js
    │   ├── utils/
    │   │   ├── logger.js
    │   │   └── retry.js
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── sample-input.json
    │   └── sample-output.json
    ├── package.json
    └── README.md

---
## Use Cases
- **E-commerce analysts** use it to track product pricing, so they can monitor market trends and competition.
- **Retail researchers** use it to collect category data, so they can analyze assortment depth and availability.
- **Data teams** use it to build grocery datasets, so they can power dashboards and reports.
- **Developers** use it to automate product data collection, so they can integrate it into internal tools.

---
## FAQs
**Can this handle large Morrisons categories?**
Yes, it is designed to process large categories efficiently while allowing limits to control total items collected.

**Does it support individual product URLs?**
Yes, single product pages are fully supported with detailed data extraction.

**What happens if the website layout changes?**
The scraper includes robust error handling, but major structural changes may require parser updates.

**Is the output suitable for analytics tools?**
Yes, the data is structured and normalized for direct use in databases or BI systems.

---
### Performance Benchmarks and Results

**Primary Metric:** Processes hundreds of products per minute on standard configurations.

**Reliability Metric:** Achieves high success rates through automatic retries and fault tolerance.

**Efficiency Metric:** Maintains stable memory usage even on large category runs.

**Quality Metric:** Delivers high data completeness with consistent field coverage across products.


<p align="center">
<a href="https://calendar.app.google/74kEaAQ5LWbM8CQNA" target="_blank">
  <img src="https://img.shields.io/badge/Book%20a%20Call%20with%20Us-34A853?style=for-the-badge&logo=googlecalendar&logoColor=white" alt="Book a Call">
</a>
  <a href="https://www.youtube.com/@bitbash-demos/videos" target="_blank">
    <img src="https://img.shields.io/badge/🎥%20Watch%20demos%20-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Watch on YouTube">
  </a>
</p>
<table>
  <tr>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/MLkvGB8ZZIk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review1.gif" alt="Review 1" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash is a top-tier automation partner, innovative, reliable, and dedicated to delivering real results every time."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Nathan Pennington
        <br><span style="color:#888;">Marketer</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/8-tw8Omw9qk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review2.gif" alt="Review 2" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash delivers outstanding quality, speed, and professionalism, truly a team you can rely on."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Eliza
        <br><span style="color:#888;">SEO Affiliate Expert</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/m-dRE1dj5-k?si=5kZNVlKsGUhg5Xtx" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review3.gif" alt="Review 3" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Exceptional results, clear communication, and flawless delivery. <br>Bitbash nailed it."
      </p>
      <p style="margin:1px 0 0; font-weight:600;">Syed
        <br><span style="color:#888;">Digital Strategist</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
  </tr>
</table>
