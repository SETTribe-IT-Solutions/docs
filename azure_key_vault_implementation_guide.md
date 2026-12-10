# Azure Key Vault — Implementation Guide for PHP Projects

> A step-by-step reference guide for integrating **Azure Key Vault** with PHP applications to securely store and retrieve sensitive credentials (database passwords, API keys, connection strings, certificates) instead of hardcoding them in source code.

---

## Table of Contents

1. [Objective & Architecture Overview](#1-objective--architecture-overview)
2. [Azure Portal Setup](#2-azure-portal-setup)
3. [App Registration & Authentication Setup](#3-app-registration--authentication-setup)
4. [IAM Permission Assignment](#4-iam-permission-assignment)
5. [Environment Configuration (`.env`)](#5-environment-configuration-env)
6. [PHP Connection File Implementation](#6-php-connection-file-implementation)
7. [Running & Testing](#7-running--testing)
8. [Security Best Practices](#8-security-best-practices)
9. [Troubleshooting](#9-troubleshooting)
10. [Quick-Start Checklist](#10-quick-start-checklist)

---

## 1. Objective & Architecture Overview

The main objective of integrating Azure Key Vault is to securely store sensitive information—such as database passwords, API keys, connection strings, and certificates—inside Azure Key Vault instead of hardcoding them in PHP source code.

**Key Benefits:**
- **Improved security** — Secrets are encrypted and access-controlled in Azure.
- **Prevents password leakage** — Sensitive values are never committed to version control.
- **Centralized secret management** — Rotate or update secrets in one place without redeploying code.
- **Production-ready implementation** — Uses OAuth 2.0 `client_credentials` flow with role-based access control (RBAC).

```text
┌───────────────────┐   1. POST /oauth2/token     ┌────────────────────┐
│                   │ ──────────────────────────► │                    │
│  PHP Application  │                             │ Microsoft Entra ID │
│  (Connection File)│ ◄────────────────────────── │                    │
│                   │   2. Bearer Access Token    └────────────────────┘
│                   │
│                   │   3. GET /secrets/{name}    ┌────────────────────┐
│                   │ ──────────────────────────► │                    │
│                   │                             │  Azure Key Vault   │
│                   │ ◄────────────────────────── │                    │
└───────────────────┘   4. Secret Value (JSON)    └────────────────────┘
```

---

## 2. Azure Portal Setup

### Step 1 — Create Resource Group

A Resource Group is a logical container that holds all related Azure resources together.

1. Log into the [Azure Portal](https://portal.azure.com/)
2. Navigate to **Resource Groups** → **Create**
3. Enter a Resource Group name (e.g., `demo-rg`)
4. Select your region and click **Review + create** → **Create**

### Step 2 — Create Azure Key Vault

1. Navigate to **Key Vaults** → **Create**
2. Select your Resource Group (e.g., `demo-rg`)
3. Enter a unique Key Vault name (e.g., `demo-vault` or `name-demo-vault`)
4. Complete the wizard and click **Create**

> [!NOTE]
> Use your Key Vault to store sensitive data such as Database Passwords, API Keys, Connection Strings, and Certificates instead of placing them directly in code.

### Step 3 — Create a Secret in Key Vault

1. Open your newly created Key Vault
2. In the left sidebar, navigate to **Objects** → **Secrets** → **Generate/Import**
3. Add the required secrets to your Key Vault (for example):
   - `db-name` — Database name
   - `db-user` — Database username
   - `db-password` — Database password
   - `merchant-key` — Merchant API/payment key (if applicable)
   - `merchant-id` — Merchant ID (if applicable)
4. Click **Create**

---

## 3. App Registration & Authentication Setup

### Step 4 — Create App Registration

To give an identity to the PHP application so Azure can verify who is requesting access:

1. In the Azure Portal, search for **App Registrations** → **New Registration**
2. Enter **Application Name:** `php-keyvault-app`
3. Click **Register**
4. From the **Overview** page, copy and save:
   - **Directory (tenant) ID** (`$tenantId`)
   - **Application (client) ID** (`$clientId`)

### Step 5 — Create Client Secret

A Client Secret acts like a password for the registered application.

1. Open your App Registration (`php-keyvault-app`)
2. In the left sidebar, go to **Certificates & Secrets** → **New Client Secret**
3. Enter **Description:** `php-secret` and choose an expiration period
4. Click **Add**
5. **Copy and save the Client Secret Value immediately** (it is hidden after you leave the page)

You should now have all three credentials required for token generation:

| Credential | Source | Purpose |
|---|---|---|
| **Tenant ID** | App Registration → Overview | Identifies your Azure AD / Entra tenant |
| **Client ID** | App Registration → Overview | Identifies the registered PHP app |
| **Client Secret** | Certificates & Secrets | Authenticates the PHP app to request tokens |

---

## 4. IAM Permission Assignment

### Step 6 — Assign IAM Role to Key Vault

Grant the registered application permission to read secrets from your Key Vault:

1. Open your **Key Vault** in the Azure Portal
2. In the left sidebar, click **Access Control (IAM)**
3. Click **Add** → **Add role assignment**
4. Select the role: **Key Vault Secrets User**
5. Under **Members**, assign access to **User, group, or service principal** and select `php-keyvault-app`
6. Click **Review + assign**

> [!IMPORTANT]
> Without the **Key Vault Secrets User** role assignment, requests from your PHP application to the Key Vault will fail with **`403 Forbidden`**.

---

## 5. Environment Configuration (`.env`)

All sensitive Azure credentials MUST be stored in a `.env` file at the project root (never hardcoded in PHP files or committed to Git).

### Step 7 — Create the `.env` File

Create a `.env` file in your project root (one level above `include/`, e.g., `projectRoot/.env`):

```ini
TENANT_ID=YOUR_TENANT_ID
CLIENT_ID=YOUR_CLIENT_ID
CLIENT_SECRET=YOUR_CLIENT_SECRET
VAULT_NAME=demo-vault
```

> [!IMPORTANT]
> Add `.env` to your `.gitignore` file so credentials are never committed to version control. You may commit a `.env.example` template with placeholder values for onboarding.

---

## 6. PHP Connection File Implementation

> [!IMPORTANT]
> **All Azure Key Vault integration code MUST live in the database connection file only** (e.g., `include/dbConfig.php` or `include/connection.php`). Do not scatter token generation or secret-fetching logic across multiple files.

### Step 8 — Update Your Connection File

The connection file handles:
1. Starting the PHP session (`session_start()`) if not already started.
2. Parsing `.env` via `loadEnvFile()` to read `TENANT_ID`, `CLIENT_ID`, `CLIENT_SECRET`, and `VAULT_NAME`.
3. Generating an OAuth 2.0 Bearer token via `getAzureToken()` and fetching secrets via `getAzureSecret()`.
4. **Caching credentials in `$_SESSION` for 1 hour (`3600` seconds)** so Azure Key Vault API calls are not repeated on every page request.
5. Establishing the `mysqli_connect()` database connection and setting the timezone (`Asia/Kolkata`).

```php
<?php

// Start session only if not already started
if (session_status() === PHP_SESSION_NONE) {
    session_start();
}

if (!function_exists('loadEnvFile')) {
    /**
     * Parse a .env file into an associative array.
     * Supports spaces around '=', single/double quotes, '#' comments, and CRLF.
     *
     * @return array<string, string>
     */
    function loadEnvFile(string $envPath): array
    {
        if (!is_file($envPath) || !is_readable($envPath)) {
            throw new RuntimeException("Environment file not found or unreadable: {$envPath}");
        }

        $lines = file($envPath, FILE_IGNORE_NEW_LINES | FILE_SKIP_EMPTY_LINES);
        if ($lines === false) {
            throw new RuntimeException("Unable to read environment file: {$envPath}");
        }

        $vars = [];
        foreach ($lines as $rawLine) {
            $line = trim($rawLine);
            if ($line === '' || strpos($line, '#') === 0) {
                continue;
            }

            $eqPos = strpos($line, '=');
            if ($eqPos === false) {
                continue;
            }

            $key = trim(substr($line, 0, $eqPos));
            $val = trim(substr($line, $eqPos + 1));

            if ($key === '') {
                continue;
            }

            $len = strlen($val);
            if ($len >= 2) {
                $first = $val[0];
                $last = $val[$len - 1];
                if (($first === '"' && $last === '"') || ($first === "'" && $last === "'")) {
                    $val = substr($val, 1, -1);
                }
            }

            $vars[$key] = $val;
        }

        return $vars;
    }
}

$envPath = $options['env_path'] ?? (dirname(__DIR__) . DIRECTORY_SEPARATOR . '.env');
$env = loadEnvFile($envPath);

$tenantId     = $env['TENANT_ID'];
$clientId     = $env['CLIENT_ID'];
$clientSecret = $env['CLIENT_SECRET'];
$vaultName    = $env['VAULT_NAME'];

if (!function_exists('getAzureToken')) {
    function getAzureToken(string $tenantId, string $clientId, string $clientSecret): string
    {
        $tokenUrl = "https://login.microsoftonline.com/$tenantId/oauth2/token";
        $data = http_build_query([
            'grant_type'    => 'client_credentials',
            'client_id'     => $clientId,
            'client_secret' => $clientSecret,
            'resource'      => 'https://vault.azure.net'
        ]);
        $ctx = stream_context_create([
            'http' => [
                'method'        => 'POST',
                'header'        => 'Content-Type: application/x-www-form-urlencoded',
                'content'       => $data,
                'ignore_errors' => true
            ]
        ]);
        $tokenResponse = json_decode(file_get_contents($tokenUrl, false, $ctx), true);
        return $tokenResponse['access_token'];
    }
}

if (!function_exists('getAzureSecret')) {
    function getAzureSecret(string $secretName, string $token, string $vaultName): string
    {
        $secretUrl = "https://$vaultName.vault.azure.net/secrets/$secretName?api-version=7.0";
        $ctx = stream_context_create([
            'http' => [
                'header'        => "Authorization: Bearer $token",
                'ignore_errors' => true
            ]
        ]);
        $secret = json_decode(file_get_contents($secretUrl, false, $ctx), true);
        return $secret['value'];
    }
}

// Check if valid session data exists and has not expired
if (
    isset($_SESSION['db_user']) &&
    isset($_SESSION['merchantId']) &&
    isset($_SESSION['session_expiry']) &&
    time() < $_SESSION['session_expiry']
) {
    // Load credentials from session — no Azure API calls
    $dbHost     = $_SESSION['db_host'];
    $dbName     = $_SESSION['db_name'];
    $dbUser     = $_SESSION['db_user'];
    $dbPassword = $_SESSION['db_password'];
    $dbPort     = $_SESSION['db_port'];
    $merchantId = $_SESSION['merchantId'];
    $merchantKey = $_SESSION['merchantKey'];
} else {
    // Session expired or empty — fetch fresh credentials from Azure Key Vault
    $azureToken = getAzureToken($tenantId, $clientId, $clientSecret);
    $dbHost     = "p:localhost";
    $dbName     = getAzureSecret('db-name', $azureToken, $vaultName);
    $dbUser     = getAzureSecret('db-user', $azureToken, $vaultName);
    $dbPassword = getAzureSecret('db-password', $azureToken, $vaultName);
    $dbPort     = 3306;

    $merchantKey = getAzureSecret('merchant-key', $azureToken, $vaultName);
    $merchantId  = getAzureSecret('merchant-id', $azureToken, $vaultName);

    // Save credentials in session for 1 hour
    $_SESSION['db_host']        = $dbHost;
    $_SESSION['db_name']        = $dbName;
    $_SESSION['db_user']        = $dbUser;
    $_SESSION['db_password']    = $dbPassword;
    $_SESSION['db_port']        = $dbPort;
    $_SESSION['merchantId']     = $merchantId;
    $_SESSION['merchantKey']    = $merchantKey;
    $_SESSION['session_expiry'] = time() + 3600;
}

// Uncomment only for local debugging (never echo secrets/IDs in production):
// echo $_SESSION['merchantId'];

$conn = mysqli_connect($dbHost, $dbUser, $dbPassword, $dbName, $dbPort) or die("Connection could not established");
$connect = $conn;
$con = $conn;
date_default_timezone_set('Asia/Kolkata');
?>
```

---

## 7. Running & Testing

### Step 9 — Test the Connection

1. Ensure **Apache** and **MySQL** are running in XAMPP
2. Confirm your `.env` file is placed at `projectRoot/.env` (one directory above `include/`)
3. Open your application in the browser (e.g., `http://localhost/your-project/`)
4. Verify that the database connection succeeds without errors and `$_SESSION['session_expiry']` is populated so subsequent requests reuse the cached session credentials for 1 hour.

---

## 8. Security Best Practices

- **Single-file integration:** Keep all Azure Key Vault token and secret-fetching logic inside the database connection file only (`include/dbConfig.php` or `include/connection.php`), with 1-hour `$_SESSION` caching to minimize API calls.
- **Never commit `.env`:** Store `TENANT_ID`, `CLIENT_ID`, `CLIENT_SECRET`, and `VAULT_NAME` in `.env` and exclude `.env` in `.gitignore`.
- **Do not echo secrets in production:** Never print or log fetched secrets (e.g., `db-password`, `merchant-key`, `merchant-id`) in production responses.
- **Least privilege:** Assign **Key Vault Secrets User** (read-only) rather than broader administrator roles, and scope it to the specific Key Vault.
- **Rotate client secrets:** Set an expiration reminder for `php-secret` in Azure App Registrations and rotate before expiry.

---

## 9. Troubleshooting

| Issue | Likely Cause | Resolution |
|---|---|---|
| `403 Forbidden` when fetching secret | Missing IAM role on Key Vault | Verify `php-keyvault-app` has the **Key Vault Secrets User** role under Key Vault → **Access Control (IAM)** |
| `401 Unauthorized` or empty `access_token` | Invalid Tenant ID, Client ID, or Client Secret | Double-check values from App Registration and ensure you copied the **Secret Value** (not the Secret ID) |
| `file_get_contents()` SSL / HTTPS error in XAMPP | `allow_url_fopen` disabled or missing CA bundle | Enable `allow_url_fopen = On` in `php.ini` and configure `openssl.cafile` / `curl.cainfo` |
| `404 Not Found` on Key Vault URL | Incorrect `$vaultName` or `$secretName` | Verify the exact Key Vault name and Secret name in Azure Portal |

---

## 10. Quick-Start Checklist

- [ ] Resource Group created (`demo-rg`)
- [ ] Azure Key Vault created (`demo-vault`)
- [ ] Secrets created in Key Vault (`db-name`, `db-user`, `db-password`, `merchant-key`, `merchant-id`)
- [ ] App Registration created (`php-keyvault-app`) with Tenant ID & Client ID saved
- [ ] Client Secret created (`php-secret`) with Secret Value saved
- [ ] **Key Vault Secrets User** IAM role assigned to `php-keyvault-app`
- [ ] `.env` file created at project root with `TENANT_ID`, `CLIENT_ID`, `CLIENT_SECRET`, `VAULT_NAME` (and added to `.gitignore`)
- [ ] Connection file updated with `loadEnvFile()`, `getAzureToken()`, `getAzureSecret()`, and 1-hour `$_SESSION` caching
- [ ] Database connection tested locally via XAMPP (Apache + MySQL)
