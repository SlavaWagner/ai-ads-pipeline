# End-User Setup Guide: AI Ads Pipeline

This guide walks you through the initial setup, credential storage, and Google Ads OAuth2 authentication process for the **AI Ads Pipeline** CLI.

> [!IMPORTANT]
> **Prerequisite for AI Processing:**
> Please launch Google Antigravity beforehand using the command **`agy`** in your console!
> Only inside the Antigravity CLI can you chat interactively with the AI Ads Pipeline commands and operate the asset creation workflows.

---

## 1. Prerequisites

> [!NOTE]
> **No Developer Token Required:** Google officially retired Google Ads API Developer Tokens on **September 9, 2026**. Neither a Developer Token nor a Google Ads Manager Account (MCC) is required to use the Google Ads API (`v26`).

Before setting up the CLI, make sure you have the following ready:
- **Node.js**: Version 18.0.0 or higher.
- **Antigravity CLI**: Global installation (`npm install -g @google/antigravity-cli`).
- **Google Ads Customer ID**: The 10-digit ID of the Google Ads account you want to optimize (e.g. `123-456-7890`).
- **Google Cloud Project**: An active Google Cloud project with the **Google Ads API (v26)** enabled and OAuth 2.0 credentials configured.

---

## 2. Google Cloud Console & OAuth Consent Screen Setup

Follow these steps to enable the Google Ads API (`v26`) and create OAuth 2.0 credentials in Google Cloud:

1. **Create or Select a Google Cloud Project**:
   - Open the [Google Cloud Console](https://console.cloud.google.com/) and create a new project or select an existing one.
2. **Enable the Google Ads API**:
   - Go to **APIs & Services > Library**, search for **Google Ads API**, and click **Enable**.
3. **Select Your API Access Tier**:
   - Navigate to **Google Cloud Console > Google Ads API > Overview** and choose the access tier that matches your workload:
     - **Test Access** *(automatic)*: 15,000 operations/day on Google Ads test accounts.
     - **Explorer Access**: 2,880 operations/day on live accounts *(usually auto-approved)*.
     - **Basic Access**: 15,000 operations/day on live accounts *(requires Google Cloud brand verification)*.
     - **Standard Access**: Unlimited operations/day.
4. **Configure the OAuth Consent Screen**:
   - Open **Google Auth Platform** (**Branding / Audience / Data Access**).
   - Select **External** or **Internal**, enter your **App Name** and contact emails.
   - Under **Data Access (Scopes)**, add the scope: `https://www.googleapis.com/auth/adwords`.
   - If you selected **External** and your app is in **Testing** mode, add your Google Ads email address as a **Test User** under **Audience**.
5. **Create an OAuth 2.0 Client ID**:
   - Navigate to **Google Auth Platform > Clients** (or **APIs & Services > Credentials > + Create Credentials > OAuth client ID**).
   - Select **Desktop app**, or **Web application** with Authorized redirect URI:
     - `http://localhost:8085`
   - Click **Create** and copy your **Client ID** (`clientId`) and **Client Secret** (`clientSecret`).

---

## 3. Installation & Initial Configuration

1. Install the global **Antigravity CLI**:
   ```bash
   npm install -g @google/antigravity-cli
   ```

2. Clone the repository and install dependencies:
   ```bash
   git clone https://github.com/SlavaWagner/ai-ads-pipeline.git
   cd ai-ads-pipeline
   npm install
   ```

3. Initialize the configuration file:
   ```bash
   cp config.example.json config.json
   ```

4. Expose the command line globally:
   ```bash
   npm link
   ```

---

## 4. Google Ads OAuth2 Authentication

Run the interactive setup tool:

```bash
ai-ads-pipeline setup
```

The CLI will prompt you for:
- **Google Ads Customer ID**: Your 10-digit account ID (e.g., `123-456-7890`).
- **Manager Login Customer ID**: *(Optional)* Only fill this in if your client account is managed through an MCC manager account and requires a `login-customer-id` header.
- **Google Cloud OAuth2 Client ID**: Copied from Google Cloud Console.
- **Google Cloud OAuth2 Client Secret**: Copied from Google Cloud Console.
- **Gemini API Key & Default Campaign Settings**: Optional LLM key and defaults.

*(No Developer Token is required.)*

### How the Consent Flow Works:

1. After saving your initial variables, the CLI launches a local HTTP redirect server listening on **port `8085`**.
2. It displays a secure Google OAuth consent URL in the terminal:
   ```text
   Please open the following link in your web browser to authorize access:
   https://accounts.google.com/o/oauth2/v2/auth?response_type=code&client_id=...
   ```
3. Copy and open the link in your web browser. 
4. Log in with your Google Account, review the requested permissions (access to manage Google Ads campaigns), and click **Allow**.
5. Upon authorization, Google redirects your browser to `http://localhost:8085/?code=AUTHORIZATION_CODE`.
6. The CLI's redirect server automatically intercepts the `code` parameter, prints a success message, and shuts down.
7. The CLI exchanges the authorization code for a permanent **Refresh Token** via Google's token endpoint (`https://oauth2.googleapis.com/token`) and saves both the refresh token and the active access token into `config.json`.

---

## 5. Location-Independent Configuration (Persistence)

The **AI Ads Pipeline** CLI is designed with absolute path persistence. All configurations (`config.json`) and agent data (`storage/`) are resolved relative to the package installation directory, **not** the directory where you trigger the command.

This means you can trigger the pipeline globally from anywhere:
```bash
# Run from your Desktop, Home directory, or any other path
ai-ads-pipeline run-workflow
```
The CLI will automatically locate your tokens and run logs inside the project folder (`ai-ads-pipeline/`).
