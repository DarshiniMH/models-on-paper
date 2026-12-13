# Models on Paper

How research papers on arXiv turn into open models on Hugging Face.

## Team
- Aeri Lee
- Rini Khaneja
- Darshini Mysore Harishwara

## Problem statements
With rise in number and usage of large language model and other aritifical intelligent models, we wanted to look at how it is used and studied in different papers. Additionally we also wanted to look at whether it is used in different fields than they firstly intend to be use. To do so, we decide to analyse model archive logs on Hugging Face and papers on arXiv related to artificial intelligence. To investigate this, we asked these three following questions:

1. **Which research fields drive model downloads and is it concentrated in few popular fields?** how many models are built/downloaded for each arXiv category and see which specific category/field(s) is popular?
2. **How fast does research become a model?** For each paper, the time from its first arXiv version to the first Hugging Face model that cites it, is that gap shrinking from 2022 to 2026?
3. **Do models from one field get used in papers from other fields?** We check two things: (1) whether a model is used in papers from a field different from its own (e.g., a computer vision model in a paper from natural language processing), and (2) whether a single model is used in papers from two or more different fields.

## Data Sources with URL, Description, Schema
### Data source A
- **Title**: Hugging Face Hub Stats (Models table subset)
- **Source URL**: https://huggingface.co/datasets/cfahlgren1/hub-stats
- **Description** : This dataset contains information on 3,219,036 models on the Hugging Face Hub. The pre-processed data keeps only models that cite atleast one arxiv paper, with **the arxiv id** of the paper(s) that each model cites (used for joining two datasets), model and the account name, how many download it has, when it was created, and what task the model does. Raw data is stored in `gs://modelsonpaper/hub_stats/` and the pre-processed output in `gs://modelsonpaper/processed/hub_stats/`.
- **Original Schema** : id, author, cardData, inferenceProviderMapping, lastModified, likes, trendingScore, config, downloads, downloadsAllTime, tags, pipeline_tag, library_name, siblings, createdAt, safetensors, transformersInfo, baseModels, gguf
- **Schema after pre-processing** : id(e.g. 'hugging face account used to upload/model name'), downloads, tag(processed to only contain arxiv id), pipeline_tag, createdAt


### Data source B
- **Title**: arXiv Metadata Snapshot
- **Source URL**: https://huggingface.co/datasets/librarian-bots/arxiv-metadata-snapshot
- **Description**: This dataset has metadata for 3,224,635 arXiv papers. The pre-processed data contains **the arxiv id** (used for joining the two datasets), the paper title, its research categories, and the date and year the paper was first published. Raw data is stored in `gs://modelsonpaper/arxiv/` and the pre-processed output in `gs://modelsonpaper/processed/arxiv/`.
- **Original Schema** : id, submitter, authors, title, comments, journal-ref, doi, report-no, categories, license, abstract, versions, update_date, authors_parsed
- **Schema after pre-processing** : id(arXiv id, e.g. '0905.0034'), title, primary_category(e.g. 'math.RT'), categories, first_version_date, year


## Repo structure
```
models-on-paper/
├── README.md
├── requirements.txt
├── .gitignore
├── 01_hubstat_rdd.ipynb   # loads Hugging Face models from GCS, extracts arXiv IDs, saves to processed/hub_stats
├── 01_arxiv_rdd.ipynb     # loads arXiv metadata from GCS, cleans categories and dates, saves to processed/arxiv
├── 02_join_rdds.ipynb     # joins the two datasets on arXiv ID, saves to processed/joined_data
├── 03_eda_downloads_by_category.ipynb   # Q1: downloads and models per arXiv category, how concentrated downloads are
├── 04_eda_paper_to_model_time.ipynb     # Q2: days from first arXiv version to first HF model, and the trend 2022–2026
└── 05_model_use_across_fields.ipynb     # analyses joined data to answer Question 3 from problem statement
```


## Results

### Q1: Which research fields drive model downloads and is it concentrated in few popular fields?
**Notebook:** `03_eda_downloads_by_category.ipynb`

- One paper, `1910.09700` ("Quantifying the Carbon Emissions of Machine Learning", cs.CY), is cited by 398,378 models because it is linked in the Environmental Impact section of Hugging Face's default model card template. These are template citations, not real use, so this paper is removed before counting.
- After removing it, downloads are highly concentrated: Computation and Language (cs.CL) alone has 56.5% of downloads, the top 3 categories have 80.5%, and the top 5 have 92.6%.
- The number of models is not a good indicator of use. Artificial Intelligence (cs.AI) has the most models (104,786) but only 2.1% of downloads, partly because 98,579 of them cite one paper (`2504.07091`) and appear to be automated uploads with 59 downloads in total. Robotics (cs.RO) has about 14.8k models but under 0.1% of downloads.

### Q2: How fast does research become a model?
**Notebook:** `04_eda_paper_to_model_time.ipynb`
- For each paper from 2022–2026, we measured the days from its first arXiv version to the first Hugging Face model that cites it. Rows with Hugging Face's placeholder date (2022-03-02) and models dated before their paper were removed, leaving 13,232 papers.
- The delay varies widely: 22.2% of papers get a model within a week, while 22.5% wait more than a year.
- The gap is shrinking: the median delay fell from 561 days (2022 papers) to 87 days (2025 papers). Using the same 180-day window for every year, the share of papers with a model within 30 days rose from 36.8% (2022) to 56.6% (2025).

### Q3: Do models from one field get used in papers from other fields?
**Notebook:** `05_model_use_across_fields.ipynb`
- Most models (over 120k) are referenced in papers from only one field group. The most common cross-field combination was Computer Vision and Natural Language Processing.
- Most models are referenced in papers from their own field group. A little less than one third are referenced in papers from a different field group, such as Natural Language Processing models in Computer Vision papers.



## How to run
1. **Databricks:** a Databricks workspace on Google Cloud with a classic (not serverless) cluster, because the notebooks use the RDD API. We used Databricks Runtime 18 LTS (Spark 4.1.0).
2. **Libraries:** install the packages listed in `requirements.txt` on the cluster (Compute > Libraries).
3. **Data in GCS:** create a GCS bucket and upload the two datasets (see Data Sources) to `<your-bucket>/hub_stats/` and `<your-bucket>/arxiv/`. In the notebooks, replace `gs://modelsonpaper/` with your bucket.
4. **Credentials:** create a GCP service account with access to the bucket and download its JSON key. In Databricks, create a secret scope named `gcp_scope` and store `client_email`, `project_id`, `private_key` and `private_key_id` from the key.
5. **Code:** clone this repo into Databricks as a Git folder and attach the notebooks to your cluster.
6. **Run order:** run `01_hubstat_rdd.ipynb` and `01_arxiv_rdd.ipynb` (either order), then `02_join_rdds.ipynb`. The analysis notebooks (03, 04, 05) can then run in any order.

**Our setup:** models_on_paper Cluster 3 (Runtime 18 LTS, single node n2-standard-4, `spark.default.parallelism 8`), bucket `gs://modelsonpaper/`. The workspace does not allow committing notebook outputs, so outputs are visible only in our Databricks Git folders (links in the report).
