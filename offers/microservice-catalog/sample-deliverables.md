# Sample Deliverables

This document provides fictional sample deliveries for each service in the microservice catalog.

## 1. README Polish

**Input:**
- `readme_url`: `https://github.com/fictional-user/sample-project/blob/main/README.md`
- `project_goal`: "A simple command-line tool for tracking daily water intake."

**Output:**
```markdown
# HydroTrack 💧

HydroTrack is a lightweight command-line interface (CLI) tool designed to help you monitor and achieve your daily hydration goals.

## Features
- Quick logging of water intake.
- Daily progress visualization.
- Customizable daily goals.

## Installation
`npm install -g hydrotrack`

## Usage
`hydrotrack add 500ml`
```

**Changes Made:**
- Added professional title and emoji.
- Structured with clear headers.
- Included quick-start usage examples.

---

## 2. API Docs QA

**Input:**
- `openapi_spec_url`: `https://api.fictional-service.com/v1/openapi.json`
- `base_url`: `https://api.fictional-service.com/v1`

**Output:**
- **Inconsistencies Found:**
  - `POST /users` documentation says it returns `201 Created`, but the server actually returns `200 OK`.
  - Field `last_login` is documented as a `string` (date-time), but returns `null` when never logged in, which isn't specified in the schema.
- **Typo Fixes:**
  - "retreive" corrected to "retrieve" in 3 endpoint descriptions.
- **Validation Report:** OpenAPI 3.0.1 validation passed with 2 warnings.

---

## 3. JSON Schema Cleanup

**Input:**
- `json_data`:
  ```json
  {
    "user_id": 101,
    "username": "jdoe",
    "meta": {
      "signup_date": "2023-01-01",
      "flags": [1, 0, 1]
    }
  }
  ```

**Output:**
- **Optimized Schema:**
  ```json
  {
    "$schema": "http://json-schema.org/draft-07/schema#",
    "type": "object",
    "properties": {
      "user_id": { "type": "integer" },
      "username": { "type": "string", "minLength": 3 },
      "meta": {
        "type": "object",
        "properties": {
          "signup_date": { "type": "string", "format": "date" },
          "flags": { "type": "array", "items": { "type": "integer", "enum": [0, 1] } }
        }
      }
    }
  }
  ```
- **Validation Results:** Input data matches the optimized schema perfectly.

---

## 4. Broken Link Sweep

**Input:**
- `target_url`: `https://docs.fictional-project.io`
- `depth`: 2

**Output:**
- **Broken Links:**
  - Source: `https://docs.fictional-project.io/intro` -> Target: `https://docs.fictional-project.io/setup-guide` (Status: 404)
  - Source: `https://docs.fictional-project.io/footer` -> Target: `https://twitter.com/old_account_link` (Status: 404)
- **Total Links Scanned:** 142

---

## 5. Security Headers & Web Config Review

**Input:**
- `domain`: `https://secure-app.fictional-fintech.com`

**Output:**
- **Header Score:** B-
- **Missing Headers:**
  - `Content-Security-Policy`
  - `Permissions-Policy`
- **Misconfigured Headers:**
  - `X-Frame-Options`: Set to `ALLOWALL`, should be `SAMEORIGIN` or `DENY`.
- **Recommendations:**
  - Implement a basic CSP to mitigate XSS.
  - Set `Strict-Transport-Security` with a longer max-age (current is only 3600).
