# SSCV Backend Configuration

## 1. Database Setup

SSCV requires a PostgreSQL database to store incident reports.

1. **Install PostgreSQL** (if not already installed)

   Download from [postgresql.org](https://www.postgresql.org/download/) and follow the installer instructions. Note the port (default `5432`) and the superuser password you set.

2. **Create a dedicated database user and database**

   Open a terminal (or use pgAdmin) and execute:

 ```sql
   -- Create the dedicated user
   CREATE USER sscv_user WITH PASSWORD 'your_strong_password';

   -- Create the database
   CREATE DATABASE sscv_db;

   -- Grant all privileges
   GRANT ALL PRIVILEGES ON DATABASE sscv_db TO sscv_user;
```


> **Security note**: Use a strong password in production. The example above is for local development only.



3. **Create the required table**

Connect to the new database and create the `incident` table:

``` SQL
\c sscv_db;  -- or `psql -d sscv_db`

CREATE TABLE incident (
    id SERIAL PRIMARY KEY,
    violation_type VARCHAR(100) NOT NULL,
    missing_items TEXT[],
    location VARCHAR(200),
    evidence_images TEXT[],
    reported_date DATE NOT NULL,
    reported_time TIME NOT NULL,
    report_text TEXT,
    email_recipients TEXT[],
    email_sent BOOLEAN DEFAULT FALSE,
    email_sent_at TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

GRANT ALL PRIVILEGES ON TABLE incident TO sscv_user;
ALTER TABLE incident OWNER TO sscv_user;
```

Start PostgreSQL and ensure it’s running.

## 2. Configuration Files

The system looks for configuration files in the `configs/` directory at the root of the project. If it does not exist, create it:

```
📁 safeshieldcv/
 ├── 📁 configs
 ├── 📁 frontend/
 ├── 📁 backend/
 └── ...
 ```

### 2.1. Backend Configuration File

Create `configs/backend_config.env` with the following content (adjust values as needed):

```ini
# Database settings
DB_USER=sscv_user
DB_PASSWORD=your_strong_password
DB_HOST=localhost
DB_PORT=5432
DB_NAME=sscv_db

# Ollama settings
OLLAMA_BASE_URL=http://localhost:11434
OLLAMA_MODEL=llama3:8b

# Backend Email settings (used by the SMTP service)
EMAIL_SENDER=your-email@gmail.com
EMAIL_PASSWORD=your-app-password
EMAIL_SMTP_SERVER=smtp.gmail.com
EMAIL_SMTP_PORT=587

# Evidence directory (absolute path where violation images are saved)
EVIDENCE_BASE_DIR=C:/path/to/your/safeshieldcv

# API settings
SSCV_API_HOST=127.0.0.1
SSCV_API_PORT=8000
DEBUG=true
```

> **IMPORTANT**:
> For the `EMAIL_PASSWORD`, do not use your regular Gmail password. You must generate a 16-character [App Password](https://support.google.com/accounts/answer/185833) from your Google Account security settings (2FA must be enabled).
> `Google Account → Security → App Passwords`


### 2.2. Frontend Configuration File

Create`configs/frontend_config.json`:

``` json
{
  "backend": {
    "api_url": "http://localhost:8000/sscv/api",
    "timeout_seconds": 30
  },

  "detection": {
    "tolerance_seconds": 15,
    "confidence_threshold": 0.25,
    "evidence_dir": "daily_violations"
  },

  "ui": {
    "default_location": "Site Area",
    "default_recipients": ["your_email@gmail.com"]
  }
}
```

- `api_url` Must match the backend host/port

- `tolerance_seconds` Time (in seconds) before a repeated violation triggers a new alert

- `confidence_threshold` Minimum confidence for YOLO detections (`0.0–1.0`).

- `evidence_dir` Subdirectory (relative to `EVIDENCE_BASE_DIR`) where images are stored.

- `default_recipients` Default list of email addresses for alerts (can be changed in the UI)


## 3. Verifying the Setup

1. **Start Ollama** with the required model:

``` bash
ollama pull llama3:8b   # if not already downloaded
ollama serve
```

2. Run the backend (see [SSCV Backend](./Backend.md) and check the logs for successful connections to the database and Ollama.