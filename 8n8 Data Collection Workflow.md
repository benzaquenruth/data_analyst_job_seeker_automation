## Pipeline Data Collection Workflow
Here we also collect the data, but also do the ratings and the cover letters. Everything is automatize :)

tools: 8n8

<img width="1248" height="484" alt="n8n" src="https://github.com/user-attachments/assets/cb1f824b-6434-40b5-a932-864fb0ffce09" />

## Workflow

### 1. Schedule Trigger

Every morning at the same scheduled hour, the workflow is automatically triggered and starts the data collection process.

### 2. Data Collection – Apify Actors

The workflow uses the **Apify platform** to collect job postings from the target platforms.

It activates Apify Actors, which are essentially web scrapers designed to collect job listings.

The scrapers gather all job postings published within the **last 24 hours** from the selected platforms.

### 3. Retrieve Dataset

Once the scraping process is complete, the workflow retrieves the collected job postings from the Apify datasets.

This provides the raw data for the next processing stages.

### 4. Remove Duplicates

Before processing the job postings, the workflow removes duplicates.

Since the same job can sometimes appear multiple times on the same day, this step ensures that each unique job posting is processed only once.

This prevents duplicate entries and keeps the dataset clean and accurate.

### 5. Text Classifier – Relevance Filtering

The next step is a **Text Classifier powered by OpenAI**.

Its purpose is to filter out irrelevant job postings before sending them for further analysis.

It classifies the collected posts and identifies which ones are actually related to **Data Analyst positions**.

- **KEEP:** Job postings relevant to Data Analyst roles continue through the workflow.
- **REJECT:** Posts that are not related to Data Analyst positions are discarded.

This ensures that the AI processing stages focus only on relevant job opportunities.

### 6. AI Processing – Two Specialized OpenAI Agents

This is one of the most important stages of the pipeline.

Instead of using a single AI agent for everything, the workflow uses **two separate OpenAI agents**, each with a different responsibility.

This separation allows more precise extraction, especially when it comes to identifying skills.

**Agent 1 – General Job Information Extraction**

The first OpenAI agent processes the job description and extracts the general information into structured fields.

It organizes the information and generates important attributes, including:

- Job title and company information
- Location and other relevant job details
- Experience requirements
- Job description attributes
- **Rating:** How relevant the position is to my job search.
- **Fit for the Job:** How well my professional profile matches the job requirements.

**Agent 2 – Skills Extraction**

The second OpenAI agent is dedicated exclusively to extracting skills from job descriptions.

Skills extraction requires stricter rules and more detailed instructions to ensure consistency and accuracy.

For this reason, it uses a separate, longer prompt with specific extraction guidelines.

Its responsibility is to identify and structure the required skills for each position, following the predefined rules.

Separating this task from the general extraction process helps maintain consistent skill categorization and prevents the general prompt from becoming unnecessarily complex.

### 7. Merge – Combine AI Results

After both agents finish processing their respective tasks, the workflow uses a **Merge node** to combine their outputs.

This brings together the general job information and the structured skills extracted by the second agent into one unified record for each job posting.

### 8. Google Sheets – Store the Results

Finally, all processed information is sent to **Google Sheets**.

The workflow uses the Append or Update Row operation to store the results.

Each row represents one unique job posting and includes its structured attributes, extracted skills, relevance rating, and Fit for the Job score.

The result is an automatically updated and structured dataset of relevant Data Analyst job opportunities, ready for further analysis, filtering, and visualization.


