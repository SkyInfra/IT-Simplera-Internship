# Week 03 — Integrate a Database and Cloud Storage

<sub>IT Simplera · Cloud Computing AWS · Individual hands-on assignment · Documentation prepared: 09 December 2026</sub>

A Flask-based Cloud File & Records Manager deployed on Amazon EC2. The application stores structured records in a private Amazon RDS for PostgreSQL database and uploads/downloads files through a private Amazon S3 bucket. The EC2 instance accesses S3 through an attached IAM instance role rather than long-lived AWS access keys.

**Author:** Muhammad Haseeb Akhtar · [SkyInfra](https://github.com/SkyInfra)  
**Repository:** [IT-Simplera-Internship](https://github.com/SkyInfra/IT-Simplera-Internship)  
**Demo endpoint:** [http://15.252.6.5:8000](http://15.252.6.5:8000)  
**AWS Region:** Asia Pacific (Mumbai), `ap-south-1`

> The demo endpoint uses plain HTTP and a temporary EC2 public address. It is provided for assignment demonstration, not as a production deployment. Do not publish credentials, database passwords, private keys, or unredacted environment files.

## 1. Assignment objective

Integrate a relational database and cloud object storage into a web application hosted on AWS. The application must support record CRUD operations through Amazon RDS and file upload, listing and download through Amazon S3. Access to AWS resources should follow least-privilege principles and use an EC2 IAM role instead of embedded credentials.

## 2. Solution overview

The browser sends requests to the Flask application running under Gunicorn on EC2. The application connects privately to PostgreSQL on RDS for record operations. For file operations, the application uses the EC2 instance profile to obtain temporary IAM credentials and calls S3 through the AWS SDK for Python (Boto3).

**Request flow**

1. User opens the Flask web application hosted on EC2.
2. Record create, read, update and delete requests are handled by Flask and stored in RDS PostgreSQL.
3. File uploads are stored as S3 objects under the `uploads/` prefix.
4. The application lists objects from S3 and generates time-limited presigned download URLs.
5. The EC2 application obtains AWS permissions from its attached IAM role; no static AWS access key is configured in the application.

## 3. AWS resources

| Resource | Deployed configuration |
|---|---|
| AWS Region | Asia Pacific (Mumbai), `ap-south-1` |
| Application host | Ubuntu 24.04 EC2, `t3.micro` |
| Application runtime | Python 3.12, Flask and Gunicorn |
| Application port | TCP `8000` |
| Database | Amazon RDS for PostgreSQL 18.3, `db.t4g.micro` |
| Database name | `cloud_records` |
| Database application role | `app_user` |
| Database exposure | Not publicly accessible; inbound PostgreSQL access is limited to the EC2 security group |
| Object storage | Private S3 bucket: `cloud-file-records-manager-haseeb-2026` |
| Object key prefix | `uploads/` |
| EC2 IAM role | `CloudFileRecordsEC2Role` |
| Instance profile | `CloudFileRecordsInstanceProfile` |
| Application security group | `cloud-records-ec2-sg-final` |

The database endpoint and passwords are intentionally not included in this repository. Configure them through environment variables on the deployment host.

## 4. Application features

### Database operations

- Create a record with a title and description.
- View the saved records.
- Update an existing record.
- Delete a record.
- Store records in PostgreSQL on Amazon RDS.

### S3 object operations

- Upload a file from the web interface.
- Store objects under the `uploads/` prefix in the S3 bucket.
- List stored objects and their sizes.
- Download files using short-lived presigned URLs.

## 5. Technology stack

- **Application:** Python 3.12, Flask
- **WSGI server:** Gunicorn
- **Database:** Amazon RDS for PostgreSQL, Psycopg 3
- **Object storage:** Amazon S3
- **AWS SDK:** Boto3
- **Compute:** Amazon EC2, Ubuntu 24.04
- **Service management:** systemd

## 6. Security configuration

- RDS is configured as **not publicly accessible**.
- The RDS security group allows PostgreSQL TCP port `5432` from the EC2 application security group, rather than from the public internet.
- The EC2 instance uses `CloudFileRecordsEC2Role` through its instance profile to access S3.
- The S3 role policy is scoped to the project bucket: `s3:ListBucket` on the bucket and `s3:GetObject` / `s3:PutObject` on objects in that bucket.
- Database credentials and the Flask secret key are stored in the deployment environment file and must never be committed.
- SSH access is restricted to the administrator's permitted source IP.

**Demo limitation:** The application currently uses HTTP on TCP port `8000`, exposed for the live assignment demonstration. For production, place the application behind HTTPS (for example, an Application Load Balancer with TLS), restrict inbound access, rotate secrets, and enable appropriate monitoring and backups.

## 7. Configuration and deployment outline

The application expects these environment variables. Use placeholders in documentation and provide real values only on the server:

| Variable | Purpose |
|---|---|
| `SECRET_KEY` | Flask session signing key |
| `DATABASE_HOST` | Private RDS endpoint |
| `DATABASE_PORT` | PostgreSQL port, normally `5432` |
| `DATABASE_NAME` | Application database, `cloud_records` |
| `DATABASE_USER` | Application database role, `app_user` |
| `DATABASE_PASSWORD` | Password for the application database role |
| `S3_BUCKET_NAME` | Private S3 bucket name |
| `AWS_REGION` | AWS region, `ap-south-1` |

### Local development

1. Install Python 3.12 and PostgreSQL.
2. Clone this repository and move into the assignment project directory once the application source is added.
3. Create and activate a virtual environment.
4. Install dependencies from `requirements.txt`.
5. Configure the required environment variables in a local `.env` file (never commit it).
6. Initialize the database using `database/schema.sql`.
7. Run the Flask application for local development.

Example commands:

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python app.py
```

### AWS deployment outline

1. Create a private RDS PostgreSQL database and configure its security group to accept port `5432` only from the EC2 application security group.
2. Create a private S3 bucket and a least-privilege IAM policy for the application bucket.
3. Attach the IAM role to the EC2 instance through an instance profile.
4. Configure the application environment variables on EC2 without committing secrets.
5. Install dependencies and run Gunicorn as a systemd service.
6. Open the application endpoint and validate database and S3 operations.

The deployed service uses Gunicorn bound to `0.0.0.0:8000`. Do not run the production service with Flask's debug mode enabled.

## 8. Validation and evidence

Capture and include screenshots in the assignment evidence package. Redact passwords, tokens, private keys and unrelated personal information before sharing.

| Test | Expected result |
|---|---|
| Open application homepage | Application page is displayed |
| Create and list a record | Record is saved in RDS and appears in the records page |
| Update a record | Updated values are displayed |
| Delete a record | Selected record is removed |
| Upload a file | File is stored in the S3 bucket under `uploads/` |
| List S3 files | Uploaded object appears in the application list |
| Download a file | Presigned URL retrieves the uploaded object |
| RDS network restriction | RDS is not publicly accessible and accepts database traffic from the EC2 security group only |
| IAM-based S3 access | EC2 application accesses the bucket through its instance role, without static AWS keys |
| Unauthorized access test | Verify that an unauthorised principal or public request cannot access private S3 objects; record the actual result in the report |

Only mark a test as passed when its result is supported by an observed test or screenshot. The accompanying technical report should record actual outcomes, any failures and their resolution.

## 9. Architecture and design notes

The deployed design is: **Browser → EC2 (Flask/Gunicorn) → RDS PostgreSQL** for record data, and **EC2 (IAM instance role) → private S3 bucket** for object storage. RDS is private and its database ingress is restricted to the EC2 security group. S3 access is mediated by the instance role and scoped bucket policy.

A separate architecture image is not included in this README. Add one to the assignment folder if it is required for the final submission.

## 10. Cleanup

After the instructor has reviewed the live demonstration and evidence, remove resources that are no longer needed to avoid ongoing AWS charges. Confirm that no evidence or report files remain to be collected before deletion.

1. Stop or terminate the EC2 instance after the demonstration.
2. Delete the RDS database after taking any required final evidence or backup.
3. Empty the S3 bucket, then delete it if the assignment no longer requires it.
4. Remove the EC2 instance profile, IAM role and project security groups when they are no longer attached or referenced.
5. Review the AWS billing console to confirm that billable resources have been removed.

Do not delete resources before the instructor's verification if a live demonstration is still required.

## 11. Submission checklist

- [x] Flask application deployed on EC2.
- [x] RDS PostgreSQL database initialized for the application.
- [x] S3 bucket created for uploaded objects.
- [x] EC2 instance profile and S3 IAM permissions configured.
- [ ] Attach final screenshots/evidence to this assignment folder.
- [ ] Add the completed technical report.
- [ ] Record the observed results of CRUD, upload, list, download and denied-access tests.
- [ ] Complete live demonstration and resource cleanup after instructor verification.

## 12. Technical report

Prepare the technical report using the actual AWS console screenshots and application evidence. The report should explain the implementation, security configuration, test results, issues encountered and their resolutions. Do not invent test outcomes or claim a security test passed without evidence.
