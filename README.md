# Fraud Detection & Privacy Platform

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Kafka](https://img.shields.io/badge/Apache%20Kafka-000000?style=for-the-badge&logo=apachekafka&logoColor=white)
![Spark](https://img.shields.io/badge/Apache%20Spark-E25A1C?style=for-the-badge&logo=apachespark&logoColor=white)
![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=for-the-badge&logo=mlflow&logoColor=white)

A production-grade Data Engineering & MLOps platform designed for real-time financial crime detection and GDPR-compliant data synthesis.

## Connected Ecosystem
This project is part of a broader FinCrime suite. While this platform handles the "heavy lifting" of data engineering, the final intelligence is handled by my sister project:
👉 **[AML Investigation AI Agent](https://github.com/diransuraj/aml-ai-agent)** - *Graph-based kingpin detection and autonomous investigations.*

## Architecture (Medallion)
The platform follows the Medallion Architecture to transform raw event streams into business-ready features.

```mermaid
graph LR
    A[Kafka Stream] --> B[Spark Streaming]
    B --> C[(Bronze: Raw)]
    C --> D[(Silver: Cleaned)]
    D --> E[(Gold: Features)]
    E --> F[MLflow/FastAPI]
    E --> G[SDV Synthetic Data]
    
    style C fill:#cd7f32,stroke:#333
    style D fill:#c0c0c0,stroke:#333
    style E fill:#ffd700,stroke:#333
```
