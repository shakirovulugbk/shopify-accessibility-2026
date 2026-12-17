# Accessibility problems on 405 Shopify stores, December 2026

Share of 405 randomly sampled Shopify stores with each type of automatically detected WCAG 2.2 A or AA failure, on the home page and one product page.

| Finding | Share of stores |
| --- | --- |
| At least one failure | 98% |
| Text with too little contrast | 83% |
| Links without a name | 57% |
| Images without a description | 42% |
| Targets too small or too close | 38% |
| Buttons without a name | 22% |
| Zoom switched off on phones | 14% |

Full write-up with the method and its limits: https://easykerb.com/research/shopify-accessibility-2026/

## File

`shopify-accessibility-2026.csv`

| Column | Meaning |
| --- | --- |
| `axe_rule` | axe-core rule id |
| `stores_with_problem` | stores where the rule failed on the home page, the product page or both |
| `share_of_stores_percent` | the same as a share of 405 stores |
| `share_home_page_percent` | share of stores that failed on the home page |
| `share_product_page_percent` | share of stores that failed on the product page |

## Method

1. 26,000 domains drawn at random from the [Tranco list](https://tranco-list.eu/) of one million popular domains (December 15, 2026).
2. 435 of them answered as Shopify stores with products.
3. On December 16 and 17, 2026 the home page and the first product of each store were opened in Chromium (1366 by 900) and tested with axe-core 4.14.1, WCAG 2.2 A and AA rules. Both pages opened on 405 stores.
4. Only failures are counted. One experimental rule (`label-content-name-mismatch`) is left out.

## Limits

Automatic tests find only part of the barriers. Menus, carts and checkout were not opened, and only the desktop size was tested. Store names are not published. A failure is a technical finding, not a statement about the law.

## License

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Please credit Easykerb with a link to the write-up.

Made by [Easykerb](https://easykerb.com/), a website accessibility checker.
