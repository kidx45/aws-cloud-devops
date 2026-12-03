# Campus Notes Board

A small Flask web app where users upload PDF notes, list them and download them, deployed by hand on AWS in the eu-north-1 (Stockholm) Region. The PDFs are stored in a private S3 bucket, the note details in a private MySQL database on RDS, and the app runs on one EC2 instance behind nginx.

## 1. Overview and architecture diagram

Traffic flow:

1. A browser sends HTTP (port 80) to the EC2 instance in the public subnet, through the Internet Gateway.
2. nginx on the instance proxies the request to the Flask app (gunicorn) on 127.0.0.1:8000.
3. The app reads and writes note details in RDS MySQL over private IPs inside the VPC (port 3306).
4. The app stores and reads the PDFs in a private S3 bucket using the temporary credentials of the EC2 IAM role (no access keys).

| Item | Value |
| --- | --- |
| Region | eu-north-1 (Stockholm) |
| VPC | notes-vpc, 10.15.0.0/16 |
| public-subnet | 10.15.1.0/24, eu-north-1a |
| private-subnet-a | 10.15.2.0/24, eu-north-1a |
| private-subnet-b | 10.15.3.0/24, eu-north-1b |
| EC2 | notes-server, Ubuntu LTS, t3.small, gp3 8 GiB |
| RDS | notes-db, MySQL 8.4, db.t4g.micro, Single-AZ, gp3 20 GiB, not publicly accessible |
| S3 | private bucket, Block Public Access on, SSE-S3 |

![Architecture](screenshots/architecture.png)
_[look into: docs/diagram.png]_

## 2. Prerequisites

- An AWS account with a budget alert (monthly cost budget, $5) and MFA on the root user.
- An IAM user in an Administrators group (AdministratorAccess) with MFA, used for all work. The root user is not used for day-to-day work, and no long-term access keys are created.
- One Region used for everything: eu-north-1.
- A GitHub repository containing this code (a fork of the starter).
- Tools: a browser for the AWS console and Session Manager (no SSH key pair is used).

## 3. Deployment steps

**Network (console):** create the VPC (DNS resolution and DNS hostnames on), the three subnets above, an Internet Gateway attached to the VPC, and two route tables:

| Route table | Routes | Associated subnets |
| --- | --- | --- |
| main | local only (left untouched) | none |
| public-rt | local, 0.0.0.0/0 -> Internet Gateway | public-subnet |
| private-rt | local only | private-subnet-a, private-subnet-b |

**Security groups:** `app-sg` allows inbound HTTP 80 from my own IP only (no SSH, Session Manager is used). `db-sg` allows inbound MySQL 3306 with the source set to `app-sg`.

**IAM role:** `notes-ec2-role` with EC2 as the trusted service, the managed policy AmazonSSMManagedInstanceCore, and an inline policy for S3 (see section 6).

**EC2:** launched in public-subnet with auto-assign public IPv4, `app-sg` and `notes-ec2-role`. Connected through Session Manager.

**On the server:**

```bash
# packages
sudo apt update && sudo apt upgrade -y
sudo apt install -y git nginx mysql-client python3 python3-venv python3-pip

# non-login service user and directories
sudo useradd --system --shell /usr/sbin/nologin --home /opt/notes notes
sudo mkdir -p /opt/notes /etc/notes
sudo chown notes:notes /opt/notes

# code and Python environment
sudo -u notes git clone <REPOSITORY-URL> /opt/notes/source
sudo -u notes python3 -m venv /opt/notes/venv
sudo -u notes /opt/notes/venv/bin/pip install -r /opt/notes/source/app/requirements.txt
```

**systemd service** (`/etc/systemd/system/notes.service`):

```ini
[Unit]
Description=Campus Notes Board
After=network.target

[Service]
User=notes
Group=notes
WorkingDirectory=/opt/notes/source/app
EnvironmentFile=/etc/notes/notes.env
ExecStart=/opt/notes/venv/bin/gunicorn --bind 127.0.0.1:8000 --workers 2 --access-logfile - app:app
Restart=always

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now notes
```

**nginx** (`/etc/nginx/sites-available/notes`, linked into `sites-enabled`, default site removed):

```nginx
server {
    listen 80;
    server_name _;
    client_max_body_size 12m;

    location / {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

`client_max_body_size` is raised above the app's 10 MB limit, otherwise PDF uploads fail with nginx 413. The app listens on a high port because a non-root process cannot bind to port 80.

**Reboot test:** after `sudo reboot`, both `notes` and `nginx` came back with no manual action.

**Diagnosis commands used:** `systemctl status notes`, `ss -tlnp`, `curl -I http://localhost`, `top`.

## 4. Configuration variables

Names only. Never put real values in this file.

| Variable | Meaning |
| --- | --- |
| `DB_HOST` | RDS endpoint |
| `DB_PORT` | Database port |
| `DB_NAME` | Database name |
| `DB_USER` | Application database user |
| `DB_PASSWORD` | Password for that user (kept in an env file outside Git) |
| `S3_BUCKET` | Bucket for the PDFs |
| `AWS_REGION` | Region of the bucket |
| `MAX_UPLOAD_MB` | Largest PDF accepted (optional) |

The environment file is `/etc/notes/notes.env`. It is owned by the `notes` service user with mode `600` (`-rw------- notes notes`), it lives outside the repository, and `.gitignore` excludes `.env` and `*.env`. systemd loads it through `EnvironmentFile=`. There are no AWS access keys in it.

