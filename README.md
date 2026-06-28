# AWS Bedrock Knowledge Base — Lambda Q&A App

A serverless question-answering application that uses **Amazon Bedrock Knowledge Base** and **Anthropic Claude** to answer natural-language questions grounded in a curated set of AWS documentation PDFs.

---

## Table of Contents

- [Architecture Overview](#architecture-overview)
- [Project Structure](#project-structure)
- [Knowledge Base Documents](#knowledge-base-documents)
- [Prerequisites](#prerequisites)
- [AWS Setup](#aws-setup)
  - [1. Upload Documents to S3](#1-upload-documents-to-s3)
  - [2. Create a Bedrock Knowledge Base](#2-create-a-bedrock-knowledge-base)
  - [3. Create the Lambda Function](#3-create-the-lambda-function)
  - [4. Assign IAM Permissions](#4-assign-iam-permissions)
- [Local Development Setup](#local-development-setup)
  - [1. Install Python](#1-install-python)
  - [2. Create a Virtual Environment](#2-create-a-virtual-environment)
  - [3. Install Requirements](#3-install-requirements)
  - [4. Configure AWS Credentials](#4-configure-aws-credentials)
- [Running Locally](#running-locally)
- [Deploying to AWS Lambda](#deploying-to-aws-lambda)
- [Testing the Lambda Function](#testing-the-lambda-function)
- [Configuration Reference](#configuration-reference)
- [Troubleshooting](#troubleshooting)

---

## Architecture Overview

```
User Prompt
    │
    ▼
AWS Lambda (lambda_function.py)
    │
    ▼
Amazon Bedrock — retrieve_and_generate API
    │
    ├── Bedrock Knowledge Base (vector store)
    │       └── S3 Bucket (PDF documents)
    │
    └── Foundation Model: anthropic.claude-instant-v1
    │
    ▼
Generated Answer returned to caller
```

**Flow:**
1. A caller invokes the Lambda function with a JSON payload containing a `prompt` field.
2. The Lambda passes the prompt to the Bedrock `retrieve_and_generate` API.
3. Bedrock retrieves relevant chunks from the Knowledge Base (backed by the S3 PDFs) and feeds them to Claude Instant.
4. Claude generates a grounded answer, which is returned in the Lambda response.

---

## Project Structure

```
Knowledge_Base/
├── lambda_function.py   # Lambda handler — core application logic
├── requirements.txt     # Python dependencies for local development
├── README.md            # This file
└── S3Docs/              # Source PDF documents to index in the Knowledge Base
    ├── Amazon EBS FAQs Amazon Web Services.pdf
    ├── Amazon EC2 FAQs.pdf
    ├── Amazon Elastic Container Service FAQs.pdf
    ├── Amazon Simple Storage Service.pdf
    ├── AWS Certified Solutions Architect Associate Exam Guide.pdf
    ├── AWS Lambda  FAQs.pdf
    └── Ramp Up Guide Architect.pdf
```

---

## Knowledge Base Documents

The `S3Docs/` folder contains AWS official documentation PDFs that are indexed in the Bedrock Knowledge Base:

| Document | Description |
|---|---|
| Amazon EBS FAQs | Elastic Block Store frequently asked questions |
| Amazon EC2 FAQs | Elastic Compute Cloud frequently asked questions |
| Amazon ECS FAQs | Elastic Container Service frequently asked questions |
| Amazon S3 | Simple Storage Service documentation |
| AWS Solutions Architect Exam Guide | SAA-C03 certification exam guide |
| AWS Lambda FAQs | Lambda service frequently asked questions |
| Ramp Up Guide — Architect | AWS architect learning path guide |

---

## Prerequisites

- **Python 3.11+** (matches the AWS Lambda Python runtime)
- **AWS Account** with access to Amazon Bedrock
- **AWS CLI** installed and configured
- **IAM permissions** to use Bedrock, S3, and Lambda
- Amazon Bedrock **model access** granted for `anthropic.claude-instant-v1` in `us-west-2`

---

## AWS Setup

### 1. Upload Documents to S3

Create an S3 bucket and upload all files from `S3Docs/`:

```bash
# Create a bucket (replace <your-bucket-name> with a unique name)
aws s3 mb s3://<your-bucket-name> --region us-west-2

# Upload all PDF documents
aws s3 cp S3Docs/ s3://<your-bucket-name>/knowledge-base-docs/ --recursive
```

### 2. Create a Bedrock Knowledge Base

1. Open the [Amazon Bedrock console](https://console.aws.amazon.com/bedrock).
2. Navigate to **Knowledge bases** → **Create knowledge base**.
3. Set a name, choose the S3 data source pointing to `s3://<your-bucket-name>/knowledge-base-docs/`.
4. Select an embeddings model (e.g., `amazon.titan-embed-text-v1`).
5. Choose or create an OpenSearch Serverless vector store.
6. Complete creation and note the **Knowledge Base ID** (e.g., `O41RCIQ46A`).
7. Run a **Sync** to index all documents.

### 3. Create the Lambda Function

1. Open the [Lambda console](https://console.aws.amazon.com/lambda).
2. Create a new function:
   - **Runtime:** Python 3.11
   - **Architecture:** x86_64
   - **Region:** `us-west-2` (must match the Bedrock Knowledge Base region)
3. Upload or paste the contents of `lambda_function.py` as the function code.
4. Set **Timeout** to at least **30 seconds** (Bedrock calls can take several seconds).
5. Set **Memory** to **256 MB** or higher.

### 4. Assign IAM Permissions

Attach the following permissions to the Lambda execution role:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "bedrock:RetrieveAndGenerate",
        "bedrock:Retrieve",
        "bedrock:InvokeModel"
      ],
      "Resource": "*"
    }
  ]
}
```

> **Tip:** For production use, scope the `Resource` field to specific Bedrock Knowledge Base and model ARNs.

---

## Local Development Setup

### 1. Install Python

Download and install Python 3.11+ from [python.org](https://www.python.org/downloads/).

Verify installation:

```bash
python --version
# Python 3.11.x
```

### 2. Create a Virtual Environment

```bash
# Navigate to the project directory
cd c:\Projects\Knowledge_Base

# Create a virtual environment
python -m venv .venv

# Activate the virtual environment (Windows)
.venv\Scripts\activate

# Activate the virtual environment (macOS/Linux)
source .venv/bin/activate
```

After activation, your prompt will show `(.venv)`.

### 3. Install Requirements

```bash
pip install -r requirements.txt
```

Verify the installation:

```bash
pip list
# Should show boto3 and botocore
```

### 4. Configure AWS Credentials

Option A — AWS CLI (recommended):

```bash
aws configure
# AWS Access Key ID:     <your-access-key>
# AWS Secret Access Key: <your-secret-key>
# Default region name:   us-west-2
# Default output format: json
```

Option B — Environment variables:

```bash
# Windows (PowerShell)
$env:AWS_ACCESS_KEY_ID     = "your-access-key"
$env:AWS_SECRET_ACCESS_KEY = "your-secret-key"
$env:AWS_DEFAULT_REGION    = "us-west-2"

# macOS/Linux
export AWS_ACCESS_KEY_ID="your-access-key"
export AWS_SECRET_ACCESS_KEY="your-secret-key"
export AWS_DEFAULT_REGION="us-west-2"
```

---

## Running Locally

You can invoke the Lambda handler directly from a Python script to test it locally without deploying to AWS.

Create a test script `test_local.py`:

```python
from lambda_function import lambda_handler

# Simulate a Lambda event
event = {
    "prompt": "What are the key differences between Amazon EBS and Amazon S3?"
}

# Context can be None for local testing
response = lambda_handler(event, None)
print(response)
```

Run it:

```bash
python test_local.py
```

Expected output:

```json
{
  "statusCode": 200,
  "body": "Amazon EBS is a block storage service designed for use with EC2 instances..."
}
```

> **Note:** Your AWS credentials must have Bedrock permissions, and the Knowledge Base must be synced with documents before local invocation will work.

---

## Deploying to AWS Lambda

### Option A — AWS Console

1. Zip the function file:
   ```bash
   Compress-Archive -Path lambda_function.py -DestinationPath lambda_function.zip
   ```
2. In the Lambda console, choose **Upload from** → **.zip file** and upload `lambda_function.zip`.

### Option B — AWS CLI

```bash
# Zip the function
Compress-Archive -Path lambda_function.py -DestinationPath lambda_function.zip -Force

# Deploy to existing Lambda function
aws lambda update-function-code \
  --function-name <your-function-name> \
  --zip-file fileb://lambda_function.zip \
  --region us-west-2
```

> `boto3` does **not** need to be included in the deployment package — it is pre-installed in all Lambda Python runtimes.

---

## Testing the Lambda Function

### Via AWS Console

1. Open the Lambda function in the console.
2. Click **Test** → **Create new test event**.
3. Use this JSON payload:
   ```json
   {
     "prompt": "What is Amazon EC2 and what are its use cases?"
   }
   ```
4. Click **Test** and inspect the response.

### Via AWS CLI

```bash
aws lambda invoke \
  --function-name <your-function-name> \
  --payload '{"prompt": "What is AWS Lambda?"}' \
  --cli-binary-format raw-in-base64-out \
  --region us-west-2 \
  response.json

cat response.json
```

---

## Configuration Reference

| Parameter | Location | Current Value | Description |
|---|---|---|---|
| `knowledgeBaseId` | `lambda_function.py` line 14 | `O41RCIQ46A` | Bedrock Knowledge Base ID |
| `modelArn` | `lambda_function.py` line 15 | `arn:aws:bedrock:us-west-2::foundation-model/anthropic.claude-instant-v1` | Foundation model ARN |
| AWS Region | boto3 client | `us-west-2` (default from credentials) | Must match the Knowledge Base region |

To use a different Knowledge Base or model, update the corresponding values in `lambda_function.py`.

**Available Claude models on Bedrock (us-west-2):**

| Model | ARN Suffix |
|---|---|
| Claude Instant v1 *(current)* | `anthropic.claude-instant-v1` |
| Claude v2 | `anthropic.claude-v2` |
| Claude 3 Haiku | `anthropic.claude-3-haiku-20240307-v1:0` |
| Claude 3 Sonnet | `anthropic.claude-3-sonnet-20240229-v1:0` |

---

## Troubleshooting

| Error | Likely Cause | Fix |
|---|---|---|
| `AccessDeniedException` | Lambda role missing Bedrock permissions | Add `bedrock:RetrieveAndGenerate` to the IAM role |
| `ResourceNotFoundException` | Wrong Knowledge Base ID | Verify the ID in the Bedrock console |
| `ModelNotReadyException` | Model access not enabled | Enable model access in Bedrock console → **Model access** |
| `KeyError: 'prompt'` | Test event missing `prompt` field | Include `{"prompt": "your question"}` in the event |
| Empty or irrelevant answer | Documents not synced | Re-sync the Knowledge Base data source in the Bedrock console |
| Timeout error | Lambda timeout too short | Increase Lambda timeout to 30–60 seconds |
