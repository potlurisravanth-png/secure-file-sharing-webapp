# Secure File-Sharing Web Application on AWS

A Flask web app on AWS that uploads a file to S3 and emails up to 5 people a download link that expires in 24 hours.

## Overview
This project is a secure file-sharing web application architected on AWS. It uses **Python Flask** on **EC2** for the backend, **S3** for scalable file storage, **RDS (MySQL)** for metadata management, and **AWS Lambda/SES** for a decoupled, serverless notification system.

## At a glance

| What | Number |
|---|---|
| AWS services connected | **5**: EC2, S3, RDS (MySQL), Lambda, SES |
| Recipients per upload | Up to **5**, each emailed the download link |
| Download link lifetime | **24 hours** (pre-signed S3 URL) |
| Email delivery | **Asynchronous**: the upload returns without waiting for the email (Lambda event invocation) |
| Backend | One Flask service, **111 lines** of Python |

## Key Features
*   **Compute**: Flask backend deployed on AWS EC2.
*   **Secure Storage**: Files are stored in S3 under unique UUID keys and shared through pre-signed links that expire after 24 hours.
*   **Managed Database**: Every upload (file ID, name, S3 key, link and recipients) is recorded in AWS RDS (MySQL).
*   **Serverless Notifications**: After an upload, the app invokes an AWS Lambda function asynchronously, which emails each recipient through SES.
*   **Input Checks**: Uploads with no file, no recipients or more than 5 recipients are rejected.
*   **Security**: Implemented IAM Roles and Security Groups for least-privilege access.

## Architecture
- **Frontend**: HTML/CSS (Jinja2 Templates).
- **Backend**: Python Flask.
- **Database**: AWS RDS (MySQL).
- **Storage**: AWS S3.
- **Async Tasks**: AWS Lambda + SES.

## Installation
1.  Clone the repo:
    ```bash
    git clone https://github.com/potlurisravanth-png/secure-file-sharing-webapp.git
    cd secure-file-sharing-webapp
    ```
2.  Install dependencies:
    ```bash
    pip install -r requirements.txt
    ```
3.  Configure Environment Variables (`.env`):
    ```
    DB_HOST=your-rds-endpoint
    DB_USER=admin
    DB_PASSWORD=secret
    S3_BUCKET=your-bucket-name
    ```
4.  Run the app:
    ```bash
    python src/main.py
    ```

## Requirements
*   Python 3.8+
*   Flask
*   Boto3
*   PyMySQL
