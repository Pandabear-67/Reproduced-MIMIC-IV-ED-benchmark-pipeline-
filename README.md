# Reproduced-MIMIC-IV-ED-benchmark-pipeline

This repo contains files that reproduce the original pipeline mentioned in the Mimic Benchmark paper (https://www.nature.com/articles/s41597-022-01782-9)

- 00_data_pipeline: builds the master dataset and the train/test split. Cohort counts match the paper's Table 2.
- 01–03: one notebook per task (hospitalization, critical outcome, 72-hour ED revisit). Each one trains the baselines and shows my results next to the paper's, with 95% bootstrap confidence intervals.
