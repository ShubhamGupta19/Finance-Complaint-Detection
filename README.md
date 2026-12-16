# Financial complaint disputes

![Python](https://img.shields.io/badge/Python-3.8-254D70) ![PySpark](https://img.shields.io/badge/PySpark-3.2.1-C14C10) ![Model](https://img.shields.io/badge/Spark_ML-Random_Forest-62469E) ![Storage](https://img.shields.io/badge/S3-Parquet-07665F)

[Example](#try-the-example) · [Architecture](#how-records-move-through-the-pipeline) · [Setup](#run-from-the-repository-root) · [Trade-offs](#trade-offs)

## Project overview

**Will a consumer dispute the response to a complaint?** This project turns historical complaint records into a binary classifier and uses the saved model to score new batches of Parquet files.

[Training pipeline](finance_complaint/pipeline/training.py) · [Batch scoring](finance_complaint/pipeline/prediction.py) · [Command line](main.py)

## Results and demonstration

### Try the example

Score one valid Parquet batch with a saved model. Check the prediction and archive paths, count the rows, and confirm the output contains the prediction label.

## System architecture

#### How records move through the pipeline

```mermaid
flowchart TD
    A[Complaint records] --> B[Ingest and validate]
    B --> C[Encode categories and assemble features]
    C --> D[Train and evaluate random forest]
    D -->|Accepted| E[Model in S3]
    F[Incoming Parquet] --> G{Required columns present?}
    G -->|Yes| H[Score with Spark ML]
    G -->|No| I[Log invalid file]
    E --> H
    H --> J[Prediction Parquet]
    H --> K[Archive input copy]
```

## Technology stack

### Tech stack flow

![Parquet to PySpark to Spark ML to Amazon S3](docs/tech-stack-flow.svg)

## Engineering design decisions

### Explore the implementation

| Stage | Design choice |
| --- | --- |
| [Ingestion](finance_complaint/component/training/data_ingestion.py) | Download complaint records and append batches to Parquet. |
| [Feature preparation](finance_complaint/component/training/data_transformation.py) | Use Spark ML stages to index and encode categories and assemble the feature vector. |
| [Model training](finance_complaint/component/training/model_trainer.py) | Index the target label and fit a random forest. |
| [Batch output](finance_complaint/pipeline/prediction.py) | Keep the required columns and predicted label together. Write a separate copy of each valid input. |

## Data quality and reliability

Treat schema validation and output reconciliation as separate checks. A batch can skip invalid files, so compare the prediction and archive outputs with the intended inputs.

## Getting started

### Run from the repository root

The [Dockerfile](Dockerfile) uses Ubuntu 20.04 and Java 8. The image starts Airflow by default. Override the entrypoint for a single job.

1. Configure your own [model location](finance_complaint/constant/model/) and [data paths](finance_complaint/constant/prediction_pipeline_config/file_config.py). Match the S3 endpoint in the [Spark configuration](finance_complaint/config/spark_manager.py) to your bucket region.
2. Set `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, and `MONGO_DB_URL` in the calling shell using your development environment. Spark startup requires network access to resolve its configured JARs.
3. Build the image and pass the environment by name. Keep credentials outside the build context.

```bash
docker build -t finance-complaints:local .
docker run --rm --entrypoint python3 \
  -e AWS_ACCESS_KEY_ID -e AWS_SECRET_ACCESS_KEY -e MONGO_DB_URL \
  finance-complaints:local main.py --t 1 --p 0
```

| Arguments | Execution |
| --- | --- |
| `--t 1 --p 0` | Train and evaluate a candidate model. |
| `--t 0 --p 1` | Score pending Parquet files using a saved model. |
| `--t 1 --p 1` | Run training first, followed by batch scoring. |

Both flags default to zero. For scoring, stage files with the required columns in the configured input prefix and verify that a saved model exists.

## Testing

### Check a batch

Compare a valid input with its prediction and archive outputs. Check row counts and the prediction label. The writer uses overwrite mode at each output path, so reusing the same filename can replace an earlier result. Invalid files are logged and skipped. The move to the failed directory is currently disabled.

The CLI logs caught exceptions. Check the logs and output paths alongside the process exit code.

## Limitations and future enhancements

### Trade-offs

Reusing filenames can overwrite results. Check logs and output paths as part of each run because the CLI catches exceptions.
