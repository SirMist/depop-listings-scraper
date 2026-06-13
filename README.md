[Depop Listings Scraper](https://apify.com/piotrv1001/depop-listings-scraper?fpr=data)

## 🚀 Depop Listings Scraper

Easily extract product listings from Depop. The **Depop Listings Scraper** allows you to gather structured product data from category and search pages for resale market analysis, price tracking, and inventory research.

## ✨ Features

- 🏷️ **Comprehensive Listing Data**: Retrieve product URLs, prices, original prices, sizes, brands, and images.
- 🔍 **Category & Search Support**: Scrape by Depop category URLs or search queries.
- 📜 **Automatic Pagination**: Automatically loads and extracts all available listings.
- ⚡ **Fast & Reliable**: Optimized for consistent results at scale.

## 🛠️ How It Works

1. **Enter Category URLs or Search Queries** – Provide Depop category page URLs and/or search terms.
2. **Set a Limit** – Optionally configure the maximum number of items to scrape.
3. **Run the Scraper** – Start the process and receive structured product data.

## 📥 Input

| Field | Type | Description |
| --- | --- | --- |
| `categoryUrls` | Array of URLs | Depop category page URLs to scrape (e.g. `https://www.depop.com/category/mens/tops/tshirts/`) |
| `searchQueries` | Array of strings | Search terms to scrape listings for (e.g. `vintage tshirt`) |
| `maxItems` | Integer | Maximum number of listings to scrape across all URLs. Set to `0` for unlimited. Default: `100` |
| `proxyConfiguration` | Object | Proxy settings for the scraper. |

At least one `categoryUrls` or `searchQueries` value must be provided.

## 📊 Sample Output Data

The scraper provides structured JSON output with key product details. Example:

```
[
    {
        "url": "https://www.depop.com/products/956thriftfindz-blue-polo-assn-polo-shirt/",
        "slug": "956thriftfindz-blue-polo-assn-polo-shirt",
        "price": 12.3,
        "originalPrice": null,
        "currency": "USD",
        "size": "M",
        "brand": "U.S. Polo Assn.",
        "images": [
            "https://media-photos.depop.com/b1/45041112/2964841841_7ee708d18f7c4d8984d34267f1c9ad96/P10.jpg",
            "https://media-photos.depop.com/b1/45041112/2964841833_91e722aee9514045955322e91c3ce3a0/P10.jpg"
        ],
        "category": "mens/tops/tshirts"
    },
    {
        "url": "https://www.depop.com/products/jviz_fire-the-hundreds-striped-tee-skatertee/",
        "slug": "jviz_fire-the-hundreds-striped-tee-skatertee",
        "price": 8,
        "originalPrice": null,
        "currency": "USD",
        "size": "L",
        "brand": "The Hundreds",
        "images": [
            "https://media-photos.depop.com/b1/470803341/2949285178_59a79a2fae704c0790d849e539d02cda/P10.jpg"
        ],
        "category": "mens/tops/tshirts"
    }
]
```

Optimize your resale strategy with **Depop Listings Scraper** today! 🚀