## 5. Database and S3 setup

**Database.** From the EC2 instance I connected to RDS with the mysql client using the RDS endpoint and the master user, then created the application database, a dedicated application user and the table:

```sql
CREATE DATABASE notes_db;
CREATE USER 'notes_app'@'%' IDENTIFIED BY '<password>';
GRANT SELECT, INSERT ON notes_db.* TO 'notes_app'@'%';
USE notes_db;
CREATE TABLE notes (
    id INT AUTO_INCREMENT PRIMARY KEY,
    title VARCHAR(255) NOT NULL,
    course_name VARCHAR(150) NOT NULL,
    description TEXT,
    s3_object_key VARCHAR(500) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

The application user has only SELECT and INSERT on `notes_db`, because those are the only statements the app runs. The master user is used only for setup. Automated backups are on with 1 day of retention (InnoDB, the MySQL default). RDS uses a DB subnet group containing only the two private subnets.

**S3 bucket.** Created in eu-north-1 with Block Public Access fully on, ACLs disabled (Bucket owner enforced), no bucket policy, and default encryption SSE-S3. Object keys are generated by the app as `notes/<uuid>.pdf`; the user's file name is never used.

## 6. Security

**Security groups**

| Group | Inbound rule | Why |
| --- | --- | --- |
| app-sg | HTTP 80 from my IP only | Only I can reach the web app. No SSH, access is through Session Manager. |
| db-sg | MySQL 3306 from `app-sg` (a security group, not a CIDR) | Only the app server can reach the database. |

**Why RDS is private.** It has no public IP (Public access: No), it sits in private subnets whose route table has no route to the Internet Gateway, and `db-sg` accepts only `app-sg`. A public database could be attacked or password-guessed from the internet; here the only path to the data is through the application.

**IAM role `notes-ec2-role`.** The instance has no access keys. The AWS SDK (boto3) asks the instance for the role's temporary credentials, which rotate automatically. The role has the managed policy AmazonSSMManagedInstanceCore (for Session Manager) and this inline policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["s3:PutObject", "s3:GetObject"],
      "Resource": "arn:aws:s3:::campus-notes-kidustessema-cats/notes/*"
    },
    {
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::campus-notes-kidustessema-cats"
    }
  ]
}
```

- `"Effect": "Allow"`: the statement grants access; everything not allowed stays denied by default.
- `s3:PutObject`: lets the app upload a PDF. It is an object-level action.
- `s3:GetObject`: lets the app download a PDF. Also object-level.
- `arn:aws:s3:::campus-notes-kidustessema-cats/notes/*`: object-level actions apply to objects, so the resource is the bucket plus the `notes/` prefix. Nothing outside that prefix is reachable.
- `s3:ListBucket`: a bucket-level action, used by the `/health` check (HeadBucket). Without it, a missing key returns 403 instead of 404.
- `arn:aws:s3:::campus-notes-kidustessema-cats`: bucket-level actions use the bucket ARN itself, with no `/*`.
- There is no delete permission, so the app cannot remove objects.

**Other controls:** the root user is not used for work, MFA is enabled on root and on the IAM user, no access keys exist, the secrets file is mode 600 and not in Git, and the service runs as a non-login user.

## 7. Evidence

_[FILL IN: link each screenshot you saved, for example:]_

- Budget alert and billing access: `screenshots/budget.png`
- VPC, subnets, route tables and security groups: `screenshots/vpc.png`, `screenshots/route-tables.png`, `screenshots/security-groups.png`
- Service, nginx and reboot proof: `screenshots/service-status.png`
- RDS configuration (Public access: No, db-sg, subnet group): `screenshots/rds.png`
- End-to-end test (upload, S3 object, list, download): `screenshots/end-to-end.png`
- Direct S3 object URL returning 403: `screenshots/s3-403.png`
- CloudWatch alarm in OK, In alarm and back to OK: `screenshots/alarm-*.png`
- CloudTrail event (RunInstances) with user, time and resource: `screenshots/cloudtrail.png`
- Break-it-yourself notes: `docs/troubleshooting.md`

## 8. Known limitations, cost and cleanup

**Limitations**

From the starter, which still apply:

- No login: anyone who can reach the app can upload and download.
- No delete or edit of notes.
- No rate limit and no CSRF protection.
- If the database insert fails after the file reached S3, the object is left behind; the role has no delete permission.
- Plain HTTP only.

Specific to my deployment:

- Single EC2 instance and Single-AZ RDS: no failover. The DB subnet group spans two AZs, so Multi-AZ could be enabled later without rebuilding the network.
- app-sg is open only to my own IP, which can change; when it does, the site times out until the rule is updated.
- The public IP changes if the instance is stopped and started.
- No NAT Gateway, so instances in the private subnets cannot reach the internet (only RDS lives there).
- Secrets are in a mode-600 environment file, not in SSM Parameter Store.
- The Dev/Test RDS template was unavailable on the Free plan, so I used the Free tier template.

**What I would change for production:** HTTPS with a certificate (behind a load balancer or with Let's Encrypt), user login, an Application Load Balancer with instances in two AZs, Multi-AZ RDS, secrets in SSM Parameter Store or Secrets Manager, a WAF or rate limit, and deleting or lifecycle rules for S3.
