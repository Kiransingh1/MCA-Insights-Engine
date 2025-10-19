## MCA Insights Engine
#### Overview

I developed the MCA Insights Engine to track, enrich, and analyze changes in company-level data published by the Ministry of Corporate Affairs (MCA). I consolidate state-wise MCA datasets, detect daily changes (new incorporations, deregistrations, and field updates), and enrich selected records using ZaubaCorp with Selenium and BeautifulSoup.

I visualize the enriched data using Tableau dashboards and implemented a rule-based chatbot using NLTK, storing conversation logic and responses in JSON and text files. All data processing and enrichment are done in Jupyter Notebook for reproducibility and experimentation.

Tracking changes in MCA data is important for compliance, credit assessment, and risk monitoring. The raw MCA datasets are large, frequently updated, and lack contextual information, so my system automates monitoring and enrichment for easier analysis.
#### Setup Instructions

I used Python 3.10+ in Jupyter Notebook with the following packages:

pip install pandas numpy selenium beautifulsoup4 nltk


I also used Chrome WebDriver for web scraping from ZaubaCorp. Download it from https://chromedriver.chromium.org/

#### MCA-Insights-Engine/
│
├─ data/
│   ├─ master_dataset.csv
│   ├─ Day_2_Snapshot.csv
│   └─ change_log.csv
│
├─ enrichment/
│   └─ enriched_data.csv
│
├─ chatbot/
│   ├─ daily_summary_2025-10-19.json
│   └─ MCA_Chatbot_summary_20251019_1430.txt
│
├─ notebooks/
│   └─ Aadiswan_Project.ipynb
│
└─ README.md
#### Architecture

I structured the project in four main components:

Data Integration & Change Detection – I merge and clean state-wise MCA files (Maharashtra, Gujarat, Delhi, Tamil Nadu, Karnataka) in Jupyter Notebook, standardize columns, handle nulls, and remove duplicates. I compare consecutive snapshots to detect new incorporations, deregistrations, and field-level changes, logging them in CSV/JSON format.

Data Enrichment – I enrich selected changed companies using Selenium and BeautifulSoup to scrape ZaubaCorp for directors, company type, and sector/industry classification.

Chatbot Interface – I implemented a rule-based chatbot using NLTK, with intents and responses stored in JSON/text files, enabling conversational querying of company data.

Dashboard Visualization – I use Tableau to create interactive dashboards for exploring enriched company-level data and change history.


#### Workflow

I start by loading the old and new state-wise CSVs in Jupyter Notebook. I clean and normalize column names, remove duplicates, and merge state data into a canonical master dataset. I detect changes by comparing consecutive snapshots, including new incorporations, deregistrations, and field updates, and update the master dataset accordingly.

I enrich selected companies using Selenium + BeautifulSoup for additional information and export the final enriched dataset as final_enriched_master.csv. Users can interact with the dataset via a rule-based chatbot built with NLTK or explore insights using Tableau dashboards.

#### Dashboard in Tableau

I use Tableau Desktop/Public to create dashboards from final_enriched_master.csv. The dashboards allow:

Visualization of new incorporations, deregistrations, and updates over time

Analysis of company status by state or industry

Exploration of directors and enriched company attributes

Interactive filtering and parameterized queries

This provides stakeholders with a visual, easy-to-use interface for monitoring company lifecycle events.

#### Chatbot Implementation

I implemented a rule-based chatbot using NLTK. User queries are matched to intents, and responses are stored in JSON and text files.

Example JSON format for chatbot logic:

{
  "intents": [
    {
      "tag": "new_incorporations",
      "patterns": ["Show new incorporations in Maharashtra", "New companies in Delhi"],
      "responses": ["There are 124 new incorporations in Maharashtra today."]
    },
    {
      "tag": "deregistered",
      "patterns": ["Companies struck off last month", "Removed companies in Gujarat"],
      "responses": ["There are 5 deregistered companies in Gujarat."]
    }
  ]
}


I process user input with NLTK to match patterns and return relevant responses or filtered company data.
