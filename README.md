# CartMate

An n8n price-comparison workflow that extracts a product name from a submitted URL, fetches live shopping results via SerpApi, filters for exact variants using Google Gemini, and renders an HTML comparison card.

## Pipeline
`On form submission` -> `Extract Product Name` -> `Search Prices (SerpApi)` -> `Find Lowest Price` -> `Display on Web` (with `Google Gemini Chat Model`)

## Setup
1. Import the exported `.json` workflow into n8n (`...` -> **Import from File**).
2. Re-attach your **Google Gemini API key** on **Google Gemini Chat Model** (credentials are not exported in JSON).
3. Verify your **SerpApi** key on **Search Prices (SerpApi)** (`https://serpapi.com/search.json`).
4. Publish the workflow and open the **Production URL**.