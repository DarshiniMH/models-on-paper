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
3. **Do papers from one field get used for a different task ?** Whether papers from one field used for a different task (computer vision to language model or vice versa) and also if a single model/paper cites from two different categories?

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
├──
├──
└── 05_model_use_across_fields.ipynb     # analyses joined data to answer Question 3 from problem statement
```
**Run order:** run `01_hubstat_rdd.ipynb` and `01_arxiv_rdd.ipynb` (either order), then run `02_join_rdds.ipynb`. Data analysis notebooks (03, 04, 05) can run in any order after running the previous three notebooks.
