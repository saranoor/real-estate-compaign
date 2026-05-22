\# Business Lead Generation with Apify Web Scraping and Google Sheets Storage



An automated n8n workflow that orchestrates real estate lead extraction, multi-layer email verification, structured data logging, and automatic cold outreach enrollment.



\##  Overview



This workflow acts as an automated pipeline for turning raw real estate market data into actionable sales leads. It extracts target property listings, validates the contact email addresses of listing agents, fragments the leads by health profile, and updates both database sheets and CRM systems.



\##  Workflow Architecture



\### 1. Extraction \& Ingestion

\* \*\*Manual Trigger:\*\* Initiates the workflow loop.

\* \*\*Start Results (Apify):\*\* Fires a `POST` request to run the `jp\_ishac\~us-real-estate-listings-scraper` actor focusing on Austin, TX (3 bed, 1500+ sqft, price range $500k–$8M).

\* \*\*Wait for all results:\*\* Pauses execution flow for 1 minute, giving the scraper time to finish compiling records.

\* \*\*Get Results (Apify):\*\* Performs a `GET` request parsing the unique `defaultDatasetId` provided by the initiation step.



\### 2. Data Filtering \& Email Validation

\* \*\*emails exists (IF Node):\*\* Verifies if `agentEmail` is present. If missing, it routes to `log\_error` to write an error row to Google Sheets and forces a workflow halt via a `Stop and Error` node.

\* \*\*Validate Email Address (Disify HTTP):\*\* Pushes valid string formats against the Disify API to evaluate real-time syntax, mx-records, and disposable email tags.

\* \*\*If Node (Email Validation Assessment):\*\* Assesses the Disify payloads (`dns == true`, `format == true`, `disposable == false`).



\### 3. Execution \& Sinks

\* \*\*Branch True (Verified Safe):\*\* Appends details to the `rejected\_listings` sheet on the tracking Google Spreadsheet.

\* \*\*Branch False (Unverified/Riskier):\*\* 

&#x20; 1. Appends the data rows to `Sheet1` of the tracking Spreadsheet.

&#x20; 2. Pushes the profile (`agentEmail`, `agent`) to \*\*Instantly.ai\*\* via the `Add to campaign` HTTP node.

&#x20; 3. Automatically sends an activation request to fire the corresponding cold email drip.



\---



\##  Configuration \& Credentials Setup



To deploy this workflow smoothly, make sure the following credentials are authorized inside your n8n instance:



| Credential Type | Variable Name in Node | Target Destination |

| :--- | :--- | :--- |

| \*\*Apify API\*\* | `apifyApi` | Triggering and reading dataset outputs |

| \*\*Google Sheets OAuth2\*\* | `googleSheetsOAuth2Api` | Appending listings and structural logs |

| \*\*HTTP Bearer Auth\*\* | `httpBearerAuth` | Instantly.ai Lead Insertion API |

| \*\*HTTP Header Auth\*\* | `httpHeaderAuth` | Instantly.ai Campaign Activation API |



\### Environment Adjustments

To change your scraping filter target, open the \*\*Start Results (Apify)\*\* node and adjust the raw JSON body payloads:

```json

{

&#x20;   "location": "Austin, TX",

&#x20;   "listingType": "for\_sale",

&#x20;   "priceMin": 500000,

&#x20;   "priceMax": 8000000,

&#x20;   "bedsMin": 3,

&#x20;   "sqftMin": 1500,

&#x20;   "limit": 3

}

