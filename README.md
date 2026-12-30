# CartMate

An n8n price-comparison workflow that extracts a product name from a submitted URL, fetches live shopping results via SerpApi, filters for exact variants using Google Gemini, and renders an HTML comparison card.

## Pipeline
`On form submission` -> `Extract Product Name` -> `Search Prices (SerpApi)` -> `Find Lowest Price` -> `Display on Web` (with `Google Gemini Chat Model`)

## Setup
1. Import the exported `.json` workflow into n8n (`...` -> **Import from File**).
2. Re-attach your **Google Gemini API key** on **Google Gemini Chat Model** (credentials are not exported in JSON).
3. Verify your **SerpApi** key on **Search Prices (SerpApi)** (`https://serpapi.com/search.json`).
4. Publish the workflow and open the **Production URL**.

## Run Locally

You can run **CartMate** locally using either **Docker Compose** (recommended—mirrors cloud deployment) or **Node.js (`npx n8n`)** (lightweight, no Docker required).

### Option 1: Run with Docker Compose (Recommended)

**Prerequisites:** [Docker Desktop](https://www.docker.com/products/docker-desktop/) installed and running (green **Engine running** status).

1. Open a terminal inside the project folder and start the container:
   ```bash
   docker compose up -d
   ```
2. Verify the container is running:
   ```bash
   docker compose ps
   ```
3. Open **http://localhost:5678** in your browser (or expand the `cartmate` container group in Docker Desktop and click the **`5678:5678`** port link on the child row).
   > **Note:** If Chrome opens `http://0.0.0.0:5678`, replace `0.0.0.0` with `localhost`.

**To stop:**
```bash
docker compose down
```
*(Or click **Stop** on the container in Docker Desktop.)*

---

### Option 2: Run with Node.js (`npx n8n`)

**Prerequisites:** [Node.js (LTS)](https://nodejs.org/) installed (`node -v` to verify).

1. Open a terminal and start n8n:
   ```bash
   npx n8n
   ```
2. Open **http://localhost:5678** in your browser.

**To stop:**
Press **`Ctrl + C`** in the terminal.

---

### First-Time Setup (Same for Both Options)

1. Create your local owner account at **http://localhost:5678** (stored locally only).
2. Click **Create workflow** → **`...`** (top-right) → **Import from File** → select the exported workflow `.json` file from this repository.
3. Reconnect your API credentials:
   - **Google Gemini Chat Model:** Create/attach a credential using your **Google Gemini API key**.
   - **Search Prices (SerpApi):** Replace `YOUR_SERPAPI_KEY` in the `api_key` field with your **SerpApi key**.
4. Click **Publish**, open the **Production URL** on **On form submission**, and submit a product link to test.

> **Persistence:** Your workflow and API keys are saved automatically (in the `n8n_data` Docker volume for Option 1, or `~/.n8n` for Option 2), so you only need to import and configure keys once.
