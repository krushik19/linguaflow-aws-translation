# LinguaFlow – AI Translation Service PoC

**Course:** DLBPAWSCLES – Project AWS: Cloud Essentials  
**Task:** Task 3 – Developer for AI/ML Agent  
**Institution:** IU International University of Applied Sciences


## Overview
This repository contains the proof-of-concept (PoC) implementation 
for the LinguaFlow AI-powered translation service built on AWS 
cloud infrastructure. The notebook simulates the serverless 
translation pipeline and provides evidence for Sections 2.4 
and 2.5 of the project report.


## What This Code Does
- Simulates the AWS Lambda translateHandler function
- Demonstrates IAM role configuration and least-privilege design
- Tests 10 language pairs (English to French, German, Spanish, 
  Italian, Dutch, Polish, Portuguese, Arabic, Chinese, Japanese)
- Measures end-to-end latency and simulates cold start behaviour
- Demonstrates S3 template caching and throttling mitigation
- Produces cost summary for the one-month PoC


## AWS Services Simulated
- AWS Lambda (Node.js 20.x runtime)
- Amazon Bedrock (Claude 3 Haiku)
- Amazon API Gateway (REST API)
- Amazon S3 (template and log buckets)
- Amazon CloudWatch (metrics and alarms)


## How to Run
1. Open `AI_Translation_Service_PoC.ipynb` in Jupyter Notebook
2. Run all cells in order (Cell → Run All)
3. Dependencies install automatically in Step 1

---

## Budget
Total PoC spend: **$0.80 USD** (within $1 budget limit)  
All services used within AWS Free Tier limits.
