# Real-Time Stream Processing Workshop

**Build a Data Streaming Platform with Confluent Cloud & Apache Flink**

## Welcome to the Online Retailer Flink Workshop!

In this hands-on workshop, you'll step into the role of a data engineer at an online retailer tasked with building a real-time analytics platform. You'll capture live customer, order, and payment data from the retailer's operational database, clean and validate it to ensure data quality, protect sensitive credit card information with encryption, and create analytics-ready data products — all powered by Confluent Cloud and Apache Flink. By the end, you'll have streaming data flowing directly into a data lakehouse, queryable from Amazon Athena or Snowflake, without building a single ETL pipeline.

![Architecture](./assets/HLD.png)

## What You'll Build

By the end of this workshop, you'll have:

- ✅ **Real-time customer data** streaming from PostgreSQL to Confluent Cloud
- ✅ **Live product analytics** using Flink SQL joins and aggregations
- ✅ **Client-Side Field Level Encryption (CSFLE)** protecting sensitive credit card data with zero code changes
- ✅ **Apache Iceberg tables** with Tableflow for instant data lake integration
- ✅ **Data governance** with schema validation, data quality rules, and field-level encryption
- ✅ **Analytics-ready datasets** queryable from Amazon Athena and optionally Snowflake

**Time commitment:** 90 minutes total (30 min setup + 60 min labs)

## Prerequisites

Before starting, make sure you have:

| Requirement | Check |
|-------------|-------|
| **Confluent Cloud account** with [API Keys](https://docs.confluent.io/cloud/current/security/authenticate/workload-identities/service-accounts/api-keys/overview.html#resource-scopes) (`Cloud resource management` permissions) | [Sign up here](https://www.confluent.io/get-started/) |
| **AWS account** with credentials set | Set AWS env variables |
| **Terraform** installed | `brew install hashicorp/tap/terraform` or [download](https://www.terraform.io/downloads) |
| **GIT CLI** installed | `brew install git`  |
| **AWS CLI** installed | `brew install awscli`  |
| **Snowflake account** *(optional)* | With ACCOUNTADMIN privileges. For querying Iceberg tables as an alternative to Athena |
| **Confluent CLI** | Required for cleanup steps. `brew install confluentinc/tap/confluent` or [download](https://docs.confluent.io/confluent-cli/current/install.html) |

<details>
<summary>📦 Quick Install Commands</summary>

**macOS:**
```bash
brew tap hashicorp/tap
brew tap confluentinc/tap
brew install git hashicorp/tap/terraform awscli confluentinc/tap/confluent