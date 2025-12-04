# HORNE Scraper
>This scraper pulls structured product data from the HORNE online store (shophorne.com), giving you clean, ready-to-use information for pricing analysis, product tracking, and e-commerce research. Whether you're building dashboards, monitoring competitors, or integrating product data into internal tools, it delivers consistent, detailed results.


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
  If you are looking for <strong>HORNE Scraper</strong> you've just found your team — Let's Chat. 👆👆
</p>

## Introduction
The HORNE Scraper is built to extract product information and pricing from the home and interior decor retailer shophorne.com. It collects structured data that works seamlessly for analysis, automation, or enrichment workflows.  
It’s built for e-commerce analysts, retail researchers, and developers who need reliable product insights from a Shopify-powered store.

### Why This Scraper Matters
- Retrieves product details and pricing with high consistency  
- Helps map market trends in home and interior decor  
- Supports competitive research and price tracking  
- Provides structured, export-ready datasets in multiple formats

---
## Features
| Feature | Description |
|---------|-------------|
| Product Data Extraction | Gathers titles, descriptions, pricing, variants, availability, and more. |
| Shopify-Powered Consistency | Uses predictable structures from Shopify storefronts for stable parsing. |
| Structured Output | Delivers JSON, CSV, Excel, HTML, or XML exports. |
| Automatic Crawling | Follows product pages and collections for full-site coverage. |
| Market Insights Ready | Outputs data ideal for trend analysis and monitoring. |
| Flexible Usage | Suitable for one-off runs or recurring scraping workflows. |

---
## What Data This Scraper Extracts
| Field Name | Field Description |
|------------|-------------------|
| productId | Unique product identifier on HORNE/Shopify. |
| title | Product name as listed on the store. |
| description | HTML or plain text description. |
| price | Product price, including sale price if available. |
| compareAtPrice | Original price when a discount is active. |
| images | Array of image URLs. |
| variants | List of product variants including size, color, SKU, etc. |
| stockStatus | Availability of the product or variant. |
| url | Final product page URL. |
| categories | Full product category path. |

---
## Example Output
    
    [
      {
        "productId": "123456789",
        "title": "Modern Brass Table Lamp",
        "description": "<p>A handcrafted lamp with a warm brass finish...</p>",
        "price": "299.00",
        "compareAtPrice": "349.00",
        "images": [
          "https://cdn.shophorne.com/image1.jpg",
          "https://cdn.shophorne.com/image2.jpg"
        ],
        "variants": [
          {
            "variantId": "123-01",
            "option": "Large",
            "sku": "LAMP-BRASS-L",
            "price": "299.00",
            "stockStatus": "In Stock"
          }
        ],
        "categories": "Lighting > Table Lamps",
        "url": "https://www.shophorne.com/products/modern-brass-table-lamp"
      }
    ]

---
## Directory Structure Tree
    
    horne-scraper/
    ├── src/
    │   ├── main.js
    │   ├── crawler/
    │   │   ├── shopify_parser.js
    │   │   ├── pagination.js
    │   │   └── product_extractor.js
    │   ├── utils/
    │   │   ├── logger.js
    │   │   ├── formatting.js
    │   │   └── request_limiter.js
    │   └── config/
    │       └── input_schema.json
    ├── data/
    │   ├── sample_input.json
    │   └── sample_output.json
    ├── package.json
    ├── Dockerfile
    └── README.md

---
## Use Cases
- **E-commerce analysts** use it to track pricing changes and catalog updates over time.  
- **Market researchers** analyze home decor trends across product categories.  
- **Dropshippers** evaluate products, pricing, and availability for competitive niches.  
- **Retail intelligence platforms** integrate scraped data into dashboards or alerts.  
- **Developers** feed structured product data into apps, catalogs, or automation systems.

---
## FAQs

**Does this scraper support the entire HORNE catalog?**  
Yes, it can crawl individual URLs or complete product listings from category and collection pages.

**Is the output structured and normalized?**  
The scraper produces consistent JSON objects, ideal for analysis or exporting to CSV, Excel, or databases.

**Can it handle large product inventories?**  
Yes—Shopify’s predictable structure makes large-scale crawling stable and efficient.

**Does it scrape stock information?**  
Where available, the scraper captures variant-level stock status.

---
### Performance Benchmarks and Results

**Primary Metric:**  
Processes dozens of products per minute with lightweight Shopify parsing.

**Reliability Metric:**  
Stable extraction across updates thanks to predictable storefront structure.

**Efficiency Metric:**  
Low resource usage due to reduced browser interactions and efficient HTML parsing.

**Quality Metric:**  
High completeness of product data including variants, pricing, images, and categories.


---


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
